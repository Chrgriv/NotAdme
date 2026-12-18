# NotAdMe Privacy Policy

**Last updated:** December 18, 2026

**NotAdMe** is a minimalist, privacy-first browser extension designed to block ads, trackers, video ads, popups, and betting/gambling banners. **We do not collect, store, transmit, or sell any personal data or browsing history.**

## 1. Data Collection
NotAdMe collects **zero** user data. It does not track your browsing history, IP address, clicks, or usage analytics, and it makes **no** network requests to external servers.

## 2. Local Storage
Your settings (protection on/off toggle, Custom Block Domains, Allowlist, and local blocked-request counters) are stored strictly on your device via `chrome.storage.local` and never leave your browser.

## 3. Permissions Used
- **`declarativeNetRequest` & `<all_urls>`**: Required to block third-party ad, video ad, tracker, and betting/gambling requests locally using Manifest V3 rules.
- **`storage`**: Stores your custom blocklist, allowlist, and toggle state locally.
- **`tabs`**: Detects the active tab's domain when you click "Allow This Site" and updates the toolbar badge counter.

## 4. Third Parties & Remote Code
NotAdMe does not share data with third parties and never loads remote code. All rulesets and scripts are bundled inside the extension package.
