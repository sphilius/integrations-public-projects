# CLAUDE.md - AI Assistant Guide for Mappedin Integrations Repository

**Last Updated:** November 16, 2025
**Repository:** integrations-public-projects
**Purpose:** Guide for AI assistants working on this codebase

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [Common Tasks](#common-tasks)
7. [Known Issues](#known-issues)
8. [Testing Guidelines](#testing-guidelines)
9. [Deployment](#deployment)
10. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Purpose
This repository contains demonstration projects for Mappedin SDK integrations with third-party positioning and mapping services. It serves as a reference implementation library for developers.

### Target Audience
- Integration partners exploring Mappedin SDKs
- Developers building indoor positioning applications
- NASA Space Apps Challenge participants (ISS map)

### Project Status
- **Status:** Functional but requires modernization
- **Active Development:** Low (reference/demo repository)
- **Maintenance Mode:** Yes
- **Critical Issues:** Deprecated dependencies (JCenter, Bintray)

---

## Codebase Structure

```
integrations-public-projects/
├── Bluedot Demo/              # Web-based bluedot positioning demo
│   ├── index.html             # Application shell
│   ├── index.js               # Core logic (bluedot + pathfinding)
│   ├── styles.css             # Styling
│   └── readme.md              # Demo instructions
│
├── ISSApp/                    # ISS map visualization (NASA Space Apps)
│   ├── index.html             # App structure with sidebar
│   ├── index.js               # Map init and location selection
│   ├── styles.css             # Layout styling
│   ├── README.md              # Project overview
│   └── ISSDemo.gif            # Demo visualization
│
├── Indoor Atlas Integration/   # Android app with IndoorAtlas
│   ├── app/
│   │   ├── build.gradle       # App-level build config
│   │   └── src/
│   │       └── main/
│   │           ├── AndroidManifest.xml  # Permissions & API keys
│   │           ├── java/com/example/indooratlasdemo/
│   │           │   └── MainActivity.kt   # Core integration logic
│   │           └── res/       # Android resources
│   ├── build.gradle           # Project-level build config
│   ├── settings.gradle        # Project settings
│   ├── gradle.properties      # Gradle properties
│   └── gradlew               # Gradle wrapper
│
├── UPDATES.md                 # Repository status report (this session)
├── CLAUDE.md                  # This file - AI assistant guide
└── .git/                      # Git repository
```

### Project Organization

**Web Demos** (Bluedot, ISSApp)
- Simple single-page applications
- Vanilla JavaScript (no build system)
- Direct SDK inclusion via CDN

**Android Demo** (Indoor Atlas Integration)
- Standard Android project structure
- Gradle build system
- Kotlin language

---

## Technology Stack

### Bluedot Demo
| Technology | Version | Purpose |
|------------|---------|---------|
| Mappedin Web SDK | v1.65.4 | Map rendering and bluedot positioning |
| JavaScript | ES6 | Core logic |
| HTML5 | - | Structure |
| CSS3 | - | Styling |

**Key Dependencies:**
- Mappedin SDK loaded from CDN: `https://d1p5cqqchvbqmy.cloudfront.net/websdk/v1.65.4/mappedin.js`

### ISSApp
| Technology | Version | Purpose |
|------------|---------|---------|
| Mappedin Web SDK | v1.63.16 | ISS map rendering |
| JavaScript | ES6 | Location selection and navigation |
| HTML5 | - | Structure with sidebar |
| CSS3 | - | Layout styling |

**Key Dependencies:**
- Mappedin SDK loaded from CDN: `https://d1p5cqqchvbqmy.cloudfront.net/websdk/v1.63.16/mappedin.js`

### Indoor Atlas Integration
| Technology | Version | Purpose |
|------------|---------|---------|
| Kotlin | 1.3.72 | Primary language |
| Android SDK | 29 (target) | Android platform |
| Mappedin Android SDK | 2.0.0 | Map rendering |
| IndoorAtlas SDK | 3.1.0 | Indoor positioning |
| AndroidX | Various | Android support libraries |
| Gradle | 4.0.1 | Build system |

**Key Dependencies:**
- `com.mappedin.sdk:mappedin:2.0.0`
- `com.indooratlas.android:indooratlas-android-sdk:3.1.0@aar`

---

## Development Workflows

### Working with Web Demos

#### Local Development
```bash
# Navigate to demo directory
cd "Bluedot Demo"  # or "ISSApp"

# Serve with any HTTP server
python3 -m http.server 8000
# OR
npx http-server -p 8000

# Open in browser
open http://localhost:8000
```

#### Making Changes
1. Edit HTML, JS, or CSS files directly
2. Refresh browser to see changes
3. No build step required

#### Testing
- Test in multiple browsers (Chrome, Firefox, Safari)
- Use browser DevTools console for debugging
- Check for SDK initialization errors

### Working with Android Demo

#### Prerequisites
- Android Studio (Arctic Fox or later recommended)
- JDK 11 or later
- Android SDK with API 29+

#### Setup
```bash
cd "Indoor Atlas Integration"

# On macOS/Linux
./gradlew build

# On Windows
gradlew.bat build
```

#### Making Changes
1. Open project in Android Studio
2. Let Gradle sync complete
3. Make code changes
4. Build and run on emulator or device

#### Common Build Commands
```bash
./gradlew clean          # Clean build artifacts
./gradlew assembleDebug  # Build debug APK
./gradlew test          # Run unit tests
./gradlew lint          # Run code analysis
```

### Git Workflow

#### Branch Strategy
- Main branch: Default branch (currently unnamed)
- Feature branches: Use descriptive names (e.g., `claude/document-repo-status-*`)

#### Commit Conventions
```bash
# Good commit messages
git commit -m "Update Mappedin SDK version to v1.66.0 in Bluedot demo"
git commit -m "Replace JCenter with Maven Central in Android build"
git commit -m "Add error handling for SDK initialization"

# Less helpful
git commit -m "Update files"
git commit -m "Fix bug"
```

#### Before Committing
1. Check for hardcoded credentials
2. Remove debug console.log statements
3. Test changes in target environment
4. Update documentation if needed

---

## Key Conventions

### Code Style

#### JavaScript (Web Demos)
```javascript
// Variable naming: camelCase
let mapview, venue;
const options = { ... };

// Function naming: camelCase with descriptive names
function initializeMapOptions() { ... }
function listAllLocations() { ... }

// Event handlers: descriptive names
function selectLocation(event) { ... }

// Comments: Explain why, not what
// Enable blue dot (allowImplicitFloorLevel as true shows bluedot on all floor levels)
mapview.blueDotCore.enableBlueDot({allowImplicitFloorLevel: true})
```

#### Kotlin (Android)
```kotlin
// Class naming: PascalCase
class MainActivity : AppCompatActivity(), IALocationListener

// Variable naming: camelCase
lateinit var mIALocationManager: IALocationManager
var fakeUserPositionWithTap = true

// Member variables: prefix with 'm' for manager-type objects
lateinit var mIALocationManager: IALocationManager

// Function naming: camelCase
override fun onCreate(savedInstanceState: Bundle?) { ... }
```

### Mappedin SDK Patterns

#### Web SDK Initialization
```javascript
const options = {
  mapview: {
    antialias: true,  // or "AUTO"
    mode: Mappedin.modes.TEST,  // or PRODUCTION
  },
  venue: {
    clientId: "YOUR_CLIENT_ID",
    clientSecret: "YOUR_CLIENT_SECRET",
    perspective: "Website",
    venue: "venue-slug",
  },
};

Mappedin.initialize(options, divElement).then((data) => {
  mapview = data.mapview;
  venue = data.venue;
  // Initialize map features
});
```

#### Android SDK Initialization
```kotlin
// Initialize singleton
Mappedin.init(application)
Mappedin.setCredentials(clientId, clientSecret)

// Load venue
Mappedin.getVenue("venue-slug", VenueCallback { miVenue ->
    mapView.loadMap(miVenue, MiMapViewCallback { miMapStatus ->
        if (miMapStatus == MiMapStatus.LOADED) {
            // Map ready
        }
    }, null, "")
})
```

### Configuration Management

#### Current State (Needs Improvement)
- Credentials hardcoded in source files
- API keys in manifest as placeholders

#### Recommended Pattern
```javascript
// config.js (gitignored)
export const MAPPEDIN_CONFIG = {
  clientId: process.env.MAPPEDIN_CLIENT_ID,
  clientSecret: process.env.MAPPEDIN_CLIENT_SECRET,
};

// config.example.js (committed)
export const MAPPEDIN_CONFIG = {
  clientId: "YOUR_CLIENT_ID_HERE",
  clientSecret: "YOUR_CLIENT_SECRET_HERE",
};
```

### File Naming
- Web demos: lowercase with hyphens (e.g., `index.js`, `styles.css`)
- Android: PascalCase for classes (e.g., `MainActivity.kt`)
- Documentation: UPPERCASE for root docs (e.g., `README.md`, `CLAUDE.md`)

---

## Common Tasks

### Task 1: Update Mappedin SDK Version

#### Web Demos
1. Locate SDK script tag in `index.html`:
   ```html
   <script src="https://d1p5cqqchvbqmy.cloudfront.net/websdk/v1.65.4/mappedin.js"></script>
   ```
2. Change version number in URL
3. Test thoroughly - check console for errors
4. Update documentation with version number

#### Android
1. Update in `app/build.gradle`:
   ```gradle
   implementation 'com.mappedin.sdk:mappedin:2.0.0'
   ```
2. Sync Gradle
3. Check for breaking changes in SDK changelog
4. Update code if needed
5. Test thoroughly

### Task 2: Fix Deprecated Dependencies (Android)

**Problem:** JCenter and Bintray are deprecated

**Solution:**
```gradle
// In build.gradle (project level)
allprojects {
    repositories {
        google()
        mavenCentral()  // Replace jcenter()
    }
}

// In app/build.gradle
repositories {
    maven {
        url "https://indooratlas.jfrog.io/artifactory/mvn-public"  // Update if needed
    }
}
```

**Steps:**
1. Replace all instances of `jcenter()` with `mavenCentral()`
2. Update IndoorAtlas repository URL
3. Run `./gradlew clean build`
4. Fix any dependency resolution issues
5. Test app thoroughly

### Task 3: Add New Demo Project

**Structure to Follow:**
```
New Demo/
├── index.html          # If web demo
├── index.js
├── styles.css
├── README.md           # Required - explain demo purpose
└── assets/             # Optional - images, etc.
```

**Required Documentation:**
- Purpose and use case
- Setup instructions
- Test data or coordinates
- SDK version used
- Any special requirements

**Checklist:**
- [ ] Create project directory
- [ ] Implement core functionality
- [ ] Add README with clear instructions
- [ ] Test demo thoroughly
- [ ] Update root repository documentation
- [ ] Ensure no hardcoded credentials
- [ ] Add demo to git history with clear commits

### Task 4: Update Android Permissions

**For Android 12+ Bluetooth:**
```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

**Runtime Permission Handling:**
```kotlin
// In MainActivity.kt
private fun checkPermissions() {
    if (ContextCompat.checkSelfPermission(this,
        Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
        ActivityCompat.requestPermissions(this,
            arrayOf(Manifest.permission.ACCESS_FINE_LOCATION),
            REQUEST_CODE_LOCATION)
    }
}
```

### Task 5: Add Error Handling

#### Web Demos
```javascript
Mappedin.initialize(options, div)
  .then((data) => {
    mapview = data.mapview;
    venue = data.venue;
    initializeMapOptions();
  })
  .catch((error) => {
    console.error("Failed to initialize map:", error);
    displayErrorMessage("Unable to load map. Please try again later.");
  });
```

#### Android
```kotlin
Mappedin.getVenue("venue-slug", VenueCallback { miVenue ->
    if (miVenue != null) {
        mapView.loadMap(miVenue, MiMapViewCallback { miMapStatus ->
            when (miMapStatus) {
                MiMapStatus.LOADED -> Log.i("Map", "Loaded successfully")
                else -> {
                    Log.e("Map", "Failed to load")
                    showErrorDialog("Map failed to load")
                }
            }
        }, null, "")
    } else {
        Log.e("Venue", "Failed to fetch venue")
        showErrorDialog("Unable to fetch venue data")
    }
})
```

---

## Known Issues

### Critical Issues

#### 1. JCenter Deprecated (Android)
**Location:** `Indoor Atlas Integration/build.gradle`
**Impact:** Build failures on fresh installations
**Status:** Unresolved
**Workaround:** Replace with `mavenCentral()`
**Files:** `build.gradle` (lines 6, 20), `app/build.gradle`

#### 2. Bintray Repository Deprecated (Android)
**Location:** `Indoor Atlas Integration/app/build.gradle:41-43`
**Impact:** IndoorAtlas SDK may fail to download
**Status:** Needs investigation
**Workaround:** Check IndoorAtlas docs for new repository URL

#### 3. Hardcoded Credentials (All Web Demos)
**Location:**
- `Bluedot Demo/index.js:11-12`
- `ISSApp/index.js:12-13`
**Impact:** Security risk if repo becomes public with production keys
**Status:** Acceptable for demo keys, needs documentation
**Workaround:** Move to environment variables

### Non-Critical Issues

#### 4. SDK Version Inconsistency (Web)
**Issue:** Bluedot uses v1.65.4, ISS uses v1.63.16
**Impact:** Feature inconsistency
**Recommendation:** Standardize on latest version

#### 5. Missing Error Handling
**Issue:** No error callbacks in web demos
**Impact:** Poor user experience on failures
**Status:** Enhancement needed

#### 6. No Testing Infrastructure
**Issue:** No unit or integration tests
**Impact:** Regression risk
**Status:** Would be nice to have

---

## Testing Guidelines

### Manual Testing Checklist

#### Web Demos
- [ ] Open in Chrome, Firefox, Safari
- [ ] Check browser console for errors
- [ ] Verify map loads correctly
- [ ] Test all interactive features
- [ ] Check responsive behavior (mobile)
- [ ] Verify SDK version in console

#### Android Demo
- [ ] Build succeeds without errors
- [ ] App installs on device/emulator
- [ ] No runtime crashes
- [ ] Permissions requested correctly
- [ ] Map renders properly
- [ ] Tap-to-simulate works (testing mode)
- [ ] IndoorAtlas integration works (if keys provided)

### Testing Bluedot Demo
1. Open in browser
2. Open browser DevTools console
3. Simulate location: `{"latitude": 43.52023014, "longitude": -80.5352595}`
4. Verify blue dot appears on map
5. Verify path is drawn to destination
6. Check console for errors

### Testing ISS App
1. Open in browser
2. Verify location list populates in sidebar
3. Click various locations
4. Verify map focuses on selected location
5. Check for smooth animations
6. Verify all ISS modules are labeled

### Testing Android App
1. Install app on device or emulator
2. Grant location permissions
3. Tap on map to simulate position
4. Verify blue dot moves to tapped location
5. Verify camera follows position
6. Check logcat for errors

---

## Deployment

### Web Demos

#### Static Hosting
Can be deployed to any static hosting service:
- GitHub Pages
- Netlify
- Vercel
- AWS S3
- Azure Static Web Apps

#### Deployment Steps
1. Copy demo folder to hosting service
2. Configure environment variables (if implemented)
3. Ensure HTTPS (required by browsers for location services)
4. Test in production environment

#### Example: GitHub Pages
```bash
# If deploying individual demo
git subtree push --prefix "Bluedot Demo" origin gh-pages
```

### Android App

#### Build Release APK
```bash
cd "Indoor Atlas Integration"
./gradlew assembleRelease
```

#### Signing (Required for Production)
1. Create keystore:
   ```bash
   keytool -genkey -v -keystore my-release-key.keystore \
     -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
   ```

2. Add to `app/build.gradle`:
   ```gradle
   android {
       signingConfigs {
           release {
               storeFile file("my-release-key.keystore")
               storePassword "..."
               keyAlias "my-key-alias"
               keyPassword "..."
           }
       }
       buildTypes {
           release {
               signingConfig signingConfigs.release
           }
       }
   }
   ```

#### Distribution
- Google Play Store
- Firebase App Distribution
- Direct APK distribution

---

## Troubleshooting

### Web Demos

#### Issue: Map Doesn't Load
**Symptoms:** Blank screen, no errors
**Causes:**
1. SDK failed to load from CDN
2. Invalid credentials
3. Network connectivity issues

**Solutions:**
1. Check browser console for errors
2. Verify SDK URL is accessible
3. Confirm credentials are valid
4. Check CORS settings if self-hosting

**Debug Commands:**
```javascript
// In browser console
console.log(Mappedin);  // Should show SDK object
console.log(mapview);   // Should show mapview instance after init
console.log(venue);     // Should show venue data
```

#### Issue: Blue Dot Not Appearing
**Symptoms:** Map loads but no position indicator
**Causes:**
1. BlueDot not enabled
2. Position not updated
3. Floor level mismatch

**Solutions:**
1. Verify `enableBlueDot()` is called
2. Check browser location permissions
3. Verify simulated coordinates are correct
4. Check `allowImplicitFloorLevel` setting

#### Issue: Path Not Drawing
**Symptoms:** Blue dot appears but no path shown
**Causes:**
1. Directions calculation failed
2. Invalid destination
3. Offline routing not available

**Solutions:**
1. Check `directionsTo` callback for errors
2. Verify destination location exists
3. Check SDK version supports offline routing

### Android Demo

#### Issue: Build Fails
**Symptoms:** Gradle sync errors
**Common Causes:**
1. JCenter repository deprecated
2. Dependency version conflicts
3. Gradle version incompatibility

**Solutions:**
```bash
# Clean and rebuild
./gradlew clean
./gradlew build --stacktrace

# Update Gradle wrapper
./gradlew wrapper --gradle-version 7.5

# Check dependency tree
./gradlew app:dependencies
```

#### Issue: App Crashes on Launch
**Symptoms:** Immediate crash after opening
**Common Causes:**
1. Missing API keys
2. Permission not granted
3. SDK initialization failure

**Solutions:**
1. Check logcat for stack trace:
   ```bash
   adb logcat | grep -i exception
   ```
2. Verify API keys in manifest
3. Check permissions in Settings
4. Enable USB debugging

#### Issue: Blue Dot Not Moving
**Symptoms:** Map loads, blue dot appears but doesn't move
**Causes:**
1. IndoorAtlas not receiving location updates
2. API keys invalid
3. Not at configured venue

**Solutions:**
1. Enable tap-to-simulate: `fakeUserPositionWithTap = true`
2. Check IndoorAtlas API key validity
3. Verify venue is configured in IndoorAtlas portal
4. Check logcat for IndoorAtlas errors

---

## Additional Resources

### Mappedin Documentation
- Developer Portal: https://developer.mappedin.com
- Web SDK Docs: https://developer.mappedin.com/web-sdk/
- Android SDK Docs: https://developer.mappedin.com/android-sdk/

### IndoorAtlas Documentation
- Website: https://www.indooratlas.com/
- SDK Documentation: https://docs.indooratlas.com/

### Related Projects
- Mappedin GitHub: https://github.com/MappedIn
- IndoorAtlas GitHub: https://github.com/IndoorAtlas

---

## AI Assistant Specific Guidance

### When Analyzing This Codebase

1. **Check for Credentials:** Always review code for hardcoded API keys before suggesting sharing or deployment

2. **Version Awareness:** Note that SDK versions vary between demos - always specify which demo when discussing features

3. **Platform Differences:** Web SDK and Android SDK have different APIs - don't assume features work the same

4. **Testing Limitations:** This is a demo repository - don't expect production-grade error handling or testing

### When Making Changes

1. **Preserve Demo Nature:** These are reference implementations - keep them simple and focused

2. **Document Changes:** Update relevant README files and this CLAUDE.md

3. **Test Thoroughly:** Manual testing is primary method - ensure changes work in target environment

4. **Maintain Compatibility:** Avoid breaking changes that would confuse developers following these examples

### When Suggesting Improvements

1. **Prioritize High-Impact Items:**
   - Fix deprecated dependencies first
   - Security issues second
   - Enhancements third

2. **Consider Maintenance Burden:**
   - Prefer simple solutions
   - Avoid complex build systems for web demos
   - Don't over-engineer

3. **Respect Repository Purpose:**
   - This is for education/reference
   - Production features may be overkill
   - Clarity > Sophistication

### Common Pitfalls to Avoid

1. **Don't assume build tools exist** for web demos (they're vanilla JS)
2. **Don't suggest removing credentials** without providing configuration alternative
3. **Don't recommend latest SDK** without checking compatibility
4. **Don't add dependencies** without strong justification
5. **Don't complexify** - these are meant to be easy to understand

---

## File-Specific Notes

### Bluedot Demo/index.js
- Line 6 of index.html has commented local SDK path - leave it for developer reference
- hardcoded location index in `venue.locations[5]` - could be made configurable
- Event listener setup is a good pattern to follow for other demos

### ISSApp/index.js
- No error handling in `selectLocation` - but acceptable for demo
- Location list generation is synchronous - fine for small venue like ISS
- Could benefit from search/filter functionality

### Indoor Atlas Integration/MainActivity.kt
- `fakeUserPositionWithTap` flag is useful pattern - keep for testing
- Location listener properly implements interface - good example
- Status change handler logs are helpful for debugging

### Android Build Files
- JCenter deprecation is critical issue - prioritize fixing
- Gradle versions are outdated but working - upgrade carefully
- IndoorAtlas repository may need updating

---

## Changelog

### November 16, 2025
- Initial CLAUDE.md creation
- Documented current state of repository
- Added comprehensive troubleshooting guide
- Noted critical issues with deprecated dependencies

---

## Questions & Support

For questions about this repository:
1. Check existing documentation in individual demo README files
2. Review Mappedin developer documentation
3. Check git history for context on changes
4. Consult UPDATES.md for current status

For Mappedin SDK support:
- Developer Portal: https://developer.mappedin.com
- Contact: support@mappedin.com (check current contact info)

---

*This document is maintained as a living guide for AI assistants working on this codebase. Update it whenever significant changes are made to repository structure, conventions, or workflows.*
