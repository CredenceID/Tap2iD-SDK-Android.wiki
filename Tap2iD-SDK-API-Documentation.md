# Tap2iD SDK Documentation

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

```kotlin
data class SdkConfig(
    val apiKey: String,
    val applicationContext: Context
)
```

#### InitSdkResultListener

```kotlin
interface InitSdkResultListener {
    fun onInitializationSuccess(result: SdkInitializationResult)
    fun onInitializationFailure(error: Error)
}
```

#### Example

```kotlin
val config = SdkConfig(
    apiKey = "your_api_key_here",
    applicationContext = applicationContext
)

lifecycleScope.launch {
    Tap2iDSdk.initSdk(config, object : InitSdkResultListener {
        override fun onInitializationSuccess(result: SdkInitializationResult) {
            // SDK ready to use
        }
        
        override fun onInitializationFailure(error: Error) {
            // Handle initialization error
        }
    })
}
```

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

#### VerificationResult

```kotlin
data class VerificationResult(
    val mdocAttributes: MdocAttributes,           // Extracted credential attributes
    val isIssuerSignedAuthenticated: Boolean,     // Issuer signature validation
    val isDeviceSignedAuthenticated: Boolean,     // Device signature validation
    val issuerInfo: String,                       // Issuer information
    val isIssuerVerified: Boolean,                // Issuer trust verification
    val isMsoSigned: Boolean,                     // Mobile Security Object signature
    val validationErrors: MutableSet?  // Any validation errors encountered
)
```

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
            // Handle stage-specific errors
        }
        
        override fun onVerificationStageCompleted(stage: VerificationStage) {
            // Stage completed successfully
        }
        
        override fun onVerificationCompleted(verificationResult: VerificationResult) {
            // Access credential data
            val attributes = verificationResult.mdocAttributes
            val isValid = verificationResult.isIssuerSignedAuthenticated && 
                         verificationResult.isDeviceSignedAuthenticated
            
            if (isValid) {
                // Process verified credential
            } else {
                // Handle validation failure
                verificationResult.validationErrors?.forEach { error ->
                    Log.e("Verification", "Error: ${error.message}")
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
)

enum class PDF417Verdict { REAL, FAKE, SUSPICIOUS, ERROR }

data class PDF417ClassifierCode(val code: Int, val message: String)

data class Pdf417CryptoVerification(
    val authority: String,   // e.g. "CA_DMV", "NY_DMV", "VA_DMV"
    val checked: Boolean,    // true when a signature check was evaluated
    val verified: Boolean,   // true when the signature is valid
    val detail: String?
)

data class Pdf417Attestations(
    val documentExpired: Boolean = false,        // Expiry date is strictly before today
    val ageAttestationPassed: Boolean? = null    // Holder meets configured minimum age; null if not requested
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

        // Document-expiry attestation (evaluated when the active profile requests the expiry field)
        if (result.attestations.documentExpired) {
            Log.w(TAG, "Document is EXPIRED")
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
- `PDF417Verdict.ERROR` is returned — rather than an exception thrown — for a blank or non-AAMVA payload, and when the SDK has not been initialized. Inspect `errors` for the reason (`1000` SDK not initialized, `1001` classification failed, `1002` no profile).
- Cryptographic verification is only available for issuing authorities that publish signing keys (currently CA, NY and VA). For all other states `crypto.checked` is `false`, and the verdict rests on the classifier alone.
- The PDF417 classifier ships inside the `tap2idSdk` artifact — no additional dependency is required.
- The classifier uses native code and requires an **arm64** device.

---

## Utility Methods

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
- **Comprehensive Validation** – Issuer signatures, device signatures, and certificate chain validation
- **Coroutine-Based API** – Modern async/await pattern for smooth integration
- **Granular Lifecycle Events** – Track verification progress at each stage
- **Detailed Error Reporting** – Actionable error messages for troubleshooting

## Support

For technical support, API keys, or questions:
- Email: support@credenceid.com
- Documentation: [developer.credenceid.com](https://developer.credenceid.com)

*Copyright © 2026 CredenceID LLC - All Rights Reserved*