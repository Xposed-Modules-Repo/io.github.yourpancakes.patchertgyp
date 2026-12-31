# TelegramPatcher

An Xposed module for Telegram (libxposed API 102). Configure it in **Telegram → Settings → Help → Telegram Enhancement Module**.

[Download the latest signed APK](https://github.com/Xposed-Modules-Repo/io.github.yourpancakes.patchertgyp/releases/latest)

**Tested with:** Telegram 13.1.1, 13.2.2, 13.4.4 and 13.5.0 on a Pixel 10 Pro running Android 17. On Telegram 13.5.0, all 21 hooks resolved with both an empty and a populated cache (zero DEX scans on warm start). The settings entry, Hide Stories, and Hide Phone were also checked on a device.

## Features

- **Privacy:** hide read receipts, typing, online status, story views, phone number (local only) and screenshot notifications.
- **Messages:** anti-delete, expiring-media controls (photos, videos and round videos), silent sends and `; ID` suffixes on outgoing private text messages.
- **Media:** disable `FLAG_SECURE`, save protected stories, play ordinary direct-chat voice notes as audio, resend restricted channel content as your own message, and add Save to Gallery to the secret media viewer (Android 10+; local file or decoded photo required).
- **Interface:** hide stories bar, show exact counts and local Premium appearance (no paid subscription).
- **Network:** download concurrency, filter/suppress sponsored Telegram requests and responses, and hide promo dialogs.
- **Translation:** keyless Google Translate, batched requests and Telegram fallback. Text is sent to Google.
- **Controls:** individual toggles, logging switch and signature/`DexFinder` pure-Kotlin bytecode hook resolution.

## Screenshots

![Telegram Help menu](docs/screenshots/01-help-menu.jpg)
![Module settings](docs/screenshots/02-module-settings.jpg)
