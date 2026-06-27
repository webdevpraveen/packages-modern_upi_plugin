# 💸 Modern UPI Plugin

A robust and modern Flutter plugin for Android that seamlessly integrates with India's Unified Payments Interface (UPI). 

This plugin triggers a deep intent to launch *any* installed UPI application on the user's device (e.g., Google Pay, PhonePe, Paytm, BHIM) and captures the exact transaction status via `onActivityResult` callbacks.

## ✨ Features
- 🚀 **Universal Compatibility:** Works with any standard UPI app installed on the user's device via `upi://pay` intent.
- 🔐 **Secure Status Callbacks:** Captures the exact transaction response (`SUCCESS`, `SUBMITTED`, `FAILED`, `CANCELLED`).
- ⚡ **Lightweight & Fast:** Uses pure Kotlin on the native side for instantaneous payment launching without bloat.
- 🛠 **Exception Handling:** Gracefully handles edge cases like "No UPI app installed" or "ActivityNotFound".

## 📦 Installation

To use this plugin directly from GitHub, add it to your `pubspec.yaml`:

```yaml
dependencies:
  modern_upi_plugin:
    git:
      url: https://github.com/webdevpraveen/modern_upi_plugin.git
```

## ⚙️ Setup (Android)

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

## 💻 Usage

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

## 🤝 Contributing
Feel free to open issues or submit Pull Requests if you'd like to extend support (e.g., iOS support) or improve functionality!

<div align="center">
  Built with ❤️ by WebDevPraveen
</div>
