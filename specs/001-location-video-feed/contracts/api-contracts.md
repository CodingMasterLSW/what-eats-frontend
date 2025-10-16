# API Contracts: WhatEats Location-Based Video Feed

**Feature**: 001-location-video-feed
**Date**: 2025-10-16
**Purpose**: Define expected API contracts between React Native frontend and backend server

**Note**: Backend implementation handled separately by user. This document specifies expected contract from frontend perspective.

---

## Base Configuration

**Base URL**: `TBD` (to be configured in environment)
**Protocol**: REST over HTTPS
**Content-Type**: `application/json`
**Authentication**: None required (anonymous users per FR-009)

---

## Endpoints

### 1. Get Nearby Restaurant Videos

**Endpoint**: `GET /api/videos/nearby`

**Purpose**: Fetch restaurant videos near a location, sorted by proximity

**Request Parameters** (Query String):

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| latitude | number | Yes | User's latitude | 37.5665 |
| longitude | number | Yes | User's longitude | 126.9780 |
| radius | number | No | Search radius in meters (default: 2000) | 2000 |
| limit | number | No | Maximum videos to return (default: 20) | 20 |
| offset | number | No | Pagination offset (default: 0) | 0 |

**Example Request**:
```http
GET /api/videos/nearby?latitude=37.5665&longitude=126.9780&radius=2000&limit=20
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "videos": [
      {
        "id": "video_001",
        "restaurantId": "rest_123",
        "restaurant": {
          "id": "rest_123",
          "name": "Gangnam Grill",
          "cuisineType": "Korean BBQ",
          "location": {
            "latitude": 37.5665,
            "longitude": 126.9780
          },
          "address": "123 Gangnam-daero, Seoul",
          "distance": 0.5
        },
        "videoUrl": "https://cdn.whateats.com/videos/video_001.mp4",
        "thumbnailUrl": "https://cdn.whateats.com/thumbnails/video_001.jpg",
        "duration": 45,
        "fileSize": 15728640,
        "createdAt": "2025-10-15T10:30:00Z"
      },
      {
        "id": "video_002",
        "restaurantId": "rest_124",
        "restaurant": {
          "id": "rest_124",
          "name": "Sushi Garden",
          "cuisineType": "Japanese",
          "location": {
            "latitude": 37.5668,
            "longitude": 126.9785
          },
          "address": "456 Teheran-ro, Seoul",
          "distance": 0.7
        },
        "videoUrl": "https://cdn.whateats.com/videos/video_002.mp4",
        "thumbnailUrl": "https://cdn.whateats.com/thumbnails/video_002.jpg",
        "duration": 52,
        "fileSize": 18874368,
        "createdAt": "2025-10-14T15:20:00Z"
      }
    ],
    "pagination": {
      "limit": 20,
      "offset": 0,
      "total": 45,
      "hasMore": true
    }
  }
}
```

**Error Responses**:

**400 Bad Request** (Invalid parameters):
```json
{
  "success": false,
  "error": {
    "code": "INVALID_PARAMETERS",
    "message": "Invalid latitude or longitude",
    "details": {
      "latitude": "Must be between -90 and 90"
    }
  }
}
```

**404 Not Found** (No videos in area):
```json
{
  "success": false,
  "error": {
    "code": "NO_VIDEOS_FOUND",
    "message": "No restaurant videos found within 2km",
    "details": {}
  }
}
```

**500 Internal Server Error**:
```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred",
    "details": {}
  }
}
```

**Validation Rules**:
- `latitude`: -90 to 90
- `longitude`: -180 to 180
- `radius`: 1 to 2000 meters (2km max per FR-003)
- `limit`: 1 to 100
- `offset`: >= 0

**Expected Behavior**:
- Videos MUST be sorted by distance (nearest first) - per FR-003
- Distance SHOULD be calculated by server (preferred) or can be calculated by client
- Videos beyond 2km radius MUST NOT be included
- Response SHOULD include `hasMore` flag for pagination

---

### 2. Get Video by ID

**Endpoint**: `GET /api/videos/:videoId`

**Purpose**: Fetch a specific video by ID (used for refreshing or deep linking)

**Request Parameters**:

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| videoId | string | Yes | Video identifier (path parameter) | video_001 |

**Example Request**:
```http
GET /api/videos/video_001
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "video": {
      "id": "video_001",
      "restaurantId": "rest_123",
      "restaurant": {
        "id": "rest_123",
        "name": "Gangnam Grill",
        "cuisineType": "Korean BBQ",
        "location": {
          "latitude": 37.5665,
          "longitude": 126.9780
        },
        "address": "123 Gangnam-daero, Seoul"
      },
      "videoUrl": "https://cdn.whateats.com/videos/video_001.mp4",
      "thumbnailUrl": "https://cdn.whateats.com/thumbnails/video_001.jpg",
      "duration": 45,
      "fileSize": 15728640,
      "createdAt": "2025-10-15T10:30:00Z"
    }
  }
}
```

**Error Responses**:

**404 Not Found**:
```json
{
  "success": false,
  "error": {
    "code": "VIDEO_NOT_FOUND",
    "message": "Video not found",
    "details": {
      "videoId": "video_001"
    }
  }
}
```

---

### 3. Health Check (Optional but Recommended)

**Endpoint**: `GET /api/health`

**Purpose**: Check API availability

**Example Request**:
```http
GET /api/health
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "timestamp": "2025-10-16T12:00:00Z"
  }
}
```

---

## Data Types

### Common Types

```typescript
// Shared TypeScript interfaces matching API responses

interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: ApiError;
}

interface ApiError {
  code: string;
  message: string;
  details: Record<string, any>;
}

interface PaginationInfo {
  limit: number;
  offset: number;
  total: number;
  hasMore: boolean;
}

interface LocationCoordinates {
  latitude: number;
  longitude: number;
}

interface RestaurantResponse {
  id: string;
  name: string;
  cuisineType: string;
  location: LocationCoordinates;
  address?: string;
  distance?: number;  // in kilometers
}

interface VideoResponse {
  id: string;
  restaurantId: string;
  restaurant: RestaurantResponse;
  videoUrl: string;
  thumbnailUrl?: string;
  duration: number;  // seconds
  fileSize?: number;  // bytes
  createdAt?: string;  // ISO 8601
}

interface GetVideosResponse {
  videos: VideoResponse[];
  pagination: PaginationInfo;
}
```

---

## Error Codes

| Code | HTTP Status | Description | Frontend Action |
|------|-------------|-------------|-----------------|
| INVALID_PARAMETERS | 400 | Invalid request parameters | Show error, validate inputs |
| NO_VIDEOS_FOUND | 404 | No videos in specified area | Show "No restaurants nearby" message (FR-012) |
| VIDEO_NOT_FOUND | 404 | Specific video not found | Handle gracefully, load next video |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests | Implement exponential backoff |
| INTERNAL_ERROR | 500 | Server error | Show error message, retry with backoff |
| SERVICE_UNAVAILABLE | 503 | Service temporarily down | Show offline message, retry |

---

## Mock Data (For Development)

**Purpose**: Frontend can use mock data during development if backend not ready

**Mock Endpoint Implementation**:

```typescript
// mockApi.ts - Development mock

export const mockVideos: VideoResponse[] = [
  {
    id: 'mock_001',
    restaurantId: 'rest_mock_001',
    restaurant: {
      id: 'rest_mock_001',
      name: 'Seoul BBQ House',
      cuisineType: 'Korean BBQ',
      location: {
        latitude: 37.5665,
        longitude: 126.9780
      },
      address: '123 Gangnam-daero, Gangnam-gu, Seoul',
      distance: 0.3
    },
    videoUrl: 'https://sample-videos.com/video123/mp4/720/big_buck_bunny_720p_1mb.mp4',
    thumbnailUrl: 'https://via.placeholder.com/720x1280',
    duration: 30,
    fileSize: 1048576,
    createdAt: '2025-10-16T10:00:00Z'
  },
  {
    id: 'mock_002',
    restaurantId: 'rest_mock_002',
    restaurant: {
      id: 'rest_mock_002',
      name: 'Tokyo Ramen Bar',
      cuisineType: 'Japanese Ramen',
      location: {
        latitude: 37.5670,
        longitude: 126.9785
      },
      address: '456 Teheran-ro, Gangnam-gu, Seoul',
      distance: 0.5
    },
    videoUrl: 'https://sample-videos.com/video456/mp4/720/big_buck_bunny_720p_1mb.mp4',
    thumbnailUrl: 'https://via.placeholder.com/720x1280',
    duration: 45,
    fileSize: 1572864,
    createdAt: '2025-10-16T09:30:00Z'
  },
  // Add 18 more for 20 total
];

export async function fetchNearbyVideos(
  latitude: number,
  longitude: number,
  radius: number = 2000,
  limit: number = 20
): Promise<ApiResponse<GetVideosResponse>> {
  // Simulate network delay
  await new Promise(resolve => setTimeout(resolve, 500));

  // Filter mock data by distance
  const filtered = mockVideos.filter(v =>
    v.restaurant.distance && v.restaurant.distance * 1000 <= radius
  );

  return {
    success: true,
    data: {
      videos: filtered.slice(0, limit),
      pagination: {
        limit,
        offset: 0,
        total: filtered.length,
        hasMore: filtered.length > limit
      }
    }
  };
}
```

---

## Performance Requirements

**From Success Criteria**:
- SC-001: First video load < 3 seconds after location grant
- SC-002: Video transition < 1 second

**API Requirements to Meet These**:
- API response time: < 500ms (p95)
- Video CDN delivery: Low latency, edge caching recommended
- Pagination: Return 20 videos initially, allow fetching more

**Frontend Optimizations**:
- Parallel requests: Fetch metadata + start video download simultaneously
- Timeout: 10 seconds for API calls, show error after
- Retry logic: 3 attempts with exponential backoff (1s, 2s, 4s)
- Cache: Use ETags/Last-Modified for conditional requests (future)

---

## Security Considerations

**No Authentication Required**: Anonymous users per FR-009

**Recommendations for Backend** (FYI):
- Rate limiting: Prevent abuse (e.g., 100 requests/minute per IP)
- Input validation: Sanitize all parameters
- CORS: Configure allowed origins
- HTTPS only: Encrypt data in transit
- Video URL signing: Consider signed URLs with expiration for videos

---

## Future Enhancements (Out of Scope for MVP)

- User preferences endpoint (cuisine filters, radius adjustment)
- Video analytics endpoint (view tracking, completion rate)
- Restaurant detail endpoint (full info, hours, menu)
- Search endpoint (text search for restaurants)
- User-generated content endpoints (if adding reviews)

---

## Summary

**Total Endpoints**: 2 primary + 1 optional health check
- GET /api/videos/nearby (main endpoint)
- GET /api/videos/:videoId (single video)
- GET /api/health (health check)

**Integration Points**:
- Location services → API request with coordinates
- API response → Video cache + playback
- Error handling → User-friendly messages per FR-010

**Next Steps**: Create quickstart guide for setting up the React Native application
