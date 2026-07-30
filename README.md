# Trusted Shops iOS SDK

SwiftUI SDK for displaying Trusted Shops trust widgets and handling buyer protection checkout.

![Platform](https://img.shields.io/badge/platform-iOS-blue)
![iOS](https://img.shields.io/badge/iOS-17%2B-blue)
![Swift](https://img.shields.io/badge/Swift-6.2-orange)

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Trustbadge](#trustbadge)
- [Checkout Integration](#checkout-integration)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [License](#license)

## Requirements

- iOS 17+
- Xcode with Swift 6.2 toolchain
- Swift Package Manager
- SwiftUI

## Installation

### Swift Package Manager

In Xcode, go to **File > Add Package Dependencies** and enter:

```
https://github.com/trustedshops-public/ios-sdk
```

Or add it directly to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/trustedshops-public/ios-sdk", from: "1.1.0")
]
```

Then add `"trustedshops_ios_sdk"` to your target's dependencies:

```swift
.target(
    name: "YourApp",
    dependencies: ["trustedshops_ios_sdk"]
)
```

## Quick Start

### 1. Initialize the SDK

Call `start(configs:)` once at app launch, for example in your `App.init()`:

```swift
import trustedshops_ios_sdk

@main
struct MyApp: App {
    init() {
        TrustedShopsSDK.start(
            configs: TrustedShopsConfigs(
                defaultMarket: .DEU,
                integrationIds: [.DEU: "your-integration-id"]
            )
        )
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

### 2. Display the Trustbadge

Place a `TrustbadgeView` in any SwiftUI view:

```swift
import trustedshops_ios_sdk

struct ContentView: View {
    var body: some View {
        TrustbadgeView(type: .horizontal)
    }
}
```

## Trustbadge

### Display Types

The Trustbadge supports two layouts:

```swift
// Compact horizontal banner
TrustbadgeView(type: .horizontal)

// Larger card layout with more detail
TrustbadgeView(type: .card)
```

### Customization

`TrustbadgeView` supports standard SwiftUI modifiers for layout customization:

```swift
TrustbadgeView(type: .horizontal)
    .padding(16)
    .frame(maxWidth: .infinity)
```

## Checkout Integration

### OrderData

Construct an `OrderData` value with the order details. Only `shopOrderId` is required; every other field is optional:

```swift
import trustedshops_ios_sdk

let orderData = OrderData(
    email: "buyer@example.com",
    shopOrderId: "ORDER-123",
    amount: 59.99,
    currency: .EUR,
    paymentType: "CREDIT_CARD",
    estimatedDeliveryDate: "2026-04-01",
    products: [
        Product(name: "Wireless Headphones", sku: "WH-001")
    ]
)
```

### Initiate Checkout

Call `initiateCheckout` to start the buyer protection flow. The SDK must be initialized first. This is an `async` method that must be called from an async context:

```swift
await TrustedShopsSDK.initiateCheckout(orderData: orderData)
```

Example in a button action:

```swift
Button("Secure Purchase") {
    Task {
        await TrustedShopsSDK.initiateCheckout(orderData: orderData)
    }
}
```

> **Note:** checkout relies on the shop's Trustbadge data being loaded first. Make sure a `TrustbadgeView` has been shown (or otherwise given the SDK a chance to load) before calling `initiateCheckout`.

### Supported Currencies

`CHF`, `EUR`, `GBP`, `PLN`, `NOK`, `SEK`, `DKK`, `RON`, `CZK`

## Configuration

All configuration is passed to `start(configs:)` via a `TrustedShopsConfigs` value.

### Multi-Market (Locale-Aware)

For apps operating in multiple markets, provide an `integrationIds` map keyed by `TargetMarket`. The SDK automatically resolves the correct integration ID based on the device's region:

```swift
TrustedShopsSDK.start(
    configs: TrustedShopsConfigs(
        defaultMarket: .DEU,
        integrationIds: [
            .DEU: "integration-id-de",
            .AUT: "integration-id-at",
            .GBR: "integration-id-gb",
        ]
    )
)
```

The resolution order is:
1. Exact match for the device's region (e.g. `DE` → `.DEU`)
2. `.EUO` fallback (if present in the map)
3. `defaultMarket`, otherwise the first entry in the map

To manually switch the active market at runtime (instance method — call via `getInstance()`):

```swift
// Override to a specific market
TrustedShopsSDK.getInstance().setTargetMarket(.AUT)

// Revert to automatic system locale resolution
TrustedShopsSDK.getInstance().setTargetMarket(nil)
```

### Environment

Select the server environment the SDK sends its requests to. Defaults to `.production`:

```swift
TrustedShopsSDK.start(
    configs: TrustedShopsConfigs(
        integrationIds: [.DEU: "your-integration-id"],
        environment: .qa
    )
)
```

| Environment | Description |
|---|---|
| `.production` | Live production environment (default) |
| `.qa` | QA environment, for testing an integration before going live |

### Logging

Enable SDK logging for debugging:

```swift
TrustedShopsSDK.start(
    configs: TrustedShopsConfigs(
        integrationIds: [.DEU: "your-integration-id"],
        logging: SDKLoggingConfig(
            isEnabled: true,
            level: .debug
        )
    )
)
```

| Property | Type | Default | Description |
|---|---|---|---|
| `isEnabled` | `Bool` | `false` | Enable/disable logging |
| `level` | `SDKLogLevel` | `.error` | Minimum log level |
| `includeOSLog` | `Bool` | `true` | Bridge to Apple's unified logging |
| `redactSensitiveData` | `Bool` | `true` | Redact PII in logs |
| `customHandler` | `SDKLogHandler?` | `nil` | Custom log handler |

**Log levels:** `.off`, `.error`, `.warning`, `.info`, `.debug`, `.trace`

## API Reference

| Symbol | Type | Description |
|---|---|---|
| `TrustedShopsSDK.start(configs:)` | Function | Initialize the SDK (call once) |
| `TrustedShopsSDK.getInstance()` | Function | The SDK singleton (after `start`) |
| `TrustedShopsSDK.initiateCheckout(orderData:)` | Async function | Start buyer protection checkout |
| `TrustedShopsSDK.getInstance().setTargetMarket(_:)` | Function | Override active market (multi-market only); pass `nil` to revert |
| `TrustbadgeView` | SwiftUI View | Displays the Trustbadge widget |
| `TrustbadgeType` | Enum | `.horizontal`, `.card` |
| `TrustedShopsConfigs` | Struct | SDK initialization configuration |
| `TrustedShopsEnvironment` | Enum | `.production`, `.qa` |
| `TargetMarket` | Enum | Supported markets (`.DEU`, `.AUT`, `.GBR`, etc.) |
| `OrderData` | Struct | Order information for checkout |
| `Product` | Struct | Product in an order |
| `Currency` | Enum | Supported currencies |
| `SDKLoggingConfig` | Struct | Logging configuration |
| `SDKLogLevel` | Enum | Log levels (`.off` through `.trace`) |

## License

The Trusted Shops iOS SDK is proprietary and closed source. See the
[LICENSE](LICENSE) file for details.
