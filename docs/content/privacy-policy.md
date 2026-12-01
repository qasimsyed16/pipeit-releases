# Privacy Policy

**Last updated:** December 7, 2026

This privacy policy describes how PipeIt ("the app") handles information. PipeIt is developed and maintained by an independent developer, not a company.

## Summary

No account is required to use PipeIt, and the app never collects or transmits the links you paste or share, video or audio titles, clipboard contents, or downloaded files. PipeIt does not include any advertising SDKs and disables Google Advertising ID (AD_ID) collection. To keep the app stable and fix broken site extractors quickly, PipeIt uses Google Firebase Crashlytics and Firebase Analytics solely for anonymous crash reports and aggregate app usage statistics.

## What PipeIt does on your device

- Media you choose to download is saved locally to your device's shared storage (Movies/PipeIt for videos and Music/PipeIt for audio-only downloads) and is never uploaded anywhere by the app.
- When you tap the download pipe in the app, PipeIt reads your device's clipboard on-device solely to check for a valid media link. Clipboard text is never sent to the developer or any third party.
- A local record of your downloads (title, thumbnail URL, duration, file size, file location, and download date) and your app preferences (download type, quality, and theme) are kept on your device. Specific URLs, media IDs, and titles are never sent in analytics or crash reports, and your local history is deleted if you clear the app's data or uninstall it.
- Your device's own backup system (such as Android's built-in backup) may include this locally-stored app data as part of its standard backups, the same as it does for other apps on your device. PipeIt does not control or initiate this — it's a general Android feature, not something PipeIt actively sends anywhere.

## Network connections the app makes

PipeIt connects to the internet for four purposes only:

1. **Fetching media you request.** When you paste or share a link, the app contacts the site the video or audio is hosted on to retrieve metadata, thumbnails, and media streams, the same way opening that link in a browser would. This involves standard HTTP requests to that site (which, like any web request, include your device's IP address and standard client headers). PipeIt does not add any tracking identifiers, analytics, or advertising identifiers to these requests.
2. **Checking for app updates.** PipeIt periodically checks a public GitHub repository ([pipeit-releases](https://github.com/qasimsyed16/pipeit-releases)) for newer versions. If an update is found, it is downloaded in the background and verified against a SHA-256 checksum before you're prompted to install it.
3. **Updating the extraction engine.** PipeIt periodically checks the official [yt-dlp](https://github.com/yt-dlp/yt-dlp) GitHub releases in the background (at most once per day after a download completes) to keep its on-device extractor compatible with supported sites.
4. **Anonymous crash diagnostics and app analytics.** PipeIt uses Google Firebase Crashlytics and Google Analytics for Firebase ([Google Privacy Policy](https://policies.google.com/privacy)) to receive de-identified crash stack traces, scrubbed non-fatal download error categories (with URLs, media IDs, and local file paths stripped on-device before transmission), basic device and OS metadata, app installation instance identifiers, and aggregate interaction events (such as screen views, general platform name like YouTube or Instagram, selected quality or audio mode, and download completion or failure stage). If your device is offline, Firebase stores these events locally in the app's private storage and sends them when connectivity returns.

No data is sold, rented, or shared with advertisers.

## Permissions

PipeIt requests the following device permissions, each used only for its stated purpose:

- **Internet access** — to download videos or audio, check for app and extractor updates, and send anonymous crash and usage diagnostics.
- **Foreground service / data sync** — to keep an active download or update running reliably, shown to you as a visible, ongoing notification while it's in progress.
- **Post notifications** — to show you download and update progress, cancellation controls, and completion alerts.
- **Install unknown apps** — requested only when installing an app update you've approved; used solely for that purpose.
- **Storage (legacy)** — on older Android versions (9 and below), used to save downloaded media to shared storage. Not requested on newer Android versions, which use Android's scoped MediaStore storage instead.

## Third-party content

PipeIt is a tool for downloading videos and audio from links you provide. It does not host, index, or promote any content. Media is retrieved directly from the source site at your request. You are responsible for ensuring you have the right to download and use any content you access through the app, and for complying with the terms of service of the sites you download from.

## Advertising and analytics

PipeIt does not include any advertising software and explicitly removes and disables Google's Advertising ID (AD_ID) permission. For stability and product improvement, PipeIt uses Firebase Crashlytics and Firebase Analytics to collect anonymous crash diagnostics and aggregate feature usage (never the links or titles of media you download). If advertising is ever introduced in a future version, this policy will be updated first, and the change will be noted in the app's release notes.

## Children's privacy

PipeIt is not directed at children under 13 and does not knowingly collect personal information from anyone, including children.

## Changes to this policy

If this policy changes — for example, if advertising is added in the future — this page will be updated, and the "Last updated" date above will reflect the change.

## Contact

Questions about this policy can be raised via [GitHub Issues](https://github.com/qasimsyed16/pipeit-releases/issues) or by contacting the developer directly.
