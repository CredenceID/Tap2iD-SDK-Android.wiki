<p>
  This page lists the standard error codes encountered during the verification of identity credentials, 
  including <strong>mDL (mobile Driving Licence)</strong> and <strong>PDF417 (physical ID)</strong> formats. 
  Errors are categorized based on the verification phase — <strong>Device Engagement</strong>, 
  <strong>Data Retrieval</strong>, and <strong>Validation</strong>. Each entry includes the error code, 
  sub type or category, and a descriptive error message. This reference helps developers and system integrators 
  identify and troubleshoot issues during credential verification workflows.
</p>





<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Phase</th>
      <th>Error code</th>
      <th>Sub type / Error</th>
      <th>Error Message</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Device Engagement</td>
      <td>111</td>
      <td>Scanned QR code is invalid</td>
      <td>Please scan a valid QR code</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>112</td>
      <td>NFC static handover error</td>
      <td>Tap and try again</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>113</td>
      <td>NFC negotiated handover error</td>
      <td>Tap and try again</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>114</td>
      <td>NFC - not enabled</td>
      <td>Turn on the NFC and try again</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>115</td>
      <td>Connection Timeout</td>
      <td>Unable to verify mobile driving license. Please try again</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>116</td>
      <td>NFC tag error</td>
      <td>Not an ID. Please try a valid ID</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>117</td>
      <td>Other general Error</td>
      <td>General error occurred. Please try again</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>118</td>
      <td>If error code text is not available</td>
      <td>Transaction failed with unknown error</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>119</td>
      <td>If holder is not configured to accept bluetooth</td>
      <td>Only Bluetooth data retrieval option is available</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>120</td>
      <td>Fall back on earlier versions; the iOS version is lower than 17</td>
      <td>The feature is unsupported as the iOS version is below 17.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>121</td>
      <td>The mobile document request was canceled</td>
      <td>The mobile document request was canceled</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>122</td>
      <td>The request isn’t valid</td>
      <td>The request is invalid. Please try again</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>123</td>
      <td>The response isn’t valid</td>
      <td>The response from holder app is invalid</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>124</td>
      <td>The provided reader token for framework’s isn’t valid</td>
      <td>The provided reader token for framework’s is invalid</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>125</td>
      <td>The system can’t reach the network</td>
      <td>The system is unable to connect to the network.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>126</td>
      <td>The device isn’t allowed to perform the mobile document request</td>
      <td>The device is not authorized to make the mobile document request.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>127</td>
      <td>Mobile document reading isn’t supported on the current device</td>
      <td>Mobile document reading is not supported on the current device.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>128</td>
      <td>Mobile document reader service is unavailable</td>
      <td>The mobile document reader service is currently unavailable.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>129</td>
      <td>The current reader session has expired</td>
      <td>The current reader session has expired. Please refresh the page or start a new session.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>130</td>
      <td>The system is busy</td>
      <td>The system is currently busy. Please try again later.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>131</td>
      <td>The framework encountered a problem which the system can’t interpret</td>
      <td>It looks like something went wrong with the system. The framework encountered a problem which the system can’t interpret</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>132</td>
      <td>General NFC device engagement error</td>
      <td>General error occurred. Please try again</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>133</td>
      <td>Tag lost error</td>
      <td>The tag is lost. Please hold the phone a little bit longer.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>134</td>
      <td>Contactless reader disconnected</td>
      <td>The contactless reader is not connected. Check the terminal and try again.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>135</td>
      <td>Contactless reader busy</td>
      <td>The contactless reader is in use by another app. Try again when it is free.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>136</td>
      <td>Contactless reader adapter fault</td>
      <td>The contactless reader adapter failed.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>137</td>
      <td>Contactless reader timeout</td>
      <td>The contactless reader did not answer in time. Tap and try again.</td>
    </tr>
    <tr>
      <td>Device Engagement</td>
      <td>138</td>
      <td>Contactless reader invalid response</td>
      <td>The contactless reader returned an invalid response; a response must end with SW1 SW2.</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>211</td>
      <td>Unable to initialize BLE</td>
      <td>Please restart Bluetooth and try again</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>212</td>
      <td>BLE connection Error</td>
      <td>Bluetooth connection failed. Please try again</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>213</td>
      <td>BLE L2CAP Error</td>
      <td>Bluetooth connection failed. Please try again</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>214</td>
      <td>Connection Timeout</td>
      <td>Connection timeout. Please try again & keep your device nearby</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>215</td>
      <td>Invalid mDL</td>
      <td>Invalid mDL. Please scan a valid mDL</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>216</td>
      <td>Consent denied for all.\n- Consent explicietly denied using "Deny" button on holder app\n- Although everything is checked, but I clicked on Deny button</td>
      <td>Please provide consent to share driving license data</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>217</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>218</td>
      <td>Data retrieval failed with unknown error</td>
      <td>Data retrieval failed with unknown error</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>219</td>
      <td>Consent denied for all attributes when no attribute is returned\n- This is same as I uncheck and then say ok during verification</td>
      <td>Please provide consent for sharing mDL data</td>
    </tr>
    <tr>
      <td>Data Retrieval</td>
      <td>220</td>
      <td>Invalid CBOR : There is some issue with decrypting databytes with CBOR</td>
      <td>Invalid CBOR : There is some issue with decrypting databytes with CBOR</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>311</td>
      <td>Issuer data authentication (mDL data has been modified)</td>
      <td>mDL data authentication failed</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>312</td>
      <td>Issuer data authentication (mDL cloned to a different device)</td>
      <td>mDL data authentication failed</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>313</td>
      <td>Issuing authority not trusted</td>
      <td>mDL issuing authority not trusted</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>314</td>
      <td>Issuing authority certificate expired</td>
      <td>mDL issuing authority certificate expired</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>315</td>
      <td>General validation error</td>
      <td>Unable to verify mobile driving license. Please try again</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>316</td>
      <td>Age over NN, Fail</td>
      <td>mDL: Age verification failed\nPhysical: Age not NN</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>318</td>
      <td>mDoc validity expired</td>
      <td>Driving license is expired</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>319</td>
      <td>Visual verif -Pass</td>
      <td>Visual verification passed</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>320</td>
      <td>Visual verif -Fail</td>
      <td>Visual verification failed</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>321</td>
      <td>ID attribute missing or not shared</td>
      <td>One or more ID attributes are not shared</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>322</td>
      <td>Issuer certificate signature does not match</td>
      <td>Issuer certificate signature does not match</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>323</td>
      <td>Issuer certificate is not valid</td>
      <td>Issuer certificate is not valid</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>324</td>
      <td>MSO is not valid (i.e. Current date does not fall in range when the MSO was valid from <-> valid until)</td>
      <td>MSO is not valid (i.e. Current date does not fall in range when the MSO was valid from <-> valid until)</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>325</td>
      <td>No match found for issuer cert in local trust store</td>
      <td>No match found for issuer cert in local trust store</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>326</td>
      <td>Issuer certificate CA does not match with cert in local trust store</td>
      <td>Issuer certificate CA does not match with cert in local trust store</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>327</td>
      <td>There was a exception processing issuer certificate</td>
      <td>There was an exception processing issuer certificate</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>328</td>
      <td>mDL Issue Date is Not Valid</td>
      <td>mDL Issue Date is Not Valid</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>329</td>
      <td>Issuer certificate is expired</td>
      <td>Issuer certificate is expired</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>330</td>
      <td>mDL Expired</td>
      <td>mDL Expired</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>331</td>
      <td>Requested data identifiers are missing in response</td>
      <td>Requested data identifiers are missing in response</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>332</td>
      <td>Values for requested data identifiers are missing in response</td>
      <td>Values for requested data identifiers are missing in response</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>333</td>
      <td>Consent denied for all attributes when no attribute is returned</td>
      <td>Please provide consent for sharing mDL data</td>
    </tr>
    <tr>
      <td>Validation (PDF417)</td>
      <td>439</td>
      <td>PDF417 verdict: suspicious</td>
      <td>SUSPICIOUS</td>
    </tr>
    <tr>
      <td>Validation (PDF417)</td>
      <td>440</td>
      <td>PDF417 verdict: fake</td>
      <td>FAKE</td>
    </tr>
    <tr>
      <td>Validation (PDF417)</td>
      <td>441</td>
      <td>PDF417 verdict: classifier error</td>
      <td>CLASSIFIER INTERNAL ERROR</td>
    </tr>
    <tr>
      <td>Validation</td>
      <td>TBD</td>
      <td>Consent denied for portrait</td>
      <td>Please provide consent to show holder portrait</td>
    </tr>
  </tbody>
</table>