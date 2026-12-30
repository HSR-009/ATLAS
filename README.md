
# ATLAS — Automated Task & Logistics Assignment System

## Overview

ATLAS is a native Android application prototype designed to simplify event management, task assignment and volunteer coordination.

The project addresses the fragmented communication workflows commonly used during events, where task assignments, updates and responsibilities are often managed through group chats and verbal instructions.

ATLAS explores a centralized approach to organizing events, departments, volunteers and tasks through a structured mobile interface.

## Demo Video

[Watch the Application Demo](https://drive.google.com/file/d/1_BM7yYX8_ria0mpg7qiKp0-WzKc2W0Tb/view?usp=drive_link)

## Features

### Event Management
- Event creation and organization
- Event status and progress tracking
- Department management
- Volunteer management

### Task Management
- Task creation and assignment
- Priority levels and due dates
- Task completion tracking
- Department-wise task organization

### User Experience
- Organizer and volunteer interface flows
- Event search and filtering
- Dashboard statistics
- Activity history
- Local user profiles

### Offline Functionality
- Local data persistence using Room
- Offline access to events and tasks
- Preloaded demonstration data

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Kotlin |
| UI Framework | Jetpack Compose |
| Design System | Material 3 |
| Architecture | MVVM |
| Database | Room |
| Asynchronous Operations | Kotlin Coroutines |
| Navigation | Jetpack Navigation Compose |
| Development Environment | Android Studio |

## Application Architecture

The application follows an MVVM-based architecture with a repository layer to separate user interface components, application state and database operations.

```text
Jetpack Compose UI
        |
        v
    ViewModel
        |
        v
    Repository
        |
        v
   Room DAO Layer
        |
        v
   Local Database
```

## Installation and Usage

### Requirements

- Android Studio
- Android SDK 35
- Android device or emulator running Android 7.0 or above

### Setup

```bash
git clone https://github.com/HSR-009/ATLAS.git
cd ATLAS
```

1. Open the project in Android Studio.
2. Allow Gradle synchronization to complete.
3. Select an Android emulator or connected device.
4. Build and run the application.

## Learning Outcomes

- Native Android application development using Kotlin
- Declarative UI development with Jetpack Compose
- MVVM architecture and separation of concerns
- Local database integration using Room
- State management and asynchronous operations
- Designing role-specific application workflows
- Translating practical requirements into software functionality

## Scope and Limitations

- ATLAS is a functional prototype intended for demonstration and learning.
- Application data is stored locally on the device.
- Cross-device synchronization and a centralized backend are not implemented.
- Authentication screens demonstrate user onboarding flows rather than verified account authentication.
- Google Sign-In is simulated.
- The current logout implementation clears locally stored application data.

## Project Status

Android Application Prototype

This repository documents the implementation of an offline event management and task coordination application, with a focus on mobile development, application architecture and practical problem-solving.
