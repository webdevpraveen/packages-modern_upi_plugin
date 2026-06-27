## 1.0.0

* **Initial Release:** 🚀
* Complete native Kotlin integration for deep `upi://pay` intents.
* Support for handling `onActivityResult` to securely parse `SUCCESS`, `FAILED`, `CANCELLED`, and `SUBMITTED` states.
* Added `UpiPaymentResponse` and `UpiPaymentStatus` enums for robust type-safe Flutter callbacks.
* Graceful error handling for missing UPI apps (ActivityNotFoundException).
