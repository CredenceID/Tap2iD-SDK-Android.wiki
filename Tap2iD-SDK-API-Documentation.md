### Introduction
The Tap2iD SDK is based on the ISO/IEC 18013-5:2021 standard which establishes an interoperable digital representation for mobile based credentials such as mobile drivers licenses (mDL)

### Public APIs for SDK

#### Step 1: SDK Initialization 
 * Initializes the Tap2iD SDK with the provided configuration
 * @param config The SDK configuration specifying initialization parameters
 * @param initSdkListener Listener to get success and failure events for initialization of SDK

suspend fun initSdk(config: SdkConfig, initSdkCallbackListener: InitSdkCallbackListener)

| Parameter               | Description   |
| ----------------------  | ------------- |
| config                  | data class SdkConfig (<br> val applicationContext: Context, Only for Android (<br> val apiKey: String)|
| initSdkCallbackListener | interface InitSdkCallbackListener {(<br>fun onSuccess(profileData: Profile, trustSettings: TrustSettings) (<br>fun onFailure(error: Throwable)}|

<br>

| Parameter               | Description   |
| ----------------------  | ------------- |
| profileData             | data class Profile(val name: String, attributes: Attributes)|
| trustSettings           | data class TrustSettings(val listOfCerts: List<X509Cert>)|


#### Step 2: Verify MDoc
 * Suspended function to verify Mdoc using the provided engagement configuration
 * This method should be called from a Coroutine Scope
 * @param engagementConfig Configuration object that encapsulates settings for engagement features, such as QR code and NFC configurations
 * @param mdocVerificationListener listener to provide updates for success and failure of each stage of mDL
suspend fun verifyMdoc(engagementConfig: EngagementConfig, mDocVerificationListener: MdocVerificationListener)

<br>

| Parameter                    | Description   |
| ---------------------------  | ------------- |
| engagementConfig             | data class EngagementConfig( <br> val qrConfig: QrConfig? = null, <br>  val nfcConfig: NfcConfig? = null, <br> ) <br> <br> //nfcConfig <br> data class NfcConfig(val activity: Activity) <br> //qrConfig <br>  data class QrConfig(val mDocString: String) |
| mdocVerificationListener     |fun onVerificationStageStarted(stage: VerificationStage) <br> fun onVerificationStageError(stage: VerificationStage, error: Throwable)<br>fun onVerificationStageCompleted(stage: VerificationStage)<br>fun onVerificationCompleted(mdocAttributes: MdocAttributes, validationResult: ValidationResult) |

Issuer verification and certificate validation result can be obtained from below method in the mdocVerificationListener 

```
fun onVerificationCompleted(mdocAttributes: MdocAttributes, validationResult: ValidationResult)
```
Where validation result will have below params
```
data class ValidationResult(
    val isIssuerSignedAuthenticated: Boolean,
    val isDeviceSignedAuthenticated: Boolean,
    val issuerInfo : String,
    val isIssuerVerified : Boolean,
    val isMsoSigned : Boolean,
)
```