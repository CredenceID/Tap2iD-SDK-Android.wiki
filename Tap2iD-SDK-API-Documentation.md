# Tap2iD SDK Documentation

## Overview

Tap2iD SDK enables seamless verification of mobile credentials (mDL) based on the ISO/IEC 18013-5:2021 standard. Verify digital IDs through QR codes, NFC, or both with just a few lines of code.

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
- **Multi-Modal Verification** – Support for QR codes, NFC, or both simultaneously
- **Comprehensive Validation** – Issuer signatures, device signatures, and certificate chain validation
- **Coroutine-Based API** – Modern async/await pattern for smooth integration
- **Granular Lifecycle Events** – Track verification progress at each stage
- **Detailed Error Reporting** – Actionable error messages for troubleshooting

---

## Requirements

- **Minimum SDK**: Android API 24 (Android 7.0)
- **Kotlin**: 1.5+
- **Coroutines**: Required for SDK initialization and verification

---

## Support

For technical support, API keys, or questions:
- Email: support@credenceid.com
- Documentation: [developer.credenceid.com](https://developer.credenceid.com)

*Copyright © 2024 CredenceID LLC - All Rights Reserved*