---
layout: null
permalink: /privacy/
title: MiniShield Privacy Policy
lang: en
---

# MiniShield Privacy Policy

**Effective date:** 5 November 2026  
**Last updated:** 7 December 2026  
**Privacy contact:** [privacy_policy.ios@proton.me](mailto:privacy_policy.ios@proton.me)  
**App support:** [GitHub Issues](https://github.com/veronikakudlai/minishield-public/issues)

### 1. Introduction

This Privacy Policy describes how the MiniShield application for Safari (the “App”) handles information, how its extensions work, how preferences are stored locally, and how protection rules are updated.

MiniShield helps reduce ads, tracking requests, cookie notices and certain intrusive interface elements in Safari. The App does not require registration, a user account or sending the developer a list of websites you visit in order to provide its core functions.

### 2. Information used on your device

To apply the protection options you select, the App may store the following on your device:

- whether protection is enabled, your selected mode and feature preferences, including confirmation for supported messenger links;
- full-site exclusions, cookie-only exclusions and site-compatibility exclusions (which disable native CSS hiding and, where available, optional CNAME filtering for the selected website and its subdomains);
- locally stored rules, including optional CNAME filters where available, their versions, checksums and information used to validate updates and restore a previous version;
- technical state indicating whether updated settings have been applied to the Safari extension;
- automatic update preferences and local records of successful or unsuccessful filter update checks, used to schedule subsequent checks;
- local records of app visit dates and previous rating-prompt requests, including the app version, used to limit how often a rating prompt is requested.

Within permissions granted in Safari, the Web Extension may access information from an open page to identify ad elements, cookie notices and optional sign-in prompts. This may include the page address, DOM structure, element attributes, visible control labels and limited indicators of cookie state. These details are processed locally and are not sent to the developer.

When confirmation is enabled, MiniShield checks supported links to Telegram, WhatsApp and Discord on your device and keeps the link address in memory while you decide whether to open the messenger. System app links and unknown URL schemes are not intercepted by this feature. It does not record these links in a history or send them to the developer. Confirmation is off by default, and you can turn it on or off at any time in MiniShield's settings. Some Safari and iOS redirects cannot be intercepted by the extension.

### 3. Where information is stored

Preferences, exclusions and installed rules are stored locally in an App Group container shared by the App and its extensions. Automatic update scheduling and rating-prompt records are stored in local app preferences. MiniShield does not require a cloud account to provide its core functions. The current version does not synchronize this information through a developer-operated server.

Information used to recognize page elements is handled in the Safari page context. The App does not maintain a centralized browsing history or a record of every page viewed.

If device backup is enabled, certain locally stored information may be included in a backup according to your operating-system settings and the terms of your chosen service. MiniShield does not manage those backups.

### 4. Purposes of processing

Information stored on your device is used to provide the features you choose: blocking requests, handling page elements, removing recognized tracking parameters from links, confirming supported links that may open messengers, managing exclusions, updating rules and restoring previous versions.

MiniShield does not include advertising analytics SDKs, create a browsing profile for the developer, sell browsing history or use website information for personalized advertising.

### 5. Cookie notices and actions on webpages

MiniShield analyzes supported cookie notices on the device, using page text, interface structure and other local signals. MiniShield may apply Safari network rules that prevent certain known cookie-notice scripts from loading. If a notice appears, the extension first tries to hide it safely. **If hiding succeeds, it does not perform an automatic cookie-rejection action for that notice**: only the interface visibility changes.

If the notice remains visible, supported situations and enabled settings may permit MiniShield to attempt rejection of optional cookies and verify the result. This does not guarantee that the website recorded the user's choice. Hiding a notice does not, by itself, establish cookie rejection or that tracking has stopped.

MiniShield is not a VPN, proxy or anonymity service. It works within Safari and does not filter traffic from other applications.

### 6. Permissions, network connections and third parties

To provide on-page features, the Safari Web Extension requests access to websites you authorize, communicates with the containing App, and uses current-tab functionality. Safari controls these permissions, including access in private browsing.

When checking for and downloading rule updates, MiniShield establishes HTTPS connections to external file-hosting services, including GitHub services. Those services may receive ordinary connection information, such as IP address, request time and technical HTTP connection data, under their own terms and privacy practices. Update requests do not include browsing history, webpage text or your cookie-consent decisions.

Automatic filter update checks are enabled by default and may occur when the App is in use or when iOS permits background refresh. Automatic checks apply to the downloadable filter lists available in your version of MiniShield. You can disable automatic checks in the Filters tab and continue to check for updates manually. The timing of background checks is controlled in part by iOS.

Versions that offer optional CNAME protection use selected domain aliases from the AdGuard CNAME Trackers list to block certain tracking-related image and ping requests in Strict mode. This protection is off by default. If you enable it, MiniShield obtains signed filter data from its designated GitHub-hosted update source, not by sending browsing activity to AdGuard. The list is applied locally by Safari. Automatic checks for this list occur only while CNAME protection and automatic updates are enabled.

MiniShield may request an App Store rating prompt through Apple's StoreKit framework. Eligibility is determined locally from app visit and prompt history, independently of browsing activity and filtering results. Apple controls whether the prompt is displayed and handles any rating or review you choose to submit under its own privacy practices. MiniShield does not receive your rating or review through this framework.

If you choose to open another app, iOS, that app and its service may handle the link under their own privacy practices. MiniShield does not control that processing or filter traffic from other apps.

App installation and updates, Safari operation and device backups may also involve independent processing by the operating-system provider, app marketplace or a service of your choosing. This Policy does not govern those independent services.

### 7. Retention, choices and deletion

You can change protection modes, turn features off, manage website exclusions, disable automatic filter updates in the Filters tab and disable Safari extensions through Safari settings. You can also manage in-app ratings and reviews through your device's App Store settings. Local rule versions and recovery snapshots remain until replaced or removed through App functionality. Where CNAME protection is available, you can disable it without deleting the installed list, or use the available restore or removal action in Filters. Limited version and integrity information may remain locally after removal to prevent unintended installation of older or previously removed updates.

Removing the App from your device will generally remove its local app data as managed by iOS. Device backups and data held by independent services may remain and must be managed through those services or the relevant device settings.

Because the developer does not receive a record of the websites you visit or the content of those pages, the developer does not maintain a remote copy of that information to export or delete on request.

### 8. Information security and limitations

MiniShield aims to limit information handling to what is necessary for its features. Information is stored within the device's operating-system environment. Protection-list updates, including cookie-notice blocking rules and domain lists, are downloaded from designated sources. Before applying updates, the App verifies their digital signatures, integrity, and rule format. An update that fails validation is not applied. You can also restore a previously saved version of the lists when needed.

Optional CNAME filtering may interfere with some website resources. A site-compatibility exclusion disables this additional filtering and native CSS hiding on the selected site and its subdomains, without disabling other protection that you have enabled.

No mechanism can provide absolute protection from all ads or tracking technologies. We recommend keeping your device and operating system updated and using available security features such as a device passcode.

### 9. Changes to this Policy

We may update this Policy if MiniShield's features, information practices or applicable requirements change. The current version will be available at the official public link listed in the App and on its app-store listing. Where required by applicable law or platform rules, appropriate notice will be provided about material changes.

### 10. Contact

For questions about this Policy, data handling or privacy-related requests, contact the MiniShield developer:

**Private inquiries:** [privacy_policy.ios@proton.me](mailto:privacy_policy.ios@proton.me)  
**Technical support:** [GitHub Issues](https://github.com/veronikakudlai/minishield-public/issues). Issues are public; do not post personal information, your browsing history, or cookie details there.
