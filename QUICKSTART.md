# Build your first React Native app with BARA

## 1. Get a project running

Install Node.js and Git. Choose Expo for a new project, especially if you do not have a Mac. Open an empty folder in your coding agent and ask it to use BARA to create an Expo TypeScript app. Use React Native Community CLI if you need direct native project control or are continuing an existing CLI app.

For Android local builds, install Android Studio and a compatible JDK. For iOS on Windows/Linux, use Expo Go for compatible prototypes or create a development build with EAS and install it on a physical iPhone. Local iOS Simulator/Xcode work requires macOS.

## 2. Describe one outcome

Replace the brackets and ask:

> Use BARA to build a React Native app called [name] for [who uses it]. I want the person to [one action], then see [result]. I use [Expo / React Native CLI] and have [Android device/emulator / iPhone / no device]. Ask about unclear requirements. Show a short plan, first screen, and verification steps before you write code.

## 3. Build and check a vertical slice

Review the first story and screen plan. Have the agent implement that story, start the app using the project’s actual scripts, and check the flow. Test loading, empty, failure, and accessibility states that apply. Use `test-app` for automated coverage and `build-and-verify` before calling the change done.

## 4. Add native capabilities

If you need camera, push notifications, biometrics, or another native package, ask BARA to check platform support and Expo Go compatibility first. Expect a new development build when native code or app configuration changes. The installed app’s native binary must include the capability.

## 5. Build and release

Ask `eas-build` to create a development, preview, or production binary. Review what will be uploaded, the target account, signing setup, audience, and current service limits. For an App Store or Google Play release, use `app-store` to prepare the listing and policy materials. Publishing remains a separate, explicit action.
