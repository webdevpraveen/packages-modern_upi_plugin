#  Modern UPI Plugin       [![Flutter CI](https://github.com/webdevpraveen/packages-modern_upi_plugin/actions/workflows/flutter_ci.yml/badge.svg?branch=master&style=for-the-badge)](https://github.com/webdevpraveen/packages-modern_upi_plugin/actions/workflows/flutter_ci.yml)
<div align="center">


[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Null Safety](https://img.shields.io/badge/Null_Safety-121212?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/null-safety)

</div>

A modern Flutter plugin for Android that seamlessly integrates with India's Unified Payments Interface (UPI). 

This plugin triggers a deep intent to launch *any* installed UPI application on the user's device (e.g., Google Pay, PhonePe, Paytm, BHIM) and captures the exact transaction status via `onActivityResult` callbacks.

## Why another UPI Plugin?

While building our financial apps, we tried using existing UPI plugins available on `pub.dev` (like [`upi_india`](https://pub.dev/packages/upi_india), [`upi_pay`](https://pub.dev/packages/upi_pay), etc.). However, we ran into several critical issues that broke the payment flow on modern Android devices. We built **Modern UPI Plugin** from scratch to solve these exact problems.

| Feature / Issue | Existing Legacy Plugins (e.g., `upi_india`) | Modern UPI Plugin |
| :--- | :--- | :--- |
| **Android 11+ Support** | ❌ Fails to launch UPI apps due to new `package visibility` restrictions. | ✅ Fully supports API 30+ intents with modern `<queries>` configuration. |
| **Codebase** | ❌ Written in deprecated Java with Legacy Flutter v1 embedding. | ✅ Written in 100% Modern Kotlin using the latest Flutter v2 embedding. |
| **Callback Reliability** | ❌ Frequently returns null or crashes when returning from the UPI app. | ✅ Uses robust `PluginRegistry.ActivityResultListener` to securely capture payment states. |
| **Maintenance** | ❌ Abandoned for 3+ years; incompatible with newer Gradle versions. | ✅ Actively maintained, Null-Safe, and built for modern Flutter sdks. |
##  Features
- **Universal Compatibility:** Works with any standard UPI app installed on the user's device via `upi://pay` intent.
- **Secure Status Callbacks:** Captures the exact transaction response (`SUCCESS`, `SUBMITTED`, `FAILED`, `CANCELLED`).
- **Lightweight & Fast:** Uses pure Kotlin on the native side for instantaneous payment launching without bloat.
- **Exception Handling:** Gracefully handles edge cases like "No UPI app installed" or "ActivityNotFound".

## Installation

To use this plugin directly from GitHub, add it to your `pubspec.yaml`:

```yaml
dependencies:
  modern_upi_plugin:
    git:
      url: https://github.com/webdevpraveen/packages-modern_upi_plugin.git
```

## Setup (Android)

In order for Android 11 (API level 30) and above to successfully query and launch UPI applications, you **must** declare package visibility in your app's `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest package="com.your.package.name">
    <!-- Required for UPI intents to work on Android 11+ -->
    <queries>
        <intent>
            <action android:name="android.intent.action.VIEW" />
            <data android:scheme="upi" />
        </intent>
    </queries>
    
    <application>
        ...
    </application>
</manifest>
```

## Usage

Import the plugin and initiate a transaction:

```dart
import 'package:modern_upi_plugin/modern_upi_plugin.dart';

void initiatePayment() async {
  final plugin = ModernUpiPlugin();
  
  try {
    final response = await plugin.startTransaction(
      receiverUpiId: 'merchant@upi',
      receiverName: 'Awesome Merchant',
      transactionRefId: 'TXN${DateTime.now().millisecondsSinceEpoch}',
      transactionNote: 'Payment for order #1234',
      amount: 150.00,
    );

    switch (response.status) {
      case UpiPaymentStatus.SUCCESS:
        print('Payment Successful! Ref: ${response.txnRef}');
        break;
      case UpiPaymentStatus.SUBMITTED:
        print('Payment Submitted (Pending).');
        break;
      case UpiPaymentStatus.FAILED:
        print('Payment Failed.');
        break;
      case UpiPaymentStatus.CANCELLED:
        print('User cancelled the payment.');
        break;
    }
  } catch (e) {
    print('Failed to launch UPI: $e');
  }
}
```

## Contributing
Feel free to open issues or submit Pull Requests if you'd like to extend support (e.g., iOS support) or improve functionality!

## Acknowledgements / Credits
Special thanks to the original [**`upi_india`**](https://pub.dev/packages/upi_india) package from pub.dev. We originally used it in our apps, and it served as a great inspiration for the Dart interface design before we completely rewrote the native implementation in modern Kotlin to support Android 11+ intent restrictions.
