# Software Requirements Specification (SRS)
## Project: The Holy Qur'an Application

---

## Table of Contents
1. [Introduction](#1-introduction)
   - 1.1 [Purpose](#11-purpose)
   - 1.2 [Document Conventions](#12-document-conventions)
   - 1.3 [Intended Audience and Reading Suggestions](#13-intended-audience-and-reading-suggestions)
   - 1.4 [Product Scope](#14-product-scope)
   - 1.5 [References](#15-references)
2. [Overall Description](#2-overall-description)
   - 2.1 [Product Perspective](#21-product-perspective)
   - 2.2 [Product Functions](#22-product-functions)
   - 2.3 [User Classes and Characteristics](#23-user-classes-and-characteristics)
   - 2.4 [Operating Environment](#24-operating-environment)
   - 2.5 [Design and Implementation Constraints](#25-design-and-implementation-constraints)
   - 2.6 [Assumptions and Dependencies](#26-assumptions-and-dependencies)
3. [System Features](#3-system-features)
   - 3.1 [Application Bootstrapping & Theme Settings](#31-application-bootstrapping--theme-settings)
   - 3.2 [Onboarding & Screen Visit Control](#32-onboarding--screen-visit-control)
   - 3.3 [Surah Index & Fast Search Interface](#33-surah-index--fast-search-interface)
   - 3.4 [Juz Index Interface](#34-juz-index-interface)
   - 3.5 [Interactive Quran Reader View](#35-interactive-quran-reader-view)
   - 3.6 [Bookmark Manager & Offline Persistence](#36-bookmark-manager--offline-persistence)
   - 3.7 [App Sharing & Interface Settings](#37-app-sharing--interface-settings)
4. [External Interface Requirements](#4-external-interface-requirements)
   - 4.1 [User Interfaces](#41-user-interfaces)
   - 4.2 [Software Interfaces](#42-software-interfaces)
   - 4.3 [Hardware Interfaces](#43-hardware-interfaces)
   - 4.4 [Communications Interfaces](#44-communications-interfaces)
5. [System Architecture & UML Diagrams](#5-system-architecture--uml-diagrams)
   - 5.1 [Use Case Diagram](#51-use-case-diagram)
   - 5.2 [System Component Architecture](#52-system-component-architecture)
   - 5.3 [Offline-First Data Flow Sequence](#53-offline-first-data-flow-sequence)
6. [Non-Functional Requirements](#6-non-functional-requirements)
   - 6.1 [Performance Requirements](#61-performance-requirements)
   - 6.2 [Reliability & Local Data Integrity](#62-reliability--local-data-integrity)
   - 6.3 [Security & Data Privacy](#63-security--data-privacy)
   - 6.4 [Software Quality Attributes](#64-software-quality-attributes)

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) provides a detailed, comprehensive description of the **Holy Quran App** (internally configured as `holy_quran`). It outlines the functional and non-functional requirements, data layers, application architecture, interface designs, state workflows, and constraints of the mobile application. This document serves as the single source of truth for engineering handoffs, quality assurance verification, and future product extensions.

### 1.2 Document Conventions
- **Naming Conventions**: Files are named according to standard Dart guidelines (snake_case). Classes use PascalCase.
- **UML Diagrams**: Rendered using standard Mermaid.js syntax.
- **Reference Scheme**: Code components and files are clickable references using absolute local paths for direct pair-programming navigation.

### 1.3 Intended Audience and Reading Suggestions
This document is structured for:
1. **Flutter Developers**: Focus on Section 3 (System Features) and Section 5 (Architecture & Diagrams).
2. **Quality Assurance Team**: Focus on Section 3 (Acceptance Criteria) and Section 6 (Non-Functional Requirements).
3. **Product Stakeholders**: Review Section 1 (Introduction) and Section 2 (Overall Description) to align with product goals.

### 1.4 Product Scope
The Holy Quran App is a cross-platform (Android, iOS) mobile application developed using Flutter. It is designed to provide an offline-first reading environment for the Holy Quran in its original Uthmani text script, alongside structural partitions by chapters (Surah) and parts (Juz). It includes advanced features like real-time text query filters, customized dark/light themes, persistent bookmarked chapters, onboarding workflows, and app info sharing.

### 1.5 References
- **Dart SDK**: `>=3.4.4 <4.0.0` as per [pubspec.yaml](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/pubspec.yaml#L21-L22).
- **External Web API**: AlQuran Cloud API (`http://api.alquran.cloud/v1/`).
- **State Management**: [flutter_bloc](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/pubspec.yaml#L53) (v8.1.3) and [provider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/pubspec.yaml#L51) (v6.0.1).
- **Local Storage System**: [hive_flutter](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/pubspec.yaml#L60) (v1.1.0).

---

## 2. Overall Description

### 2.1 Product Perspective
The application functions as a self-contained, client-side, offline-first reader. It fetches raw text data from remote resources and saves the serialized models locally. The diagram below details the environment layout. The app communicates with external API resources via `Dio` and persists system settings using key-value Hive database storage boxes.

### 2.2 Product Functions
The high-level capabilities of the system include:
- Check first-time usage settings to display the Onboarding screens.
- Query and cache the entire Quran by Surah index.
- Query and cache individual Juz blocks on-demand.
- Retrieve cached chapters instantly to provide offline usage capability.
- Search Surahs locally by english names using a real-time matching query index.
- Add, view, or remove Surahs to/from the local bookmarks repository.
- Toggle application layout between Light Mode and Dark Mode dynamically.

### 2.3 User Classes and Characteristics
- **General Readers**: Users seeking a clean, legible, and simple layout to read the Quran. Requires dynamic text sizing, offline usage, and custom bookmarked shortcuts.
- **Researchers/Students**: Users search and browse Surahs by name or index. Requires immediate access to specific chapters or juz, and seamless bookmarks.

### 2.4 Operating Environment
- **Operating Systems**: Android 5.0 (API Level 21) or newer; iOS 12.0 or newer.
- **Databases**: Hive local relational binary storage.
- **Network Client**: Dio HTTP wrapper.

### 2.5 Design and Implementation Constraints
- **State Architecture**: All reactive UI triggers must utilize Cubit components inheriting from `BlocProvider` classes.
- **Persistence Boundaries**: Avoid arbitrary file reads. All app-state data must use the designated Hive boxes (`app` and `data`) as registered in the bootstrapping procedure.
- **Language & Fonts**: Arabic text must render using the standard custom font family `'Noor'` (configured in [page_screen.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/page/page_screen.dart#L119)) to ensure readability and compliance with Quranic scripts.

### 2.6 Assumptions and Dependencies
- **API Availability**: Initial synchronization depends on the availability of the AlQuran Cloud API.
- **Hive Adapters**: Caching requires registered TypeAdapters for classes `Juz`, `Ayah`, and `Chapter`.

---

## 3. System Features

### 3.1 Application Bootstrapping & Theme Settings
- **Description**: Configures initial bindings, registers binary storage serializers, and loads app configurations.
- **Implemented in**: [main.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/main.dart#L26-L41)
- **Functional Requirements**:
  1. The app must execute `Hive.initFlutter()` and register custom model adapters for `Juz`, `Ayah`, and `Chapter`.
  2. The system opens two database drawers (`app` and `data`).
  3. Load global states: [JuzCubit](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/main.dart#L60), [ChapterCubit](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/main.dart#L61), [BookmarkCubit](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/main.dart#L62), and [AppProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/main.dart#L63).
  4. Dynamically configure theme colors based on `AppProvider.themeMode` (Light Mode uses `themeLight` and Dark Mode uses `themeDark`).

### 3.2 Onboarding & Screen Visit Control
- **Description**: Guides the user through initial configurations on their first launch and sets the visit tracker flag.
- **Implemented in**: [AppProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/providers/app_provider.dart#L16-L30) and [onboarding.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/onboarding/onboarding.dart)
- **Functional Requirements**:
  1. If box setting `visit` does not exist or evaluates to `0`, route the system flow to `AppRoutes.onboarding`.
  2. Write onboarding status `visit = 1` inside database box `app` once the user taps to dismiss the intro slides.

### 3.3 Surah Index & Fast Search Interface
- **Description**: Displays a list of all 114 Surahs and handles real-time query filtering.
- **Implemented in**: [SurahIndexScreen](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/surah/surah_index_screen.dart)
- **Functional Requirements**:
  1. Load the chapters from [ChapterDataProvider.chapterHive()](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/chapter/data_provider.dart#L37). If null, request remote data via [ChapterDataProvider.chapterApi()](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/chapter/data_provider.dart#L8).
  2. Implement search matching: When input changes, dynamically filter the list based on the search query matching the English name of the Surah.
  3. Sort search results by the index location of the matching pattern (closer matches rank higher).

### 3.4 Juz Index Interface
- **Description**: Displays standard structural sub-sections by Juz number (1 through 30).
- **Implemented in**: [JuzIndexScreen](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/juz/juz_index_screen.dart) and [JuzDataProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/juz/data_provider.dart)
- **Functional Requirements**:
  1. Show a grid interface containing 30 items representing the 30 Juz divisions.
  2. On selection, fetch Juz contents locally using `juzFetchHive()`. If null, trigger API GET request `juzFetchApi()` targeting endpoint `/juz/{number}/quran-uthmani` and write model output to Hive cache box `data`.

### 3.5 Interactive Quran Reader View
- **Description**: Renders Surah or Juz verses with specialized typography, custom styling, and layout controls.
- **Implemented in**: [PageScreen](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/page/page_screen.dart)
- **Functional Requirements**:
  1. Render a pinned `SliverAppBar` showcasing details of the currently viewed chapter (English name, Translation, and Revelation Type) using [_SurahAppBar](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/page/page_screen.dart#L79).
  2. Display verses dynamically using `SliverList`.
  3. Format Arabic scripture text with font family `'Noor'` and custom reading size (`MediaQuery.of(context).size.height * 0.0275`).
  4. Show trailing circular indicator representing the index value of the Ayah.

### 3.6 Bookmark Manager & Offline Persistence
- **Description**: Saves reading selections to bookmark arrays, allowing quick shortcuts.
- **Implemented in**: [BookmarkCubit](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/bookmarks/cubit.dart) and [BookmarksDataProvider](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/cubits/bookmarks/data_provider.dart)
- **Functional Requirements**:
  1. Allow bookmark additions and removals.
  2. Persist the bookmark array under database key `'bookmarks'` in Hive box `'data'`.
  3. Validate bookmarked states on page views using `checkBookmarked()` and toggle the app bar icon dynamically (e.g. `Icons.bookmark_added` vs `Icons.bookmark_add_outlined`).

### 3.7 App Sharing & Interface Settings
- **Description**: Lets the user share application download credentials and toggle between custom layout aesthetics.
- **Implemented in**: [ShareAppScreen](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/share_app/share_app.dart) and [custom_drawer.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/home/widgets/custom_drawer.dart)
- **Functional Requirements**:
  1. Tapping share opens system share controls with app description links.
  2. Tapping theme switch triggers `AppProvider.setTheme()`, writing key `"dark"` or `"light"` directly inside Hive box `'app'` settings and notifying active layout tree nodes.

---

## 4. External Interface Requirements

### 4.1 User Interfaces
- **Home Screen Design**: Features a customizable slide-out navigation bar ([custom_drawer.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/home/widgets/custom_drawer.dart)), displaying settings, search entry points, bookmarks, and Surah/Juz index triggers.
- **Adaptive Sizing Layout**: Component padding and dimension configurations adjust according to scale vectors defined in [app_dimensions.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/configs/app_dimensions.dart).
- **Aesthetic Additions**: Include floating background flares ([flare.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/widgets/flare.dart)) during Dark Mode to provide premium visual aesthetics.

### 4.2 Software Interfaces
1. **Local Persistent Engines**:
   - **Database (Hive)**: Relational data mapping.
     - Box `"app"` stores configuration flags (`visit`, `theme`).
     - Box `"data"` stores serialized JSON blocks (`chapters`, `juz$number`, `bookmarks`).
   - **System Preferences**: Interface states.
2. **External Remote API Protocol**:
   - **Service Endpoint**: `http://api.alquran.cloud`
   - **HTTP Client**: `Dio` configured with custom connection limits and timeouts.

### 4.3 Hardware Interfaces
- **Screen Display**: Support varied portrait aspect ratios. Orientation locks to Portrait Mode (`DeviceOrientation.portraitUp`, `DeviceOrientation.portraitDown`) as declared in [main.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/main.dart#L53-L56).

### 4.4 Communications Interfaces
- **Network Protocol**: Standard HTTPS GET requests for fetching remote JSON bodies.
- **System Sharing Controller**: Interfaces with native Android/iOS share sheets via the `share` plugin.

---

## 5. System Architecture & UML Diagrams

### 5.1 Use Case Diagram
The following diagram illustrates user interactions with the key functional modules of the application.

```mermaid
graph TD
    User([App User]) --> Launch[Launch App & View Splash]
    User --> Onboarding[Navigate Intro / Onboarding]
    User --> OpenDrawer[Toggle Slide-out Navigation Drawer]
    
    subgraph Core Features
        User --> BrowseSurah[Browse Chapter List]
        User --> SearchSurah[Search Chapters by English Name]
        User --> ViewSurah[Read Arabic Verses]
        
        User --> BrowseJuz[Browse 30 Juz divisions]
        User --> ViewJuz[Read Juz Verses]
    end
    
    subgraph Personalization
        User --> ToggleTheme[Toggle Light/Dark Theme Mode]
        User --> SaveBookmark[Bookmark/Unbookmark Chapter]
        User --> ViewBookmarks[Browse Bookmark Index]
        User --> ShareApp[Share App with others]
    end
```

### 5.2 System Component Architecture
This block diagram outlines the layers of the application, emphasizing separation of concerns and dependency directions.

```mermaid
graph TD
    subgraph UI ["User Interface Layer (Widgets & Views)"]
        Splash["SplashScreen"]
        Onboard["OnboardingScreen"]
        Home["HomeScreen"]
        SurahIndex["SurahIndexScreen"]
        JuzIndex["JuzIndexScreen"]
        BookmarkScreen["BookmarksScreen"]
        PageScreen["PageScreen (Reader View)"]
    end

    subgraph Logic ["State Management (BLoC Cubits & Providers)"]
        AppProv["AppProvider (Theme & Initial Visit State)"]
        OnboardProv["OnBoardingProvider"]
        ChapCubit["ChapterCubit"]
        JuzCubit["JuzCubit"]
        BookCubit["BookmarkCubit"]
    end

    subgraph Data ["Data Layer (Repositories & Cache Providers)"]
        ChapRepo["ChapterRepository"]
        JuzRepo["JuzRepository"]
        BookDataProvider["BookmarksDataProvider"]
        ChapDataProvider["ChapterDataProvider"]
        JuzDataProvider["JuzDataProvider"]
        HiveStore[("Hive Database Boxes<br>'app' & 'data'")]
    end

    subgraph API ["Remote Services"]
        WebAPI["AlQuran API<br>api.alquran.cloud"]
    end

    %% Routing UI to state handlers
    UI --> Logic
    
    %% Cubits delegate data fetch tasks
    ChapCubit --> ChapDataProvider
    JuzCubit --> JuzDataProvider
    BookCubit --> BookDataProvider
    
    %% Data providers read/write to Hive store or make remote calls
    ChapDataProvider --> HiveStore
    ChapDataProvider --> WebAPI
    JuzDataProvider --> HiveStore
    JuzDataProvider --> WebAPI
    BookDataProvider --> HiveStore
    AppProv --> HiveStore
```

### 5.3 Offline-First Data Flow Sequence
This sequence diagram shows how the system loads data using an offline-first strategy, fetching from the network only when local cache is unavailable.

```mermaid
sequenceDiagram
    autonumber
    actor User as App User
    participant Screen as Surah/Juz Screen
    participant Cubit as Cubit Controller
    participant Provider as Caching Data Provider
    participant DB as Hive Box ('data')
    participant API as AlQuran API (Remote)

    User->>Screen: Tap Chapter / Juz item
    Screen->>Cubit: Load Requested Data
    Cubit->>Provider: Request Chapter list / Juz data
    Provider->>DB: Query cached key (e.g. 'chapters' or 'juz1')
    
    alt Cache Hit (Offline Available)
        DB-->>Provider: Return cached objects (Type: List<Chapter>)
        Provider-->>Cubit: Emit State Success (cached data)
        Cubit-->>Screen: Render screen instantly
    else Cache Miss (Online Synced first load)
        DB-->>Provider: Return null
        Provider->>API: HTTP GET call via Dio client
        API-->>Provider: 200 OK Response (JSON schema)
        Provider->>DB: Save data block to database box
        Provider-->>Cubit: Emit State Success (fresh api data)
        Cubit-->>Screen: Render screen
    end
```

---

## 6. Non-Functional Requirements

### 6.1 Performance Requirements
- **Local Startup Time**: The Splash screen transition to the Home view must complete within 2.0 seconds if onboarding has been visited.
- **Cache Load Latency**: Rendering cached chapters must take less than 150 milliseconds.
- **Search Efficiency**: Search filtering over the 114 Surah indexing models must run synchronously and update the ListView without UI frames dropping below 60fps.

### 6.2 Reliability & Local Data Integrity
- **Graceful Degradation**: If remote API endpoints fail or return network errors, and cache files are empty, the app must display a standard Retry view ([surah_index_screen.dart:L74-117](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/screens/surah/surah_index_screen.dart#L74-L117)).
- **Database Safety**: Database write procedures must be transactionally safe; incomplete write transactions during application crash events should discard corrupted bytes and fall back to local assets or safe initial states.

### 6.3 Security & Data Privacy
- **Secure Transport**: All outbound network calls must enforce HTTP security standards and use secure protocols when possible.
- **Sensitive Storage Constraints**: Local data stores should only cache Quranic script objects and configuration indicators; no personally identifiable information (PII) of the user is captured or transmitted.

### 6.4 Software Quality Attributes
- **Usability**: High legibility in diverse illumination settings. Provided by dynamic color mappings inside [app_core_theme.dart](file:///c:/Users/shahzman/Documents/Flutter_projects/Holy-Quran-App/lib/configs/app_core_theme.dart).
- **Portability**: Codebase uses cross-platform Flutter primitives, making it natively compiled for both Android and iOS targets.
