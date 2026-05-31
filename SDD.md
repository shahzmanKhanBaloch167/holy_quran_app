# Software Design Document (SDD)
## Project: The Holy Qur'an Application

---

## Table of Contents
1. [Introduction](#1-introduction)
   - 1.1 [Purpose](#11-purpose)
   - 1.2 [System Scope](#12-system-scope)
   - 1.3 [Design Guidelines & Goals](#13-design-guidelines--goals)
2. [System Architectural Design](#2-system-architectural-design)
   - 2.1 [Architectural Pattern (BLoC & Provider)](#21-architectural-pattern-bloc--provider)
   - 2.2 [System Decomposition (Layers)](#22-system-decomposition-layers)
3. [Data & Storage Design](#3-data--storage-design)
   - 3.1 [Entity Class Definitions](#31-entity-class-definitions)
   - 3.2 [Local Persistence Schemas (Hive Boxes)](#32-local-persistence-schemas-hive-boxes)
   - 3.3 [External API Models](#33-external-api-models)
4. [Component & Detailed Design](#4-component--detailed-design)
   - 4.1 [Presentation Layer (UI Components)](#41-presentation-layer-ui-components)
   - 4.2 [State Management Controllers (Cubits & Providers)](#42-state-management-controllers-cubits--providers)
   - 4.3 [Data Engine Providers](#43-data-engine-providers)
5. [System Design Diagrams](#5-system-design-diagrams)
   - 5.1 [UML Class Diagram](#51-uml-class-diagram)
   - 5.2 [App Lifecycle & Theme State Transitions](#52-app-lifecycle--theme-state-transitions)
   - 5.3 [Bookmark Toggle Sequence Flow](#53-bookmark-toggle-sequence-flow)
6. [User Interface Design & Layout Configs](#6-user-interface-design--layout-configs)
   - 6.1 [Responsive Dimensions Config](#61-responsive-dimensions-config)
   - 6.2 [Theme styling system](#62-theme-styling-system)

---

## 1. Introduction

### 1.1 Purpose
This Software Design Document (SDD) details the system architecture, component design, class structures, database schemas, and state workflows for the **Holy Quran App**. Following the IEEE 1016 standard, this document provides the low-level design details necessary for developers to extend the codebase and for architects to verify compliance with performance and clean-code requirements.

### 1.2 System Scope
The app compiles down to native binary code for Android and iOS systems. Structurally, the app abstracts the interface into a series of screens (Splash, Onboarding, Home, Surah Index, Juz Index, Bookmarks, and Reader view). State changes are handled using reactive BLoC cubit controllers and ChangeNotifier providers, accessing a locally cached Hive store that functions under an offline-first policy.

### 1.3 Design Guidelines & Goals
- **Clean Architecture & Separation of Concerns**: Divide code into Presentation (Widgets), Application Logic (Cubits/Providers), and Data (Hive, API, repositories).
- **Offline-First Resilience**: All chapters and parts read by the user must cache to the filesystem so that the application functions during network dropouts.
- **Dry & Modular Code**: Create global layouts, typography adapters, animations, and custom widgets to maximize reuse.

---

## 2. System Architectural Design

### 2.1 Architectural Pattern (BLoC & Provider)
The application architecture divides responsibilities across three discrete zones:
1. **Views (UI)**: Built with Flutter stateless/stateful widgets. They dispatch actions (events) to logic layers and re-render in response to emitted state models.
2. **Cubits (BLoC State Controller)**: Listen to events from views, call asynchronous repositories to load data, and emit corresponding states (e.g., `Loading`, `Loaded`, `Error`).
3. **Data Providers**: Encapsulate API connections (via `Dio`) and file caching tasks (via `Hive`).

### 2.2 System Decomposition (Layers)
```
┌────────────────────────────────────────────────────────┐
│                   Presentation Layer                   │
│      (HomeScreen, PageScreen, CustomDrawer, etc.)      │
└───────────────────────────┬────────────────────────────┘
                            │ Dispatches UI events / Listens to state changes
┌───────────────────────────▼────────────────────────────┐
│                State Management Layer                  │
│       (ChapterCubit, JuzCubit, BookmarkCubit)          │
└───────────────────────────┬────────────────────────────┘
                            │ Calls repository functions
┌───────────────────────────▼────────────────────────────┐
│                    Data Source Layer                   │
│       (ChapterDataProvider, JuzDataProvider, etc.)      │
└───────────────────────────┬────────────────────────────┘
       Reads/Writes local cache   │   Hits API on cache misses
┌───────────────────────────▼─────▼──────────────────────┐
│                  Storage & Network                     │
│        (Hive Boxes & Remote AlQuran Cloud API)         │
└────────────────────────────────────────────────────────┘
```

---

## 3. Data & Storage Design

### 3.1 Entity Class Definitions
The system models structure the Quran data into three primary files:
- [ayah.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/models/ayah/ayah.dart): Represents individual verses.
  - `number`: `num?` (Primary index location).
  - `text`: `String?` (Arabic text scripture).
- [chapter.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/models/chapter/chapter.dart): Represents a Surah.
  - `number`: `int?` (1 through 114).
  - `name`: `String?` (Arabic calligraphy representation).
  - `englishName`: `String?` (Transliteration title).
  - `englishNameTranslation`: `String?` (English meaning translation).
  - `revelationType`: `String?` (Meccan / Medinan categorization).
  - `ayahs`: `List<Ayah?>?` (Hierarchical aggregation of verses).
- [juz.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/models/juz/juz.dart): Represents a Juz.
  - `number`: `int?` (1 through 30).
  - `ayahs`: `List<Ayah?>?` (Hierarchical aggregation of verses in this part).

### 3.2 Local Persistence Schemas (Hive Boxes)
Hive is a fast key-value database written in Dart. In [main.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/main.dart#L37-L38), the system opens two boxes:
1. **Box `"app"`**: Used for general user state flags.
   - Key `"visit"`: `int` (stores onboarding visit confirmation, `0` or `1`).
   - Key `"theme"`: `String` (stores user theme selection: `"light"` or `"dark"`).
2. **Box `"data"`**: Used for cache payload blocks.
   - Key `"chapters"`: `List<Chapter?>` (list of all 114 Surahs).
   - Key `"juz$juzNumber"`: `Juz` (data payload for a specific Juz number).
   - Key `"bookmarks"`: `List<Chapter?>` (accumulated list of bookmarked chapters).

### 3.3 External API Models
JSON structures fetched from remote servers via [ChapterDataProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/chapter/data_provider.dart) map to local models via custom builders:
- **Chapters**: GET from `http://api.alquran.cloud/v1/quran/quran-uthmani`. Response root key `['data']['surahs']` contains the array parsed into the local list via `Chapter.fromMap()`.
- **Juz**: GET from `http://api.alquran.cloud/v1/juz/{number}/quran-uthmani`. Response root key `['data']` is parsed via `Juz.fromMap()`.

---

## 4. Component & Detailed Design

### 4.1 Presentation Layer (UI Components)
The UI comprises the following modules:
1. **Splash Screen**: Located in [splash.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/splash/splash.dart). Renders the opening animation and executes [AppProvider.initTheme()](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/providers/app_provider.dart#L35).
2. **Home Screen**: Located in [home_screen.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/home/home_screen.dart). Implements a drawer layout with navigation options.
3. **Surah Index Screen**: Located in [surah_index_screen.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/surah/surah_index_screen.dart). Handles user input queries, filters Chapter instances by English title, and binds events to [SurahTile](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/surah/surah_index_screen.dart#L26) to navigate users into the Reader view.
4. **Page Screen**: Located in [page_screen.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/page/page_screen.dart). Displays verses sequentially in a `CustomScrollView` with pinned headers, layout typography sizing, and trailing verse indices.

### 4.2 State Management Controllers (Cubits & Providers)
The state layer manages all updates reactively:
- [ChapterCubit](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/chapter/cubit.dart): Inherits from `Cubit<ChapterState>`. Methods include:
  - `fetch({bool? api})`: Orchestrates loading chapters from local Hive cache or downloading via remote endpoint. Emits `ChapterFetchLoading`, `ChapterFetchSuccess`, or `ChapterFetchFailed`.
- [JuzCubit](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/juz/cubit.dart): Inherits from `Cubit<JuzState>`. Methods include:
  - `fetch(num juzNumber)`: Orchestrates Juz payload updates.
- [BookmarkCubit](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/bookmarks/cubit.dart): Inherits from `Cubit<BookmarkState>`. Methods include:
  - `fetch()`: Gets stored bookmark array from disk.
  - `updateBookmark(Chapter chapter, bool status)`: Adds or removes the Surah from the bookmark array and writes updates to disk.
- [AppProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/providers/app_provider.dart): Inherits from `ChangeNotifier`. Manages system configurations:
  - `init()`: Reads `"visit"` flag from disk storage to direct the router.
  - `setTheme(ThemeMode theme)`: Writes `"light"` or `"dark"` to Hive and calls `notifyListeners()`.

### 4.3 Data Engine Providers
Data calls route through:
- [ChapterDataProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/chapter/data_provider.dart): Includes `chapterApi()` (executes remote Dio HTTP fetch) and `chapterHive()` (reads serialized objects from disk).
- [JuzDataProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/juz/data_provider.dart): Includes `juzFetchApi()` and `juzFetchHive()`.
- [BookmarksDataProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/bookmarks/data_provider.dart): Provides transactional methods `fetch()`, `addBookmark()`, `removeBookmark()`, and `checkBookmarked()`.

---

## 5. System Design Diagrams

### 5.1 UML Class Diagram
The structure below maps the models, providers, and controller configurations.

```mermaid
classDiagram
    class Ayah {
        +num? number
        +String? text
        +copyWith(num? number, String? text) Ayah
        +merge(Ayah model) Ayah
        +toMap() Map
        +fromMap(Map map) Ayah
        +toJson() String
    }

    class Chapter {
        +int? number
        +String? name
        +String? englishName
        +String? englishNameTranslation
        +String? revelationType
        +List<Ayah?>? ayahs
        +copyWith(int? number, String? name) Chapter
        +merge(Chapter model) Chapter
        +toMap() Map
        +fromMap(Map map) Chapter
        +toJson() String
    }

    class Juz {
        +int? number
        +List<Ayah?>? ayahs
        +copyWith(int? number, List<Ayah?>? ayahs) Juz
        +merge(Juz model) Juz
        +toMap() Map
        +fromMap(Map map) Juz
        +toJson() String
    }

    class AppProvider {
        -HiveBox _cache
        -int _first
        -ThemeMode _themeMode
        +checkVisit int
        +themeMode ThemeMode
        +isDark bool
        +init() bool
        +visited() void
        +initTheme() void
        +setTheme(ThemeMode theme) void
    }

    class ChapterCubit {
        +ChapterState state
        +fetch(bool api) void
    }

    class JuzCubit {
        +JuzState state
        +fetch(num juzNumber) void
    }

    class BookmarkCubit {
        +BookmarkState state
        +fetch() void
        +updateBookmark(Chapter chapter, bool status) void
        +checkBookmarked(Chapter chapter) void
    }

    %% Associations
    Chapter "1" *-- "many" Ayah : Composition
    Juz "1" *-- "many" Ayah : Composition
    ChapterCubit ..> Chapter : Depends on
    JuzCubit ..> Juz : Depends on
    BookmarkCubit ..> Chapter : Depends on
```

### 5.2 App Lifecycle & Theme State Transitions
This state transition diagram represents how the system checks the visit flags during startup and processes theme configurations.

```mermaid
stateDiagram-v2
    [*] --> ApplicationBootstrapping : main()
    
    state ApplicationBootstrapping {
        [*] --> InitializeHive : Register Adapters
        InitializeHive --> OpenBoxes : openBox('app') & openBox('data')
        OpenBoxes --> SetupProviders : Initialize Cubits & Providers
    }
    
    ApplicationBootstrapping --> SplashCheck : Route Initialisation
    
    state SplashCheck {
        [*] --> QueryVisitSetting
        QueryVisitSetting --> RouteOnboarding : visit == null or 0
        QueryVisitSetting --> RouteHome : visit == 1
    }
    
    RouteOnboarding --> RouteHome : Tap intro slides button / sets visit = 1
    
    state RouteHome {
        [*] --> LoadInitialTheme
        LoadInitialTheme --> LightThemeMode : AppProvider.initTheme() -> set 'light'
        LoadInitialTheme --> DarkThemeMode : AppProvider.initTheme() -> set 'dark'
        
        LightThemeMode --> DarkThemeMode : AppProvider.setTheme(ThemeMode.dark)
        DarkThemeMode --> LightThemeMode : AppProvider.setTheme(ThemeMode.light)
    }
```

### 5.3 Bookmark Toggle Sequence Flow
This traces user interactions to bookmark or unbookmark a Surah from the reader interface down to storage writes.

```mermaid
sequenceDiagram
    autonumber
    actor User as App User
    participant View as PageScreen UI
    participant Cubit as BookmarkCubit
    participant Provider as BookmarksDataProvider
    participant Storage as Hive Local Storage ('data')

    User->>View: Tap Bookmark Action Icon
    View->>Cubit: updateBookmark(chapter, isAdding)
    Cubit->>Provider: addBookmark(chapter) / removeBookmark(chapter)
    Provider->>Storage: Get current 'bookmarks' list object
    Storage-->>Provider: Return bookmarks List
    
    alt isAdding evaluates to true
        Provider->>Provider: Add chapter object to list
    else isAdding evaluates to false
        Provider->>Provider: Remove chapter object from list
    end
    
    Provider->>Storage: Put updated List back to key 'bookmarks'
    Storage-->>Provider: Transaction Complete
    Provider-->>Cubit: Return updated Bookmarks List
    Cubit->>Cubit: Emit BookmarkFetchSuccess(updatedBookmarks)
    Cubit-->>View: State update -> Rebuild UI (Toggles Icon style)
```

---

## 6. User Interface Design & Layout Configs

### 6.1 Responsive Dimensions Config
The interface dimensions dynamically adjust to fit screen layout vectors using:
- [app_dimensions.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/configs/app_dimensions.dart): Calculates margins, paddings, icon scales, and font multipliers.
- [space.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/configs/space.dart): Defines static spacing instances (e.g. `Space.x`, `Space.y`, `Space.y1`) to prevent hardcoded numbers in components.

### 6.2 Theme styling system
Theme variables are maintained inside [app_core_theme.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/configs/app_core_theme.dart) and [app_theme.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/configs/app_theme.dart). The core parameters include:
- **Light Theme Palette**:
  - Primary Background: `#FFFFFF`
  - Accent Color: `#EE8F8B` (Salmon Peach)
  - Secondary text styling: `#04364F` (Deep Slate Blue)
- **Dark Theme Palette**:
  - Primary Background: `#303030` (`Colors.grey[850]`)
  - Dark Slate background: `#212121` (`Colors.grey[900]`)
  - Light Accent: `#F9E9B8` (Soft Gold)
