# Quickstart Guide: WhatEats Location-Based Video Feed

**Feature**: 001-location-video-feed
**Date**: 2025-10-16
**Purpose**: Quick setup guide for React Native development environment and project structure

---

## Prerequisites

### Required Software

- **Node.js**: v18+ (LTS recommended)
- **npm** or **yarn**: Package manager
- **React Native CLI**: `npm install -g react-native-cli`
- **Watchman**: (macOS only) `brew install watchman`

### Platform-Specific

**iOS Development** (macOS only):
- Xcode 14+ with Command Line Tools
- CocoaPods: `sudo gem install cocoapods`
- iOS Simulator or physical device

**Android Development**:
- Android Studio with SDK 23+
- Java Development Kit (JDK) 11+
- Android Emulator or physical device with USB debugging

---

## Project Initialization

### 1. Create React Native Project

```bash
# Create new React Native project with TypeScript
npx react-native init WhatEats --template react-native-template-typescript

cd WhatEats
```

### 2. Install Dependencies

```bash
# Core dependencies
npm install react-native-video
npm install @react-native-community/geolocation
npm install react-native-fs
npm install axios

# iOS only: Install pods
cd ios && pod install && cd ..
```

### 3. Configure Permissions

**iOS** (`ios/WhatEats/Info.plist`):
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>WhatEats needs your location to show nearby restaurant videos</string>
<key>NSLocationAlwaysUsageDescription</key>
<string>WhatEats needs your location to show nearby restaurant videos</string>
```

**Android** (`android/app/src/main/AndroidManifest.xml`):
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

---

## Project Structure Setup

### Create Directory Structure

```bash
# From project root
mkdir -p src/{components,hooks,services,types,constants,utils}
mkdir -p src/components/{VideoFeed,VideoPlayer,RestaurantOverlay,LocationPermission}
mkdir -p src/services/{api,location,video}
mkdir -p src/hooks
mkdir -p __tests__/{integration,e2e}
```

---

## Configuration Files

### 1. TypeScript Configuration (`tsconfig.json`)

```json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "commonjs",
    "lib": ["es2017"],
    "allowJs": true,
    "jsx": "react-native",
    "noEmit": true,
    "isolatedModules": true,
    "strict": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "baseUrl": "./src",
    "paths": {
      "@components/*": ["components/*"],
      "@hooks/*": ["hooks/*"],
      "@services/*": ["services/*"],
      "@types/*": ["types/*"],
      "@constants/*": ["constants/*"],
      "@utils/*": ["utils/*"]
    }
  },
  "exclude": [
    "node_modules",
    "babel.config.js",
    "metro.config.js",
    "jest.config.js"
  ]
}
```

### 2. Environment Configuration (`.env`)

```bash
# Create .env file
touch .env

# Add configuration
echo "API_BASE_URL=https://api.whateats.com" >> .env
echo "API_TIMEOUT=10000" >> .env
echo "MAX_CACHE_SIZE=20" >> .env
echo "VIDEO_PRELOAD_COUNT=2" >> .env
echo "DEFAULT_LATITUDE=37.5665" >> .env
echo "DEFAULT_LONGITUDE=126.9780" >> .env
echo "SEARCH_RADIUS=2000" >> .env
```

Install env support:
```bash
npm install react-native-config
```

### 3. Jest Configuration (`jest.config.js`)

```javascript
module.exports = {
  preset: 'react-native',
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json'],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  transformIgnorePatterns: [
    'node_modules/(?!(react-native|@react-native|react-native-video|react-native-fs)/)',
  ],
  moduleNameMapper: {
    '^@components/(.*)$': '<rootDir>/src/components/$1',
    '^@hooks/(.*)$': '<rootDir>/src/hooks/$1',
    '^@services/(.*)$': '<rootDir>/src/services/$1',
    '^@types/(.*)$': '<rootDir>/src/types/$1',
    '^@constants/(.*)$': '<rootDir>/src/constants/$1',
    '^@utils/(.*)$': '<rootDir>/src/utils/$1',
  },
  testMatch: [
    '**/__tests__/**/*.test.ts?(x)',
    '**/?(*.)+(spec|test).ts?(x)',
  ],
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/*.test.{ts,tsx}',
  ],
};
```

---

## Initial Implementation Files

### 1. Constants (`src/constants/config.ts`)

```typescript
import Config from 'react-native-config';

export const API_CONFIG = {
  BASE_URL: Config.API_BASE_URL || 'https://api.whateats.com',
  TIMEOUT: parseInt(Config.API_TIMEOUT || '10000', 10),
};

export const CACHE_CONFIG = {
  MAX_VIDEOS: parseInt(Config.MAX_CACHE_SIZE || '20', 10),
  MAX_SIZE_BYTES: 1024 * 1024 * 1024, // 1GB
  PRELOAD_COUNT: parseInt(Config.VIDEO_PRELOAD_COUNT || '2', 10),
};

export const LOCATION_CONFIG = {
  DEFAULT_LOCATION: {
    latitude: parseFloat(Config.DEFAULT_LATITUDE || '37.5665'),
    longitude: parseFloat(Config.DEFAULT_LONGITUDE || '126.9780'),
  },
  SEARCH_RADIUS: parseInt(Config.SEARCH_RADIUS || '2000', 10), // meters
  TIMEOUT: 15000,
  ENABLE_HIGH_ACCURACY: false,
};

export const VIDEO_CONFIG = {
  DEFAULT_MUTED: true,
  AUTOPLAY: true,
  CONTROLS: false,
  REPEAT: false,
};
```

### 2. Types (`src/types/index.ts`)

```typescript
// Re-export all types from data-model.md
export interface Restaurant {
  id: string;
  name: string;
  cuisineType: string;
  location: GeoLocation;
  address?: string;
  distance?: number;
}

export interface VideoReview {
  id: string;
  restaurantId: string;
  restaurant: Restaurant;
  videoUrl: string;
  thumbnailUrl?: string;
  duration: number;
  fileSize?: number;
  createdAt?: string;
}

export interface UserLocation {
  latitude: number;
  longitude: number;
  accuracy?: number;
  timestamp: number;
  isDefaultLocation: boolean;
}

export interface GeoLocation {
  latitude: number;
  longitude: number;
}

export interface VideoFeedState {
  videos: VideoReview[];
  currentIndex: number;
  viewHistory: string[];
  preloadQueue: string[];
  hasMore: boolean;
  isLoading: boolean;
  error: Error | null;
}

export enum LocationPermissionStatus {
  NOT_REQUESTED = 'not_requested',
  REQUESTING = 'requesting',
  GRANTED = 'granted',
  DENIED = 'denied',
  BLOCKED = 'blocked',
}
```

### 3. API Client (`src/services/api/apiClient.ts`)

```typescript
import axios, { AxiosInstance } from 'axios';
import { API_CONFIG } from '@constants/config';

class ApiClient {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      baseURL: API_CONFIG.BASE_URL,
      timeout: API_CONFIG.TIMEOUT,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    // Request interceptor
    this.client.interceptors.request.use(
      (config) => {
        console.log(`API Request: ${config.method?.toUpperCase()} ${config.url}`);
        return config;
      },
      (error) => Promise.reject(error)
    );

    // Response interceptor
    this.client.interceptors.response.use(
      (response) => response.data,
      (error) => {
        console.error('API Error:', error.message);
        return Promise.reject(error);
      }
    );
  }

  public get<T>(url: string, params?: any): Promise<T> {
    return this.client.get(url, { params });
  }

  public post<T>(url: string, data?: any): Promise<T> {
    return this.client.post(url, data);
  }
}

export default new ApiClient();
```

---

## Running the Application

### Development Mode

**iOS**:
```bash
# Start Metro bundler
npm start

# In another terminal
npm run ios
# or
npx react-native run-ios
```

**Android**:
```bash
# Start Metro bundler
npm start

# In another terminal
npm run android
# or
npx react-native run-android
```

### Testing

```bash
# Run unit tests
npm test

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

---

## Development Workflow

### 1. Start with Types

Create TypeScript interfaces in `src/types/` matching data-model.md

### 2. Build Services Layer

Implement API, location, and video services in `src/services/`

### 3. Create Custom Hooks

Implement hooks for location, video feed, caching in `src/hooks/`

### 4. Build Components

Create UI components in `src/components/`:
1. LocationPermissionPrompt
2. VideoPlayer
3. RestaurantOverlay
4. VideoFeed (main container)

### 5. Wire Up App

Connect components in `src/App.tsx`

### 6. Test

Write tests alongside implementation

---

## Debugging

### React Native Debugger

```bash
# Install
brew install --cask react-native-debugger

# Run
open "rndebugger://set-debugger-loc?host=localhost&port=8081"
```

### Logging

```typescript
// Use console methods
console.log('Info message');
console.warn('Warning message');
console.error('Error message');

// Remote debugging
// Shake device/emulator → Debug → Enable Remote Debugging
```

### Performance Monitoring

```typescript
import { InteractionManager } from 'react-native';

InteractionManager.runAfterInteractions(() => {
  console.log('Animation complete, measure performance here');
});
```

---

## Troubleshooting

### Common Issues

**Metro bundler cache issues**:
```bash
npm start -- --reset-cache
```

**iOS build fails**:
```bash
cd ios
pod deintegrate
pod install
cd ..
npm run ios
```

**Android build fails**:
```bash
cd android
./gradlew clean
cd ..
npm run android
```

**Geolocation not working**:
- iOS: Check Info.plist permissions
- Android: Check AndroidManifest.xml permissions and request runtime permissions

---

## Next Steps

1. Implement services layer (API, location, video)
2. Create custom hooks
3. Build UI components
4. Wire up main App component
5. Add tests
6. Run on physical devices for location testing
7. Optimize performance (see research.md for strategies)

**Ready to implement**: All planning artifacts complete. Proceed to `/speckit.tasks` to generate implementation task list.

---

## Resources

- [React Native Docs](https://reactnative.dev/docs/getting-started)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [react-native-video](https://github.com/react-native-video/react-native-video)
- [@react-native-community/geolocation](https://github.com/react-native-geolocation/react-native-geolocation)
- [react-native-fs](https://github.com/itinance/react-native-fs)

**Project Documentation**:
- [Feature Specification](./spec.md)
- [Implementation Plan](./plan.md)
- [Research Decisions](./research.md)
- [Data Model](./data-model.md)
- [API Contracts](./contracts/api-contracts.md)
