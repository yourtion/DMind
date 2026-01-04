## Project Overview

This is a Kotlin Multiplatform (KMP) project called DMind, a cross-platform AI assistant with capabilities including:
- AI Chat with multiple model support (OpenAI/Anthropic/Gemini)
- Knowledge base with vector storage and semantic retrieval (using Supabase pgvector)
- Personal structured database for custom schemas
- Native platform integrations for iOS, Android, and HarmonyOS

The project uses Kuikly UI framework, Compose Multiplatform, SQLDelight, and follows a modular architecture with shared business logic.

## Kuikly UI Framework

Kuikly is a cross-platform UI framework used in this project to build consistent user interfaces across iOS, Android, and HarmonyOS. Key features of Kuikly include:

### Page Management
- **Pager**: The entry class for Kuikly pages, similar to Android's Activity or iOS's ViewController
- Pages are registered using the `@Page` annotation
- Lifecycle management for pages and views

### Cross-Platform Capabilities
- Supports iOS, Android, HarmonyOS, and WeChat Mini Program platforms
- Modular architecture for platform-specific implementations
- Shared UI logic with platform-specific rendering

### Asynchronous Programming
Multiple approaches for handling async operations:
1. **Module Mechanism**: For dynamic scenarios, delegate time-consuming tasks to platform-native implementations
2. **KMP Multi-threading**: For high-performance needs without dynamic requirements
3. **Kotlinx Coroutines with Kuiklyx**: Modern async approach with coroutine syntax for better code readability

### Native Integration
- **Module API**: Access platform-specific APIs through the Module mechanism
- **Native View Extension**: Extend and customize native views
- **Assets Management**: Organized assets in `shared/src/commonMain/assets` with separate directories for common and page-specific resources

## Key Directories

## Key Directories

- `/shared` - Core KMP logic shared across platforms
    - `/src/commonMain` - Cross-platform shared code, including Compose UI components, layouts, and event handlers
    - `/src/androidMain` - Android platform-specific implementations
    - `/src/nativeMain` - iOS and HarmonyOS platform-specific implementations
- `/androidApp` - Android-specific implementations
- `/iosApp` - iOS-specific implementations  
- `/ohosApp` - HarmonyOS-specific implementations
- `/buildSrc` - Custom Gradle plugins and build logic


## Common Development Commands

### Building the Project
```bash
./gradlew assemble                    # Build all targets
./gradlew build                       # Build and test everything
./gradlew shared:compileKotlinIosArm64 # Compile iOS ARM64 target
./gradlew shared:compileKotlinAndroid  # Compile Android target
```

### Running Tests
```bash
./gradlew allTests                    # Run tests for all targets
./gradlew test                        # Run unit tests for all variants
./gradlew iosX64Test                  # Run iOS x64 unit tests
./gradlew testDebugUnitTest           # Run Android debug unit tests
```

### Development Tasks
```bash
./gradlew tasks                       # List all available tasks
./gradlew clean                       # Clean build directory
```

## Architecture Information

The shared module contains the core business logic organized as:

- `ai/` - AI chat, RAG, prompt management
- `knowledge/` - Knowledge base management and vector retrieval
- `personaldb/` - Custom structured data modules
- `data/` - Supabase/repository layer
- `db/` - SQLDelight local caching
- `platform/` - Platform extension interfaces using expect/actual
- `utils/` - Utility functions

Each platform module (iOS/Android/HarmonyOS) implements platform-specific features while sharing the core logic from the shared module.

The project uses Kuikly UI framework for cross-platform interfaces and follows KMP best practices with expected/actual patterns for platform-specific functionality.

Use MVI architecture for the shared module. Write tests for the shared module using kotlin test and KMock.

### Kuikly Integration Details

#### Assets Management
Assets are organized in the shared module:
- `shared/src/commonMain/assets/common/` - Common assets used across multiple pages
- `shared/src/commonMain/assets/{pageName}/` - Page-specific assets

#### Asynchronous Task Handling
- For dynamic scenarios: Use Module mechanism to delegate to native implementations
- For high-performance needs: Use KMP multi-threading with Kuiklyx coroutine library
- For modern async code: Use Kotlinx coroutines with Kuiklyx dispatcher extensions

#### Native API Access
Platform-specific APIs are accessed through the Module mechanism:
1. Define module interfaces in the shared codebase
2. Implement modules on each platform (iOS/Android/HarmonyOS)
3. Register modules for use in Kuikly pages