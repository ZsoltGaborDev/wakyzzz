# WakyZzz

An educational iOS alarm app built with Swift and UIKit, featuring configurable alarms, local persistence, and native messaging integrations.

Developed as part of the OpenClassrooms iOS learning pathway, WakyZzz explores alarm management, local notification scheduling, and testing.

## Features

- Create and edit alarms with a native time picker.
- Configure repeat days and enable or disable alarms.
- Store alarm settings locally using Realm.
- Schedule local notifications and handle notification actions.
- Compose kindness messages using the native SMS and email interfaces.
- Select between SMS and email actions randomly.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Swift | Application logic |
| UIKit | Screens, navigation, and user interactions |
| UserNotifications | Local notifications and notification actions |
| MessageUI | Native SMS and email composition |
| Realm | Local alarm persistence |
| XCTest | Model, view controller, and notification-related tests |
| CocoaPods | Dependency management |

## Getting Started

### Requirements

- macOS with Xcode.
- CocoaPods, if dependencies need to be installed or restored.
- An iOS device for testing SMS composition and device-specific behaviour.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ZsoltGaborDev/wakyzzz.git
   cd wakyzzz
   ```

2. Install dependencies if needed:

   ```bash
   pod install
   ```

3. Open the workspace:

   ```bash
   open WakyZzz.xcworkspace
   ```

4. Select the app scheme and a simulator or connected device.
5. Configure signing when running on a physical device.
6. Build and run the app.

> This is a historical learning project. Compatibility with current Xcode and iOS releases has not been verified; dependency or source updates may be required.

## Project Structure

```text
WakyZzz/
├── Components/        # Reusable interface components
├── Controllers/       # Alarm list and alarm editing screens
├── Model/             # Alarm model and repeat-day logic
├── Supporting Files/  # App lifecycle, persistence, and notifications
└── Utils/             # Shared constants

WakyZzzTests/           # XCTest test suite
```

## Testing

The repository includes tests covering:

- Alarm model and repeat-day behaviour.
- Alarm view controller configuration.
- Notification-related behaviour using a mock notification centre.

To run the tests, open the workspace in Xcode and select **Product → Test** (`⌘U`).

## Platform Considerations

- Alerts use **local notifications**. Their presentation and sound depend on notification permissions and system settings.
- The app does not provide the same delivery guarantees or behaviour as Apple's built-in Clock alarms.
- SMS and email composition require a supported, configured device.
- Messages are presented for user review and are not sent automatically.
- Notification scheduling and messaging should be verified on a physical device.

## Learning Focus

This project provided practical experience with:

- UIKit view controllers and delegate-based communication.
- Persistent models and Realm write transactions.
- Local notification permissions, scheduling, and actions.
- Native email and SMS integration.
- XCTest and mocking system-facing dependencies.

## Project Background and Attribution

WakyZzz was developed as an educational project within the OpenClassrooms iOS learning pathway.

The repository includes starter material with original author attributions. Those notices are retained in the source files. Development work includes alarm behaviour, Realm persistence, notification handling, messaging features, and tests.

## Author

**Zsolt Gábor**

- [GitHub](https://github.com/ZsoltGaborDev)
- [LinkedIn](https://www.linkedin.com/in/zsolt-gabor/)
