# Privacy Policy for Portal Video Downloader

Effective Date: April 15, 2026

Portal Video Downloader ("we", "our", or "the Extension") is committed to protecting your privacy. This Privacy Policy explains how our extension handles information when you use it.

## 1. Information Collection and Use
Portal Video Downloader does not collect, store, or transmit any personal data or personally identifiable information (PII) to any external servers. All operations are performed locally on your device or via direct interaction with media sources you choose to access.

### 1.1 Technical Data
To provide the core functionality (detecting and downloading media), the extension analyzes network request metadata and page content locally. This information is used strictly to identify media URLs and is not recorded or shared.

### 1.2 Storage
The extension uses the chrome.storage API to save your local preferences (such as preferred video quality). These settings remain on your device and are not synced with any third-party services unless you have Chrome Sync enabled.

## 2. Permissions Justification
We follow the principle of least privilege. The following permissions are required for the extension to function:
- host_permissions (*://*/*): To detect media sources on any website the user visits.
- scripting: To provide the user interface (Download buttons) on video pages.
- downloads: To initiate the saving of media files to the user's local device.
- notifications: To inform the user when a processing task is complete.
- activeTab: To interact with the current page upon user request.
- webRequest: To identify media streams (HLS/DASH) hidden in network traffic.

## 3. Third-Party Services
The extension may interact with third-party media hosting services or CDNs to retrieve video content. These interactions are subject to the privacy policies of those respective third-party sites. We do not control and are not responsible for the privacy practices of external websites.

## 4. Data Security
Since no data is collected or transmitted by the Extension, there is no risk of your personal data being compromised from our side. We recommend that users always download content only from trusted sources.

## 5. Changes to This Policy
We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on this page.

## 6. Contact Us
If you have any questions about this Privacy Policy, please contact us via our GitHub repository.