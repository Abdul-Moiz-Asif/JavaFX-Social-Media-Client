# JavaFX Social Media Client

## Overview
A fully operational desktop social media application engineered using Java and JavaFX 17.0.8[cite: 2]. The application implements a paginated timeline, dynamic interactive features, and persistent state management, completely decoupling frontend GUI logic from backend domain models[cite: 2].

## Core Technical Implementations

### 1. Object-Oriented Architecture
* **Inheritance & Polymorphism:** Designed a scalable hierarchy using a `BaseUser` abstract model, extended by `AdminUser` and `RegularUser` to govern role-based access and permissions[cite: 2].
* **Encapsulation & Composition:** Encapsulated timeline states using independent `Post`, `Comment`, and `Like` models[cite: 2]. Managed scene transitions and shared states via a unified `SceneDetailData` container[cite: 2].
* **Abstraction:** Implemented an abstract `BaseScene` class to enforce a standardized template for all UI rendering across the application[cite: 2].

### 2. Manual JavaFX GUI Engineering
* Bypassed automated UI builders (Scene Builder) to manually code layout managers including `BorderPane`, `VBox`, and `HBox`[cite: 2].
* **Dynamic Rendering:** Engineered custom `ListCell` factories to render complex UI nodes for the paginated feed, integrating expandable comment threads and real-time like toggles within individual `ListView` components[cite: 2].
* **Event-Driven Programming:** Utilized lambda expressions (`setOnAction`, `textProperty().addListener()`) for real-time state updates, including dynamic search filtering for friend lists and theme toggling (Dark Mode)[cite: 2].

### 3. Data Persistence & File Handling
* Engineered a `DataPersistence` module to serialize complex object graphs—including user credentials, session states, and timeline content—to a local text file[cite: 2].
* Implemented automatic I/O file writing upon state alteration (e.g., profile edits, new posts) to ensure seamless data recovery across application restarts[cite: 2].
