# Research: WhatEats Location-Based Video Feed

**Feature**: 001-location-video-feed
**Date**: 2025-10-16
**Purpose**: Research technical decisions and best practices for React Native video feed implementation

## Research Questions & Decisions

### 1. Video Playback Library for React Native

**Question**: Which library provides best performance for short-form video with autoplay and preloading?

**Decision**: react-native-video

**Rationale**:
- Industry standard for React Native video playback
- Supports autoplay, muting, and playback controls
- Good performance with hardware acceleration
- Active maintenance and community support
- Works on both iOS and Android
- Supports local file caching for offline playback

**Alternatives Considered**:
- expo-av: Good but tied to Expo ecosystem
- react-native-video-player: Less maintained, fewer features
- Native modules (AVPlayer/ExoPlayer): Unnecessary complexity for MVP

**Implementation Notes**:
- Use `react-native-video` v6.x (latest stable)
- Enable hardware acceleration via `useTextureView={true}` (Android)
- Set `muted={true}` by default per requirements
- Use `paused` prop for play/pause control

---

### 2. Vertical Scroll Implementation

**Question**: Best approach for TikTok-style vertical video scrolling with snap behavior?

**Decision**: FlatList with pagingEnabled + custom snap logic

**Rationale**:
- FlatList is React Native's performant list component
- Built-in support for pagination and item reuse
- Can implement `onViewableItemsChanged` for active video detection
- `snapToInterval` provides snap-to-item behavior
- Works well with video preloading strategy

**Alternatives Considered**:
- ScrollView: Doesn't support windowing/virtualization (poor performance with many videos)
- Custom PanResponder: Overly complex, reinventing the wheel
- Third-party libraries (react-native-snap-carousel): Additional dependency, not needed

**Implementation Notes**:
```typescript
<FlatList
  data={videos}
  pagingEnabled
  snapToInterval={screenHeight}
  decelerationRate="fast"
  onViewableItemsChanged={handleViewableItemsChanged}
  viewabilityConfig={{ itemVisiblePercentThreshold: 50 }}
  getItemLayout={(data, index) => ({
    length: screenHeight,
    offset: screenHeight * index,
    index
  })}
/>
```

---

### 3. Location Services Integration

**Question**: How to handle location permission and geolocation across iOS/Android?

**Decision**: @react-native-community/geolocation

**Rationale**:
- Official React Native community package
- Unified API for iOS and Android
- Handles permission requests properly on both platforms
- Good accuracy for our 2km radius requirement (100-500m acceptable per spec)
- Supports watchPosition for location updates

**Alternatives Considered**:
- Expo Location: Requires Expo, we're using React Native CLI
- react-native-geolocation-service: Similar but less official support
- Native modules: Unnecessary for this use case

**Implementation Notes**:
```typescript
import Geolocation from '@react-native-community/geolocation';

// Request permission first (use react-native-permissions)
Geolocation.getCurrentPosition(
  position => {
    const {latitude, longitude} = position.coords;
    // Use for API call
  },
  error => {
    // Fall back to Seoul Gangnam (37.5665° N, 126.9780° E)
  },
  {enableHighAccuracy: false, timeout: 15000, maximumAge: 10000}
);
```

---

### 4. Video Caching Strategy

**Question**: How to implement video caching for backward navigation without re-download?

**Decision**: react-native-fs + LRU cache strategy

**Rationale**:
- `react-native-fs` provides file system access for video storage
- Implement LRU (Least Recently Used) cache to manage storage
- Cache up to 20 videos as per scale/scope
- AsyncStorage tracks cache metadata (URLs, file paths, timestamps)
- Automatic cleanup when cache limit exceeded

**Alternatives Considered**:
- AsyncStorage only: Can't store large binary data efficiently
- react-native-cachestore: Overkill for simple video caching
- No caching: Violates FR-014 requirement

**Implementation Notes**:
```typescript
// Cache structure
{
  videoId: {
    url: string,
    localPath: string,
    timestamp: number,
    size: number
  }
}

// Maximum 20 videos, ~50MB each = 1GB max cache
// Remove oldest when limit exceeded
```

---

### 5. Video Preloading Implementation

**Question**: How to preload 2 videos ahead without blocking UI?

**Decision**: Background download queue with react-native-fs

**Rationale**:
- Download next 2 videos in background using `react-native-fs.downloadFile()`
- Queue-based system prevents downloading same video multiple times
- Cancellable downloads if user scrolls past
- Priority queue: immediate next > second next
- Non-blocking, happens concurrently with playback

**Alternatives Considered**:
- Prefetch API: Less control over download lifecycle
- Native module: Unnecessary complexity
- No preloading: Violates FR-016 and performance requirements

**Implementation Notes**:
```typescript
const preloadQueue = useRef<Map<string, DownloadJob>>(new Map());

function preloadVideo(videoId: string, priority: number) {
  if (preloadQueue.current.has(videoId)) return;

  const job = RNFS.downloadFile({
    fromUrl: videoUrl,
    toFile: localPath,
    background: true,
    progressDivider: 10,
  });

  preloadQueue.current.set(videoId, job);
}
```

---

### 6. State Management Approach

**Question**: What state management solution for feed state, location, and video playback?

**Decision**: React Context + Custom Hooks (no external state library)

**Rationale**:
- Relatively simple state requirements (single feed, no complex data flow)
- Context API + hooks sufficient for location and feed state
- Avoids Redux/MobX overhead for MVP
- Easier to test and reason about
- Can upgrade later if needed

**Alternatives Considered**:
- Redux: Overkill for this feature, adds boilerplate
- MobX: Unnecessary for simple state
- Zustand: Good option but not needed for MVP
- Recoil: Too experimental

**Implementation Notes**:
```typescript
// LocationContext for user location
// VideoFeedContext for feed state (current index, videos, cache)
// Individual component state for UI (muted/unmuted, loading)
```

---

### 7. API Communication

**Question**: How to structure API calls to external restaurant/video service?

**Decision**: Axios with TypeScript interfaces

**Rationale**:
- Axios provides clean API, interceptors for error handling
- TypeScript interfaces ensure type safety for API responses
- Easy to mock for testing
- Request/response interceptors for logging and error handling
- Timeout configuration for poor network conditions

**Alternatives Considered**:
- Fetch API: Less features, manual error handling
- React Query: Overkill for simple API calls (good for future enhancement)
- GraphQL: Server using REST (per user note about handling backend)

**Implementation Notes**:
```typescript
// API Contract (to be defined in contracts/)
interface RestaurantVideo {
  id: string;
  restaurantId: string;
  restaurantName: string;
  cuisineType: string;
  videoUrl: string;
  duration: number;
  location: {
    latitude: number;
    longitude: number;
  };
  distance?: number; // Calculated by server or client
}

interface GetVideosRequest {
  latitude: number;
  longitude: number;
  radius: number; // 2000 meters
  limit?: number;
}

interface GetVideosResponse {
  videos: RestaurantVideo[];
  hasMore: boolean;
}
```

---

### 8. Distance Calculation

**Question**: Should distance be calculated client-side or rely on server?

**Decision**: Prefer server-side, fallback to client-side Haversine formula

**Rationale**:
- User indicated "distance calculator may be supplied by API server"
- Server can provide pre-sorted results by distance
- Client fallback using Haversine formula if server doesn't provide distance
- Simple straight-line distance acceptable per assumptions

**Alternatives Considered**:
- Client-only: More work, but gives control
- Server-only: Dependent on server implementation

**Implementation Notes**:
```typescript
// Haversine formula for client-side distance calculation
function calculateDistance(
  lat1: number, lon1: number,
  lat2: number, lon2: number
): number {
  const R = 6371; // Earth radius in km
  const dLat = toRad(lat2 - lat1);
  const dLon = toRad(lon2 - lon1);

  const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
    Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) *
    Math.sin(dLon/2) * Math.sin(dLon/2);

  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  return R * c; // Distance in km
}
```

---

### 9. Error Handling & Loading States

**Question**: Best practices for network errors, loading states, and edge cases?

**Decision**: Comprehensive error boundaries + fallback UI components

**Rationale**:
- React Error Boundaries catch render errors
- Custom error states for network failures (per FR-010)
- Loading skeletons for video loading (per FR-011)
- Toast/snackbar for transient errors
- Fallback content when no videos available (per FR-012)

**Implementation Notes**:
- `ErrorBoundary` component wrapping app
- `LoadingSpinner` component for initial load
- `ErrorView` component for failed video loads
- `EmptyState` component for no videos available
- Retry mechanism for failed API calls (3 attempts with exponential backoff)

---

### 10. Performance Optimization

**Question**: How to ensure 60fps scrolling and smooth video transitions?

**Decision**: Multiple optimization strategies

**Rationale**:
- FlatList optimization props (`removeClippedSubviews`, `maxToRenderPerBatch`)
- Video optimization (lower resolution for thumbnails, full quality on play)
- Use `InteractionManager` to defer non-critical work
- Memoize expensive components with `React.memo`
- Avoid anonymous functions in render
- Use `getItemLayout` for FlatList (eliminates layout calculation)

**Implementation Notes**:
```typescript
<FlatList
  data={videos}
  renderItem={renderVideoItem}
  keyExtractor={item => item.id}
  removeClippedSubviews={true}
  maxToRenderPerBatch={3}
  updateCellsBatchingPeriod={50}
  windowSize={5}
  getItemLayout={getItemLayout}
  initialNumToRender={2}
/>
```

---

## Summary

All technical decisions resolved. No blocking unknowns remain. Ready to proceed to Phase 1 (Design & Contracts).

**Key Technology Stack**:
- React Native + TypeScript
- react-native-video (playback)
- @react-native-community/geolocation (location)
- react-native-fs (caching)
- Axios (API communication)
- Jest + React Native Testing Library (testing)

**Architecture Pattern**:
- Component-based UI (functional components + hooks)
- Custom hooks for business logic
- Service layer for API and platform integrations
- Context API for global state
- TypeScript for type safety

**Next Steps**: Proceed to Phase 1 - Generate data model and API contracts
