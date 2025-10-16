# Tasks: WhatEats Location-Based Video Feed

**Input**: Design documents from `/specs/001-location-video-feed/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/api-contracts.md, quickstart.md

**Tests**: Not explicitly requested in feature specification - tests are OPTIONAL for this implementation

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions
- React Native single project structure
- All source files in `src/`
- Tests in `__tests__/` (optional)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic React Native structure

- [ ] T001 Create React Native project with TypeScript template at repository root
- [ ] T002 Install core dependencies (react-native-video, @react-native-community/geolocation, react-native-fs, axios, react-native-config)
- [ ] T003 [P] Configure TypeScript with path aliases in tsconfig.json
- [ ] T004 [P] Configure ESLint and Prettier in .eslintrc.js
- [ ] T005 [P] Configure Jest for testing in jest.config.js
- [ ] T006 Create project directory structure (src/components, src/hooks, src/services, src/types, src/constants, src/utils)
- [ ] T007 [P] Configure iOS permissions for location in ios/WhatEats/Info.plist
- [ ] T008 [P] Configure Android permissions for location in android/app/src/main/AndroidManifest.xml
- [ ] T009 [P] Create environment configuration file .env with API settings
- [ ] T010 Run pod install for iOS dependencies in ios/ directory

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T011 [P] Define TypeScript interfaces for Restaurant, VideoReview, UserLocation, GeoLocation in src/types/restaurant.ts
- [ ] T012 [P] Define TypeScript interfaces for VideoFeedState, VideoCacheEntry, VideoPlaybackState in src/types/video.ts
- [ ] T013 [P] Define TypeScript enum for LocationPermissionStatus in src/types/location.ts
- [ ] T014 [P] Define API response types (ApiResponse, ApiError, PaginationInfo) in src/types/api.ts
- [ ] T015 [P] Create configuration constants (API_CONFIG, CACHE_CONFIG, LOCATION_CONFIG, VIDEO_CONFIG) in src/constants/config.ts
- [ ] T016 [P] Create default location constants (Gangnam fallback coordinates) in src/constants/locations.ts
- [ ] T017 Create Axios API client with interceptors in src/services/api/apiClient.ts
- [ ] T018 Implement Haversine distance calculation utility in src/utils/distance.ts
- [ ] T019 [P] Implement data validation utilities in src/utils/validators.ts
- [ ] T020 Setup error boundary component in src/components/ErrorBoundary.tsx

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - View Nearest Restaurant Video (Priority: P1) 🎯 MVP

**Goal**: User opens the app and immediately sees a video review of a restaurant near their current location without any login or registration

**Independent Test**: Open the app from any location, grant location permission, verify that a video appears showing a restaurant review with restaurant name and distance displayed

### Implementation for User Story 1

- [ ] T021 [P] [US1] Create location service wrapper for geolocation in src/services/location/locationService.ts
- [ ] T022 [P] [US1] Implement location utilities (distance validation, coordinate validation) in src/services/location/locationUtils.ts
- [ ] T023 [P] [US1] Create restaurant API service for fetching nearby videos in src/services/api/restaurantApi.ts
- [ ] T024 [US1] Implement useLocation custom hook for location state management in src/hooks/useLocation.ts
- [ ] T025 [P] [US1] Create LocationPermissionPrompt component in src/components/LocationPermission/LocationPermissionPrompt.tsx
- [ ] T026 [P] [US1] Create LocationPermissionPrompt styles in src/components/LocationPermission/LocationPermissionPrompt.styles.ts
- [ ] T027 [P] [US1] Create VideoPlayer component with autoplay and mute controls in src/components/VideoPlayer/VideoPlayer.tsx
- [ ] T028 [P] [US1] Create VideoPlayer styles in src/components/VideoPlayer/VideoPlayer.styles.ts
- [ ] T029 [P] [US1] Create RestaurantOverlay component for displaying restaurant info in src/components/RestaurantOverlay/RestaurantOverlay.tsx
- [ ] T030 [P] [US1] Create RestaurantOverlay styles in src/components/RestaurantOverlay/RestaurantOverlay.styles.ts
- [ ] T031 [US1] Integrate location service in App.tsx to request permission on app launch
- [ ] T032 [US1] Implement API call to fetch nearest restaurant video in App.tsx
- [ ] T033 [US1] Implement fallback to Gangnam location when permission denied in App.tsx
- [ ] T034 [US1] Display first video with VideoPlayer and RestaurantOverlay in App.tsx
- [ ] T035 [US1] Add loading states and error handling for location and video loading in App.tsx
- [ ] T036 [US1] Implement tap-to-unmute/mute functionality in VideoPlayer component

**Checkpoint**: At this point, User Story 1 should be fully functional - user can open app, see permission prompt, and view one restaurant video with info overlay

---

## Phase 4: User Story 2 - Browse Multiple Restaurant Videos (Priority: P2)

**Goal**: User can discover additional restaurant options by scrolling through multiple video reviews, with each scroll action revealing the next nearest restaurant option

**Independent Test**: Scroll vertically from bottom to top multiple times and verify that each scroll loads a new video of a different restaurant, ranked by proximity

### Implementation for User Story 2

- [ ] T037 [P] [US2] Implement video preloader service for background downloading in src/services/video/videoPreloader.ts
- [ ] T038 [US2] Implement useVideoFeed custom hook for feed state management in src/hooks/useVideoFeed.ts
- [ ] T039 [US2] Implement useVideoPreload custom hook for managing preload queue in src/hooks/useVideoPreload.ts
- [ ] T040 [P] [US2] Create VideoFeed container component with FlatList in src/components/VideoFeed/VideoFeed.tsx
- [ ] T041 [P] [US2] Create VideoFeed styles with snap scrolling configuration in src/components/VideoFeed/VideoFeed.styles.ts
- [ ] T042 [US2] Implement pagination logic to fetch next 20 videos in useVideoFeed hook
- [ ] T043 [US2] Implement FlatList scroll handlers (onViewableItemsChanged) in VideoFeed component
- [ ] T044 [US2] Implement automatic pause of previous video on scroll in VideoFeed component
- [ ] T045 [US2] Implement automatic play of current video on scroll in VideoFeed component
- [ ] T046 [US2] Implement preload next 2 videos logic using useVideoPreload hook
- [ ] T047 [US2] Add loading indicator for fetching more videos in VideoFeed component
- [ ] T048 [US2] Implement end-of-content message when no more videos available in VideoFeed component
- [ ] T049 [US2] Refactor App.tsx to use VideoFeed component instead of single video
- [ ] T050 [US2] Optimize FlatList with performance props (removeClippedSubviews, windowSize, getItemLayout)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work - user can scroll through multiple videos smoothly with next videos preloaded

---

## Phase 5: User Story 3 - Return to Previously Viewed Video (Priority: P3)

**Goal**: User can scroll in the reverse direction (top to bottom) to return to previously viewed restaurant videos without re-downloading

**Independent Test**: Scroll through 3 videos forward, then scroll from top to bottom to verify the previous videos reappear in reverse order without network requests

### Implementation for User Story 3

- [ ] T051 [P] [US3] Implement video cache service with LRU eviction in src/services/video/videoCacheService.ts
- [ ] T052 [US3] Implement useVideoCache custom hook for cache state management in src/hooks/useVideoCache.ts
- [ ] T053 [US3] Create AsyncStorage keys for cache metadata in src/constants/config.ts
- [ ] T054 [US3] Implement cache metadata storage/retrieval in videoCacheService
- [ ] T055 [US3] Implement video download to local filesystem using react-native-fs in videoCacheService
- [ ] T056 [US3] Implement cache size limit (20 videos max) with LRU eviction in videoCacheService
- [ ] T057 [US3] Update VideoPlayer to check cache before downloading in src/components/VideoPlayer/VideoPlayer.tsx
- [ ] T058 [US3] Implement backward scroll detection in VideoFeed component
- [ ] T059 [US3] Update useVideoFeed to track viewHistory for backward navigation
- [ ] T060 [US3] Implement boundary condition (cannot scroll beyond first video) in VideoFeed component
- [ ] T061 [US3] Integrate cache service with preloader to cache downloaded videos
- [ ] T062 [US3] Implement video restart from beginning when returning to previous video in VideoPlayer

**Checkpoint**: All user stories should now be independently functional - forward scroll, backward scroll, and caching all work seamlessly

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories and final quality assurance

- [ ] T063 [P] Add proper error messages for network failures across all API calls
- [ ] T064 [P] Implement retry logic with exponential backoff (3 attempts) in API client
- [ ] T065 [P] Add loading skeletons for better UX in VideoFeed component
- [ ] T066 Optimize video playback performance (hardware acceleration settings)
- [ ] T067 [P] Add console logging for debugging location, API calls, and cache operations
- [ ] T068 Test app on physical iOS device with real location
- [ ] T069 Test app on physical Android device with real location
- [ ] T070 Verify performance metrics (SC-001: first video < 3s, SC-002: transition < 1s)
- [ ] T071 Test with poor network conditions (4G minimum per SC-005)
- [ ] T072 Test edge case: location permission denied (should use Gangnam fallback)
- [ ] T073 Test edge case: no videos available in area (should show appropriate message)
- [ ] T074 Test edge case: video fails to load (should show error and skip to next)
- [ ] T075 [P] Update README.md with setup instructions
- [ ] T076 Run through quickstart.md validation scenarios
- [ ] T077 Code cleanup and refactoring for consistency
- [ ] T078 Final build test for iOS (npm run ios)
- [ ] T079 Final build test for Android (npm run android)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User Story 1 (Phase 3): Can start after Foundational - No dependencies on other stories
  - User Story 2 (Phase 4): Can start after Foundational - Depends on US1 components being available (VideoPlayer, RestaurantOverlay)
  - User Story 3 (Phase 5): Can start after Foundational - Depends on US2 (VideoFeed component) being available
- **Polish (Phase 6)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Independent - Core functionality (location + single video)
- **User Story 2 (P2)**: Builds on US1 - Reuses VideoPlayer and RestaurantOverlay components from US1
- **User Story 3 (P3)**: Builds on US2 - Adds caching to existing scroll behavior from US2

### Within Each User Story

**User Story 1:**
- T021-T023 (services) can run in parallel
- T024 (hook) depends on T021-T022 (location services)
- T025-T030 (components) can run in parallel after services
- T031-T036 (integration in App.tsx) runs sequentially after components

**User Story 2:**
- T037 (preloader service) independent
- T038-T039 (hooks) depend on T037
- T040-T041 (VideoFeed component) can run in parallel with hooks
- T042-T050 (integration and optimization) run sequentially

**User Story 3:**
- T051 (cache service) independent
- T052 (cache hook) depends on T051
- T053-T056 (cache implementation details) run sequentially
- T057-T062 (integration with existing components) run sequentially

### Parallel Opportunities

- **Phase 1 (Setup)**: T003, T004, T005, T007, T008, T009 can run in parallel
- **Phase 2 (Foundational)**: T011, T012, T013, T014, T015, T016, T019, T020 can run in parallel
- **User Story 1**: T021, T022, T023 (services) in parallel, then T025, T026, T027, T028, T029, T030 (components) in parallel
- **User Story 2**: T037 and T040, T041 can run in parallel
- **Polish Phase**: T063, T064, T065, T067, T075 can run in parallel

---

## Parallel Example: User Story 1

```bash
# Launch all services for User Story 1 together:
Task: "Create location service wrapper for geolocation in src/services/location/locationService.ts"
Task: "Implement location utilities in src/services/location/locationUtils.ts"
Task: "Create restaurant API service in src/services/api/restaurantApi.ts"

# Then launch all components for User Story 1 together:
Task: "Create LocationPermissionPrompt component in src/components/LocationPermission/LocationPermissionPrompt.tsx"
Task: "Create VideoPlayer component in src/components/VideoPlayer/VideoPlayer.tsx"
Task: "Create RestaurantOverlay component in src/components/RestaurantOverlay/RestaurantOverlay.tsx"
Task: "Create LocationPermissionPrompt styles"
Task: "Create VideoPlayer styles"
Task: "Create RestaurantOverlay styles"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001-T010)
2. Complete Phase 2: Foundational (T011-T020) - CRITICAL
3. Complete Phase 3: User Story 1 (T021-T036)
4. **STOP and VALIDATE**: Test User Story 1 independently
   - Open app
   - Grant location permission
   - Verify single video plays with restaurant info
   - Test fallback location when permission denied
   - Test tap-to-unmute functionality
5. Deploy/demo if ready

### Incremental Delivery

1. **Foundation** (Setup + Foundational) → Project structure and types ready
2. **MVP** (+ User Story 1) → Test independently → Can view single nearest restaurant video
3. **Enhanced** (+ User Story 2) → Test independently → Can scroll through multiple videos
4. **Complete** (+ User Story 3) → Test independently → Can navigate backward with caching
5. **Polished** (+ Polish phase) → Production ready

### MVP Success Criteria Validation

After completing User Story 1 (MVP):
- ✅ SC-001: Users can see first restaurant video within 3 seconds of granting location permission
- ✅ SC-003: System successfully obtains user location in 95% of cases where location services are enabled
- ✅ SC-007: System handles absence of location permission gracefully with fallback location
- ✅ SC-008: Zero authentication barriers - 100% of users can access content immediately

After completing User Story 2:
- ✅ SC-002: Users can navigate to next video with transition completing in under 1 second
- ✅ SC-004: 90% of users can complete core flow without errors on first attempt
- ✅ SC-005: System maintains smooth video playback for users with 4G or better
- ✅ SC-006: Videos are correctly ranked by proximity

After completing User Story 3:
- ✅ All success criteria met
- ✅ Backward navigation works without re-downloading

---

## Notes

- **[P]** tasks = different files, no dependencies, can run in parallel
- **[Story]** label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group of tasks
- Stop at any checkpoint to validate story independently
- Tests are optional for this feature (not explicitly requested in spec)
- Mock data approach: Initially use mock API responses during development (see contracts/api-contracts.md for mock examples)
- Focus on smooth 60fps scrolling and quick video transitions per performance goals
- All paths assume React Native single project structure from plan.md

## Task Count Summary

- **Total Tasks**: 79
- **Phase 1 (Setup)**: 10 tasks
- **Phase 2 (Foundational)**: 10 tasks (BLOCKING)
- **Phase 3 (User Story 1 - MVP)**: 16 tasks
- **Phase 4 (User Story 2)**: 14 tasks
- **Phase 5 (User Story 3)**: 12 tasks
- **Phase 6 (Polish)**: 17 tasks

**Suggested MVP Scope**: Complete through Phase 3 (36 tasks total) for initial demo/validation
