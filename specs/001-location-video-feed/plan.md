# Implementation Plan: WhatEats Location-Based Video Feed

**Branch**: `001-location-video-feed` | **Date**: 2025-10-16 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-location-video-feed/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

WhatEats is a location-based short-form video feed for restaurant discovery. Users view restaurant review videos ranked by proximity (within 2km), navigating via vertical scroll (similar to TikTok/Reels). No authentication required. The frontend is built with React Native for cross-platform mobile deployment (iOS + Android), consuming restaurant and video data from external APIs (handled separately).

**Primary Technical Approach**: React Native mobile application with focus on smooth video playback, location services integration, and performant scrolling UX. Server APIs and databases are out of scope for this implementation (handled separately).

## Technical Context

**Language/Version**: JavaScript/TypeScript with React Native (latest stable)
**Primary Dependencies**:
- React Native (core framework)
- React Native Video (video playback)
- React Navigation (if multi-screen needed)
- Geolocation API (device location)
- Axios or Fetch (API communication)

**Storage**:
- AsyncStorage (video cache metadata, view history)
- File system cache (video files for backward navigation)
- No local database required (data from API)

**Testing**:
- Jest (unit tests)
- React Native Testing Library (component tests)
- Detox or similar (E2E tests)

**Target Platform**: iOS 13+ and Android API 23+ (React Native cross-platform)

**Project Type**: Mobile application (React Native)

**Performance Goals**:
- Video transitions < 1 second (per SC-002)
- First video load < 3 seconds after location grant (per SC-001)
- Smooth 60fps scrolling
- Preload 2 videos ahead without blocking UI

**Constraints**:
- Video autoplay muted (unmute on tap)
- 2km search radius maximum
- Must handle denied location permission gracefully
- Backward navigation without re-download (cache required)

**Scale/Scope**:
- Single-screen vertical feed
- Support 20+ cached videos in memory
- Handle poor network conditions (4G minimum per SC-005)
- Anonymous users only (no auth)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Status**: Constitution file contains only template placeholders. No specific project principles defined yet.

**Assessment**: No violations to check. Constitution should be established if architectural principles are needed.

**Recommendation**: For this MVP, standard React Native best practices will suffice:
- Component-based architecture
- Functional components with hooks
- Clear separation: UI components, business logic (hooks/services), API layer
- Test coverage for critical paths

## Project Structure

### Documentation (this feature)

```
specs/001-location-video-feed/
├── spec.md              # Feature specification (completed)
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command - TBD)
├── data-model.md        # Phase 1 output (/speckit.plan command - TBD)
├── quickstart.md        # Phase 1 output (/speckit.plan command - TBD)
├── contracts/           # Phase 1 output (/speckit.plan command - TBD)
│   └── api-contracts.md # API contract definitions
├── checklists/
│   └── requirements.md  # Spec quality checklist (completed)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT YET)
```

### Source Code (repository root)

```
# React Native Mobile Application Structure

/
├── src/
│   ├── components/           # React components
│   │   ├── VideoFeed/        # Main video feed container
│   │   │   ├── VideoFeed.tsx
│   │   │   ├── VideoFeed.styles.ts
│   │   │   └── VideoFeed.test.tsx
│   │   ├── VideoPlayer/      # Individual video player
│   │   │   ├── VideoPlayer.tsx
│   │   │   ├── VideoPlayer.styles.ts
│   │   │   └── VideoPlayer.test.tsx
│   │   ├── RestaurantOverlay/ # Restaurant info overlay
│   │   │   ├── RestaurantOverlay.tsx
│   │   │   ├── RestaurantOverlay.styles.ts
│   │   │   └── RestaurantOverlay.test.tsx
│   │   └── LocationPermission/ # Location permission UI
│   │       ├── LocationPermissionPrompt.tsx
│   │       └── LocationPermissionPrompt.test.tsx
│   │
│   ├── hooks/                # Custom React hooks
│   │   ├── useLocation.ts    # Location services hook
│   │   ├── useVideoFeed.ts   # Feed state management
│   │   ├── useVideoCache.ts  # Video caching logic
│   │   └── useVideoPreload.ts # Preloading logic
│   │
│   ├── services/             # Business logic & API
│   │   ├── api/
│   │   │   ├── restaurantApi.ts  # Restaurant data fetching
│   │   │   └── apiClient.ts      # HTTP client config
│   │   ├── location/
│   │   │   ├── locationService.ts # Geolocation wrapper
│   │   │   └── locationUtils.ts   # Distance calculations
│   │   └── video/
│   │       ├── videoCacheService.ts # Cache management
│   │       └── videoPreloader.ts    # Preload logic
│   │
│   ├── types/                # TypeScript definitions
│   │   ├── restaurant.ts
│   │   ├── video.ts
│   │   ├── location.ts
│   │   └── api.ts
│   │
│   ├── constants/            # App constants
│   │   ├── config.ts         # App configuration
│   │   └── locations.ts      # Default locations (Gangnam fallback)
│   │
│   ├── utils/                # Utility functions
│   │   ├── distance.ts       # Distance calculations
│   │   └── validators.ts     # Data validation
│   │
│   └── App.tsx               # Root component
│
├── __tests__/                # Test files
│   ├── integration/
│   │   └── videoFeed.integration.test.tsx
│   └── e2e/
│       └── app.e2e.test.ts
│
├── android/                  # Android native code (generated)
├── ios/                      # iOS native code (generated)
│
├── package.json
├── tsconfig.json
├── jest.config.js
├── .eslintrc.js
└── README.md
```

**Structure Decision**: Standard React Native mobile application structure with feature-based component organization. Separation of concerns through hooks (state management), services (business logic/API), and components (UI). TypeScript for type safety. No backend code in this repository - API/database handled separately per user requirements.

## Complexity Tracking

*Fill ONLY if Constitution Check has violations that must be justified*

No violations - constitution not yet established. Standard React Native patterns sufficient for MVP.

