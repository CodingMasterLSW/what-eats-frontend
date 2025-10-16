# Data Model: WhatEats Location-Based Video Feed

**Feature**: 001-location-video-feed
**Date**: 2025-10-16
**Context**: Frontend data models for React Native application (TypeScript interfaces)

## Core Entities

### 1. Restaurant

**Purpose**: Represents a dining establishment with location and metadata

**TypeScript Interface**:
```typescript
interface Restaurant {
  id: string;                    // Unique identifier
  name: string;                  // Restaurant name
  cuisineType: string;           // e.g., "Korean", "Italian", "Japanese"
  location: GeoLocation;         // Geographic coordinates
  address?: string;              // Optional full address
  distance?: number;             // Distance from user in kilometers (calculated)
}
```

**Validation Rules**:
- `id`: Non-empty string, unique
- `name`: Non-empty string, 1-100 characters
- `cuisineType`: Non-empty string
- `location`: Valid coordinates (latitude: -90 to 90, longitude: -180 to 180)
- `distance`: Positive number or undefined, max 2.0 (2km radius per spec)

**Relationships**:
- One Restaurant → Many VideoReviews

---

### 2. VideoReview

**Purpose**: Represents a short-form video review of a restaurant

**TypeScript Interface**:
```typescript
interface VideoReview {
  id: string;                    // Unique identifier
  restaurantId: string;          // Foreign key to Restaurant
  restaurant: Restaurant;        // Embedded restaurant data (denormalized from API)
  videoUrl: string;              // Remote video file URL
  thumbnailUrl?: string;         // Optional thumbnail image
  duration: number;              // Video duration in seconds
  fileSize?: number;             // Video file size in bytes (for cache management)
  createdAt?: string;            // ISO timestamp (optional metadata)
}
```

**Validation Rules**:
- `id`: Non-empty string, unique
- `restaurantId`: Non-empty string, must reference valid Restaurant
- `videoUrl`: Valid URL (http/https)
- `duration`: Positive number, typically 15-60 seconds per spec
- `fileSize`: Positive number or undefined

**Relationships**:
- Many VideoReviews → One Restaurant

**State Transitions**:
- PENDING: Video URL received, not yet loaded
- LOADING: Video download/buffering in progress
- READY: Video ready to play
- PLAYING: Video currently playing
- ERROR: Failed to load/play

---

### 3. UserLocation

**Purpose**: Represents user's current geographic position

**TypeScript Interface**:
```typescript
interface UserLocation {
  latitude: number;              // Latitude in decimal degrees
  longitude: number;             // Longitude in decimal degrees
  accuracy?: number;             // Accuracy in meters (optional)
  timestamp: number;             // Unix timestamp (milliseconds)
  isDefaultLocation: boolean;    // True if fallback location (Gangnam)
}
```

**Validation Rules**:
- `latitude`: Number between -90 and 90
- `longitude`: Number between -180 and 180
- `accuracy`: Positive number or undefined, acceptable: 100-500 meters
- `timestamp`: Valid Unix timestamp
- `isDefaultLocation`: Boolean

**Default Values**:
- Fallback location (when permission denied): Seoul Gangnam
  - latitude: 37.5665
  - longitude: 126.9780
  - isDefaultLocation: true

---

### 4. GeoLocation

**Purpose**: Simple coordinate pair for geographic positioning

**TypeScript Interface**:
```typescript
interface GeoLocation {
  latitude: number;
  longitude: number;
}
```

**Validation Rules**:
- `latitude`: Number between -90 and 90
- `longitude`: Number between -180 and 180

---

### 5. VideoFeedState

**Purpose**: Manages the state of the video feed and user's position within it

**TypeScript Interface**:
```typescript
interface VideoFeedState {
  videos: VideoReview[];         // Ordered list of videos (nearest first)
  currentIndex: number;          // Currently visible video index
  viewHistory: string[];         // IDs of viewed videos (for back navigation)
  preloadQueue: string[];        // IDs of videos being preloaded
  hasMore: boolean;              // Whether more videos available from API
  isLoading: boolean;            // Loading state
  error: Error | null;           // Error state
}
```

**Validation Rules**:
- `currentIndex`: Non-negative integer, < videos.length
- `videos`: Array of valid VideoReview objects
- `viewHistory`: Array of video IDs
- `preloadQueue`: Max 2 video IDs (per FR-016)

**State Transitions**:
- INITIAL: Empty state, no location yet
- LOADING_LOCATION: Requesting user location
- LOADING_VIDEOS: Fetching videos from API
- READY: Videos loaded, ready to display
- ERROR: Failed to load location or videos
- EXHAUSTED: No more videos within 2km radius

---

### 6. VideoCacheEntry

**Purpose**: Metadata for cached video files

**TypeScript Interface**:
```typescript
interface VideoCacheEntry {
  videoId: string;               // Video identifier
  videoUrl: string;              // Original remote URL
  localPath: string;             // Local file system path
  fileSize: number;              // File size in bytes
  timestamp: number;             // Unix timestamp when cached
  lastAccessed: number;          // Unix timestamp of last access (for LRU)
}
```

**Validation Rules**:
- `videoId`: Non-empty string, unique
- `videoUrl`: Valid URL
- `localPath`: Valid file system path
- `fileSize`: Positive number
- `timestamp`: Valid Unix timestamp
- `lastAccessed`: Valid Unix timestamp

**Lifecycle**:
- Created when video downloaded to cache
- Updated (`lastAccessed`) when video accessed
- Removed when cache limit exceeded (LRU eviction)

---

### 7. LocationPermissionStatus

**Purpose**: Tracks location permission state

**TypeScript Enum**:
```typescript
enum LocationPermissionStatus {
  NOT_REQUESTED = 'not_requested',
  REQUESTING = 'requesting',
  GRANTED = 'granted',
  DENIED = 'denied',
  BLOCKED = 'blocked'            // Permanently denied (requires settings change)
}
```

---

### 8. VideoPlaybackState

**Purpose**: Tracks individual video playback state

**TypeScript Interface**:
```typescript
interface VideoPlaybackState {
  videoId: string;
  isPlaying: boolean;
  isMuted: boolean;              // Default: true (per clarification)
  currentTime: number;           // Current playback position in seconds
  duration: number;              // Total duration in seconds
  isBuffering: boolean;
  error: Error | null;
}
```

**Validation Rules**:
- `currentTime`: 0 <= currentTime <= duration
- `duration`: Positive number

---

## Data Flow

### 1. App Launch Flow

```
App Launch
  → Request Location Permission
  → Get UserLocation (or use default Gangnam)
  → Fetch VideoReviews from API (with location + 2km radius)
  → Sort by distance (if not server-sorted)
  → Populate VideoFeedState
  → Display first video (autoplay muted)
  → Preload next 2 videos
```

### 2. Scroll Flow

```
User Scrolls Up (next video)
  → Update currentIndex in VideoFeedState
  → Pause previous video
  → Start playing new current video (muted)
  → Update viewHistory
  → Cancel preload jobs for videos no longer needed
  → Preload next 2 videos from current position
```

### 3. Back Scroll Flow

```
User Scrolls Down (previous video)
  → Update currentIndex (decrement)
  → Pause current video
  → Start playing previous video (muted)
  → Load from cache (per FR-014, no re-download)
```

### 4. Cache Management Flow

```
Video Downloaded
  → Create VideoCacheEntry
  → Store metadata in AsyncStorage
  → Check total cache size
  → If > limit (20 videos):
      → Find least recently used entry
      → Delete file from filesystem
      → Remove metadata from AsyncStorage
```

---

## Storage

### AsyncStorage Keys

```typescript
// Cache metadata
const CACHE_METADATA_KEY = '@whateats:video_cache';

// User location (last known)
const LAST_LOCATION_KEY = '@whateats:last_location';

// View history (for analytics/future features)
const VIEW_HISTORY_KEY = '@whateats:view_history';

// Permission status
const PERMISSION_STATUS_KEY = '@whateats:permission_status';
```

### Filesystem Paths

```typescript
// Video cache directory
const VIDEO_CACHE_DIR = `${RNFS.CachesDirectoryPath}/videos`;

// Video file naming convention
const getVideoFilePath = (videoId: string) =>
  `${VIDEO_CACHE_DIR}/${videoId}.mp4`;
```

---

## Summary

**Total Entities**: 8 core types
- 4 domain entities (Restaurant, VideoReview, UserLocation, VideoFeedState)
- 4 supporting types (GeoLocation, VideoCacheEntry, LocationPermissionStatus, VideoPlaybackState)

**Persistence**:
- AsyncStorage: Cache metadata, location, permissions
- Filesystem: Video files (up to 20 cached videos, ~1GB)
- No local database required (API-driven)

**Validation Strategy**:
- Runtime validation using TypeScript type guards
- Yup or Zod schema validation for API responses
- Distance validation (0-2km) enforced at API layer and UI

**Next Steps**: Define API contracts in `/contracts/api-contracts.md`
