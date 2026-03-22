# Garmin Forerunner 965 App

A type-safe, stable application for the Garmin Forerunner 965 smartwatch.

## Tech Stack

- **Language**: TypeScript
- **Runtime**: Garmin ConnectIQ SDK (MonkeyC compiled to bytecode)
- **Build Tool**: Garmin ConnectIQ CLI
- **Package Manager**: npm
- **Testing**: Jest (unit tests), Garmin simulator (integration tests)
- **Code Quality**: ESLint, Prettier

## Project Structure

```
├── src/
│   ├── app.ts           # Main app entry point
│   ├── views/           # UI views and layouts
│   ├── models/          # Data models and types
│   ├── services/        # Business logic (sensors, data processing)
│   └── utils/           # Helper functions
├── resources/           # Images, strings, layouts
├── test/                # Test files
├── package.json
├── tsconfig.json
├── .eslintrc.json
└── README.md
```

## Plan

1. **Setup** (current)
   - Initialize git repo
   - Create project structure
   - Configure TypeScript, ESLint, Prettier

2. **Core Architecture**
   - Define data models (activity types, metrics)
   - Set up sensor integration (HR, GPS, accelerometer)
   - Implement state management

3. **UI Layer**
   - Design watch face layouts
   - Build navigation system
   - Create metric display views

4. **Features**
   - Activity tracking (running, cycling, etc.)
   - Real-time metrics display
   - Data persistence (local storage)
   - Sync with Garmin Connect

5. **Testing & Polish**
   - Unit tests for business logic
   - Integration tests with simulator
   - Performance optimization

## Key Complexities

- **MonkeyC Limitations**: ConnectIQ SDK uses MonkeyC (proprietary language). TypeScript requires transpilation. Limited standard library support.
- **Memory Constraints**: Watch devices have limited RAM. Careful data structure design needed.
- **Sensor Access**: GPS and HR sensor APIs have specific permission and lifecycle requirements.
- **UI Framework**: ConnectIQ's declarative UI system differs from web frameworks; custom abstraction layer may be needed.
- **Testing**: Limited ability to test on actual device; heavy reliance on simulator.
- **Build Process**: Compilation to bytecode adds build step complexity.

## Getting Started

```bash
# Install dependencies (when ready)
npm install

# Build
npm run build

# Run simulator
npm run dev

# Test
npm run test
```
