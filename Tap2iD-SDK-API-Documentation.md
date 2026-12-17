# Tap2iD SDK Documentation

*This page describes SDK 2.3.0. See the [release notes](https://github.com/CredenceID/Tap2iD-SDK-Android/releases) for what changed in each version.*

## Overview

Tap2iD SDK enables seamless verification of mobile credentials (mDL) based on the ISO/IEC 18013-5:2021 standard. Verify digital IDs through QR codes, NFC, or both with just a few lines of code.

The SDK also verifies the **PDF417 barcode** on the back of a physical AAMVA driver's license, so a single integration covers both digital and physical identity documents.

---

## Getting Started

### Step 1: Initialize the SDK

Initialize the SDK with your API key and application context.

```kotlin
suspend fun initSdk(
    config: SdkConfig, 
    initSdkListener: InitSdkResultListener
)
```

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `config` | `SdkConfig` | SDK configuration with API key and context |
| `initSdkListener` | `InitSdkResultListener` | Callback for initialization results |

#### SdkConfig

Build it with `SdkConfigBuilder`. Later SDK versions add options to `SdkConfig`, and code that uses the builder keeps working when they do.

| Builder method | Required | Description |
|----------------|----------|-------------|
| `setApiKey(String)` | Yes | The license key VwC issued for your application's package name |
| `setApplicationContext(Context)` | Yes | The application context |
| `setLoggingEnabled(Boolean)` | No | Writes the SDK's diagnostic logs to Logcat. Off by default |
| `setContactlessReader(ContactlessReader?)` | No | Your terminal's own NFC reader, used instead of Android's NFC. See [Use your own NFC reader](#use-your-own-nfc-reader) |

#### InitSdkResultListener

```kotlin
interface InitSdkResultListener {
    fun onInitializationSuccess(result: SdkInitializationResult)
    fun onInitializationFailure(error: Error)
}
```

#### Example

```kotlin
val config = SdkConfigBuilder()
    .setApiKey("your_api_key_here")
    .setApplicationContext(applicationContext)
    .setLoggingEnabled(BuildConfig.DEBUG)
    .build()

lifecycleScope.launch {
    Tap2iDSdk.initSdk(config, object : InitSdkResultListener {
        override fun onInitializationSuccess(result: SdkInitializationResult) {
            // SDK ready to use
            val profile = result.licenseVerificationResult.profileName
        }
        
        override fun onInitializationFailure(error: Error) {
            // Handle initialization error
        }
    })
}
```

#### Notes

- `initSdk` is safe to call from the main thread: the work runs in the background, and the listener is called back on the caller's coroutine context.
- Initialize once. A call made after a successful one fails with "already active". After a failure you can call it again.
- An expired, deleted or archived license is reported through `onInitializationFailure`.
- If the calling coroutine is cancelled, initialization stops and the listener is not called.

---

### Step 2: Verify mDoc

Verify mobile credentials via QR code, NFC, or both.

```kotlin
suspend fun verifyMdoc(
    engagementConfig: EngagementConfig,
    mdocVerificationListener: MdocVerificationListener
)
```

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `engagementConfig` | `EngagementConfig` | Verification method configuration (QR/NFC) |
| `mdocVerificationListener` | `MdocVerificationListener` | Callback for verification lifecycle events |

#### EngagementConfig

Configure QR code verification, NFC verification, or both.

```kotlin
data class EngagementConfig(
    val qrConfig: QrConfig? = null,
    val nfcConfig: NfcConfig? = null
)

data class QrConfig(
    val mDocString: String  // QR code payload
)

data class NfcConfig(
    val activity: Activity  // Activity for NFC operations
)
```

#### MdocVerificationListener

Track verification progress through granular lifecycle callbacks.

```kotlin
interface MdocVerificationListener {
    // Called when a verification stage begins
    fun onVerificationStageStarted(stage: VerificationStage)
    
    // Called if a verification stage encounters an error
    fun onVerificationStageError(stage: VerificationStage, error: Throwable)
    
    // Called when a verification stage completes successfully
    fun onVerificationStageCompleted(stage: VerificationStage)
    
    // Called with final verification result and credential data
    fun onVerificationCompleted(verificationResult: VerificationResult)
}
```

A successful verification reports these stages in order:

| Stage | Started | Completed |
|-------|---------|-----------|
| `NFC_ENGAGEMENT` or `QR_ENGAGEMENT` | The SDK is ready for the tap or is reading the QR code | Engagement is done |
| `CONNECTION` | - | The phone is connected |
| `SEND_MDOC_REQUEST` | The request is sent and the holder is asked for consent | The holder consented |
| `PARSE_MDOC_RESPONSE` | The response is being validated | Validation is done |

`onVerificationCompleted` follows. A failure ends the sequence with `onVerificationStageError`.

#### Errors you can act on

These arrive in `onVerificationStageError` for the `SEND_MDOC_REQUEST` stage. Check the type, not the message text. Every other failure is a plain `Error`.

| Type | Meaning |
|------|---------|
| `MdocVerificationError.Timeout` | The holder did not answer in time |
| `MdocVerificationError.HolderDeclined` | The holder declined to share |
| `MdocVerificationError.NoWirelessDocType` | The VwC profile requests no document type a wallet can answer, for example only `aamva.pdf417`. Add one, such as `org.iso.18013.5.1.mDL`, then call `refreshConfiguration()` |

#### VerificationResult

```kotlin
data class VerificationResult(
    val documents: List<VerifiedDocument>,
    val status: VerificationStatus                // SUCCESS | PARTIAL_SUCCESS | FAILURE
)

data class VerifiedDocument(
    val docType: String,                          // e.g. "org.iso.18013.5.1.mDL"
    val nameSpaces: List<VerifiedNamespace>,      // Extracted attributes, by namespace
    val authentication: AuthenticationResult,
    val ageAttestationPassed: Boolean? = null     // See "Age check" below
)

data class VerifiedNamespace(
    val name: String,
    val attributes: Map<String, Any?>
)

data class AuthenticationResult(
    val securityChecks: SecurityChecks,
    val msoValidity: MsoValidity,
    val trustAttributes: TrustAttributes,
    val validationErrors: List<String> = emptyList(),
    val isDocumentExpired: Boolean = false        // Only evaluated when the profile enables the expiry check
) {
    val authenticationStatus: AuthenticationStatus  // SUCCESS | WARNING | FAILURE
}

data class SecurityChecks(
    val isIssuerSignedValid: Boolean,             // Issuer signature
    val isDeviceSignedValid: Boolean,             // Device signature
    val areDigestsValid: Boolean                  // Data not modified
)

data class MsoValidity(
    val status: MsoStatus,                        // VALID | NOT_YET_VALID | EXPIRED | UNKNOWN
    val signTimestamp: Long? = null,
    val validFrom: Long? = null,
    val validUntil: Long? = null
)

data class TrustAttributes(
    val isIssuerTrusted: Boolean,
    val chainStatus: TrustStatus,                 // VERIFIED | EXPIRED | UNTRUSTED
    val issuerDistinguishedName: String? = null
)
```

`authenticationStatus` sums up one document:

| Value | Meaning |
|-------|---------|
| `SUCCESS` | The document is authentic and its issuer is trusted |
| `WARNING` | The document is authentic, but its issuer is not in your trusted list |
| `FAILURE` | A signature or digest check failed, the document's security data is not valid, or the document is expired |

#### Age check

`ageAttestationPassed` is set when your VwC profile enables the age check:

| Value | Meaning |
|-------|---------|
| `true` | The holder is at least the age set in the profile |
| `false` | The holder is younger |
| `null` | The check is off, or the document does not prove the age either way. Show it as "Not verified", never as "Passed" |

An `age_over_NN` attribute only counts when it settles the question. `age_over_18 = true` does not prove that the holder is over 21; the SDK then uses the birth date, if the document shares it. The age check is separate from `authenticationStatus`: an underage holder's document is still authentic.

#### Example: QR Code Verification

```kotlin
val qrConfig = EngagementConfig(
    qrConfig = QrConfig(mDocString = scannedQrCode)
)

lifecycleScope.launch {
    Tap2iDSdk.verifyMdoc(qrConfig, object : MdocVerificationListener {
        override fun onVerificationStageStarted(stage: VerificationStage) {
            // Update UI: show progress for current stage
        }
        
        override fun onVerificationStageError(stage: VerificationStage, error: Throwable) {
            when (error) {
                is MdocVerificationError.Timeout -> { /* Ask the holder to try again */ }
                is MdocVerificationError.HolderDeclined -> { /* The holder said no */ }
                else -> Log.e("Verification", "$stage failed: ${error.message}")
            }
        }
        
        override fun onVerificationStageCompleted(stage: VerificationStage) {
            // Stage completed successfully
        }
        
        override fun onVerificationCompleted(verificationResult: VerificationResult) {
            verificationResult.documents.forEach { document ->
                when (document.authentication.authenticationStatus) {
                    AuthenticationStatus.SUCCESS -> {
                        // Process verified credential
                        val attributes = document.nameSpaces.flatMap { it.attributes.entries }
                    }
                    AuthenticationStatus.WARNING -> {
                        // Authentic, but the issuer is not in your trusted list
                    }
                    else -> {
                        // Handle validation failure
                        document.authentication.validationErrors.forEach { error ->
                            Log.e("Verification", "Error: $error")
                        }
                    }
                }
            }
        }
    })
}
```

#### Example: NFC Verification

```kotlin
val nfcConfig = EngagementConfig(
    nfcConfig = NfcConfig(activity = this)
)

lifecycleScope.launch {
    Tap2iDSdk.verifyMdoc(nfcConfig, verificationListener)
}
```

#### Example: Dual Mode (QR + NFC)

```kotlin
val dualConfig = EngagementConfig(
    qrConfig = QrConfig(mDocString = scannedQrCode),
    nfcConfig = NfcConfig(activity = this)
)

lifecycleScope.launch {
    Tap2iDSdk.verifyMdoc(dualConfig, verificationListener)
}
```

#### Cancel a verification

Cancel the coroutine that called `verifyMdoc`. The SDK turns NFC off and closes the connection, the listener receives no further calls, and nothing is sent to VwC.

```kotlin
val verification = lifecycleScope.launch {
    Tap2iDSdk.verifyMdoc(nfcConfig, verificationListener)
}

cancelButton.setOnClickListener { verification.cancel() }
```

#### Use your own NFC reader

Some terminals do not offer their NFC through Android. For those, implement `ContactlessReader` as a small adapter over the terminal's NFC SDK and set it at initialization. The reader does the tap; the ID data still travels over Bluetooth.

```kotlin
val config = SdkConfigBuilder()
    .setApiKey("your_api_key_here")
    .setApplicationContext(applicationContext)
    .setContactlessReader(terminalReader)
    .build()
```

Start verifications as before, with `NfcConfig(activity)`. For each one the SDK calls your adapter in this order, on background threads:

| Method | What your adapter does |
|--------|------------------------|
| `attach` | Opens the terminal's NFC |
| `availability` | Returns `AVAILABLE`, `DISCONNECTED` or `BUSY` |
| `startDetection` | Starts looking for a phone, and tells the listener when one is ready |
| `transceive` | Sends one command to the phone and returns the response, status bytes included |
| `release` | Stops and frees the NFC. Always called last, also after an error or a cancellation |

The SDK takes its reader when it initializes, so changing it needs an app restart. Reader problems arrive in `onVerificationStageError` for the `NFC_ENGAGEMENT` stage, with a [code from 132 to 138](https://github.com/CredenceID/Tap2iD-SDK-Android/wiki/Guide-for-Credential-Verification-Errors) in the message.

For a complete adapter and a step-by-step guide, see [Tap2iD-Android-SDK-External-NFC-Reference](https://github.com/CredenceID/Tap2iD-Android-SDK-External-NFC-Reference). The [sample app](https://github.com/CredenceID/Tap2iD-SDK-Android/tree/main/app) uses the same adapter for a USB contactless reader.

---

### Step 3: Verify a PDF417 Barcode (Physical Driver's License)

In addition to mobile credentials, the SDK verifies the **PDF417 barcode** on the back of a physical AAMVA driver's license / ID. Capture the raw barcode string — typically from a camera decode (ML Kit's `Barcode.FORMAT_PDF417`) or a hardware scanner — and pass it to `verifyPdf417`. An AAMVA payload starts with the compliance indicator `@`, which is a convenient way to route a scanned value to PDF417 rather than mDoc engagement.

```kotlin
suspend fun verifyPdf417(
    request: Pdf417VerificationRequest
): Pdf417VerificationResult
```

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `request` | `Pdf417VerificationRequest` | Wraps the raw AAMVA PDF417 string |

```kotlin
data class Pdf417VerificationRequest(val pdf417Value: String)
```

#### Pdf417VerificationResult

Unlike `verifyMdoc`, this is a single suspending call with no lifecycle listener — the result is returned directly.

```kotlin
data class Pdf417VerificationResult(
    val verdict: PDF417Verdict,                   // REAL | FAKE | SUSPICIOUS | ERROR
    val confidenceLevel: Int,                     // 0 - 100
    val stateCode: String?,                       // e.g. "CA"; null if unparseable
    val fields: Map<String, Any?>,                // ISO mDL attribute names -> values
    val errors: List<PDF417ClassifierCode>,       // Failures (code < 5000)
    val crypto: Pdf417CryptoVerification,         // Cryptographic authenticity
    val warnings: List<PDF417ClassifierCode>,     // Non-fatal findings (code >= 5000)
    val attestations: Pdf417Attestations          // Profile-driven attestations
) {
    val verdictError: Pdf417VerdictError?         // The verdict as reported to VwC; null for REAL
}

enum class PDF417Verdict { REAL, FAKE, SUSPICIOUS, ERROR }

data class Pdf417VerdictError(val code: Int, val message: String)   // 439 suspicious, 440 fake, 441 classifier error

data class PDF417ClassifierCode(val code: Int, val message: String)

data class Pdf417CryptoVerification(
    val authority: String,   // e.g. "CA_DMV", "NY_DMV", "VA_DMV"
    val checked: Boolean,    // true when a signature check was evaluated
    val verified: Boolean,   // true when the signature is valid
    val detail: String       // For logs; empty when no check applied
)

data class Pdf417Attestations(
    val documentExpired: Boolean? = null,        // Expiry date is before today; null if not checked
    val ageAttestationPassed: Boolean? = null    // Holder meets configured minimum age; null if not checked
)
```

> **Errors vs. warnings:** the SDK splits these into two separate lists, so you do not need to test code
> ranges yourself. `PDF417ClassifierCode.WARNING_CODE_FLOOR` (5000) is the boundary: codes at or above it
> are warnings, codes below it are errors.

#### Example

```kotlin
lifecycleScope.launch {
    try {
        val result = Tap2iDSdk.verifyPdf417(Pdf417VerificationRequest(scannedBarcode))

        Log.d(TAG, "Verdict: ${result.verdict} (${result.confidenceLevel}%) State: ${result.stateCode}")

        // Cryptographic authenticity (supported issuing authorities: CA, NY, VA)
        if (result.crypto.checked) {
            val status = if (result.crypto.verified) "VERIFIED" else "NOT verified"
            Log.d(TAG, "Crypto (${result.crypto.authority}): $status")
        }

        // Document-expiry attestation (evaluated when the active profile enables the expiry check)
        when (result.attestations.documentExpired) {
            true -> Log.w(TAG, "Document is EXPIRED")
            false -> Log.d(TAG, "Document is not expired")
            null -> Log.d(TAG, "Expiry not checked")
        }

        // Extracted fields (ISO mDL attribute names, e.g. family_name, given_name, birth_date)
        result.fields.forEach { (key, value) -> Log.d(TAG, "$key: $value") }

        result.errors.forEach { Log.e(TAG, "[${it.code}] ${it.message}") }
        result.warnings.forEach { Log.w(TAG, "[${it.code}] ${it.message}") }
    } catch (t: Throwable) {
        // e.g. the native classifier is unavailable on a non-arm64 device
        Log.e(TAG, "PDF417 verification failed", t)
    }
}
```

#### Notes

- **The verdict is independent of expiry.** An authentic but expired card is still `REAL`; expiry is surfaced separately via `attestations.documentExpired`.
- **Show a `null` `documentExpired` as "Not checked"**, never as "Not expired". When the profile asks for the check but the barcode has no usable expiry date, `warnings` also holds code `5100`.
- **A verdict other than `REAL` does not fail the VwC transaction.** It is reported there as a validation error on the document, with the code and message in `verdictError`.
- `PDF417Verdict.ERROR` is returned — rather than an exception thrown — for a blank or non-AAMVA payload, and when the SDK has not been initialized. Inspect `errors` for the reason (`1000` SDK not initialized, `1001` classification failed, `1002` no profile).
- Cryptographic verification is only available for issuing authorities that publish signing keys (currently CA, NY and VA). For all other states `crypto.checked` is `false`, and the verdict rests on the classifier alone.
- The PDF417 classifier ships inside the `tap2idSdk` artifact — no additional dependency is required.
- The classifier uses native code and requires an **arm64** device.

---

## Utility Methods

### Refresh the Configuration

```kotlin
suspend fun refreshConfiguration(): ConfigurationRefreshResult
```

Downloads the VwC profile and trust settings again while the SDK is running, so a change in the portal applies without restarting your app. Call it after `initSdk` has succeeded. A verification in progress keeps the profile it started with. If the refresh fails, the previous configuration stays in use.

```kotlin
lifecycleScope.launch {
    val refresh = Tap2iDSdk.refreshConfiguration()
    if (refresh.isRefreshed) {
        Log.d("SDK", "Profile in use: ${refresh.profileName}")
    } else {
        Log.w("SDK", "Refresh failed", refresh.error)
    }
}
```

### Get SDK Version

```kotlin
fun getSdkVersion(): String
```

Returns the current SDK version string.

```kotlin
val version = Tap2iDSdk.getSdkVersion()
Log.d("SDK", "Using Tap2iD SDK version: $version")
```

---

## Key Features

- **ISO/IEC 18013-5:2021 Compliant** – Full standard compliance for mDL verification
- **Physical ID Support** – AAMVA PDF417 barcode verification with cryptographic authenticity checks
- **Multi-Modal Verification** – Support for QR codes, NFC, or both simultaneously
- **Your Own NFC Reader** – Support for terminals whose NFC is not available through Android
- **Comprehensive Validation** – Issuer signatures, device signatures, and certificate chain validation
- **Coroutine-Based API** – Modern async/await pattern for smooth integration
- **Granular Lifecycle Events** – Track verification progress at each stage
- **Detailed Error Reporting** – Actionable error messages for troubleshooting

## Support

For technical support, API keys, or questions:
- Email: support@credenceid.com
- Documentation: [developer.credenceid.com](https://developer.credenceid.com)

*Copyright © 2026 CredenceID LLC - All Rights Reserved*