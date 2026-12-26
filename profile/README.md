# YumeYucca

We maintain [**YumeBox**](https://github.com/YumeYucca/YumeBox), an open-source proxy client for Android, Windows, macOS and Linux. We also build tools for distributing proxy cores, customizing the Android app and using Lucide icons in Compose Multiplatform.

**[Download YumeBox](https://yumebox.yumeyuka.moe/en/download)** · [Documentation](https://yumebox.yumeyuka.moe/en/introduction) · [Release notes](https://github.com/YumeYucca/YumeBox/releases)

## Using YumeBox

Import a subscription URL or a local profile to get started. You can compare proxy latency and inspect individual connections to see which routing rule matched a request and which proxies handled it.

On Android, you can switch between Mihomo, Concord, clash-rs and meow-rs. You can also keep local routing rules separate from your subscription with [overrides](https://yumebox.yumeyuka.moe/en/override/overview). For example, if you route a specific domain directly, that rule stays in place when you refresh the subscription.

## Other projects

| Repository | Purpose |
| --- | --- |
| [Kernel-Builder](https://github.com/YumeYucca/Kernel-Builder) | Builds, verifies and publishes the proxy cores available in YumeBox for Android. |
| [YumeBox-IconKit](https://github.com/YumeYucca/YumeBox-IconKit) | Lets you design a custom YumeBox icon in the browser and package it as an Android APK with GitHub Actions. |
| [Lucide Compose](https://github.com/YumeYucca/lucide-compose) | Provides Kotlin bindings for Lucide icons in Compose Multiplatform apps. |
| [libjavet](https://github.com/YumeYucca/libjavet) | Packages the JavaScript runtime that YumeBox downloads on demand for Sub-Store extensions. |

## Contributing

To [report a YumeBox bug](https://github.com/YumeYucca/YumeBox/issues), include your operating system, app version and steps to reproduce the problem. Remove subscription URLs, credentials and other private details from logs and screenshots before posting.

For code contributions, read the [YumeBox contribution guidelines](https://github.com/YumeYucca/YumeBox/blob/Moe/CONTRIBUTING.md) before opening a pull request. For other projects, open an issue or pull request in the corresponding repository.
