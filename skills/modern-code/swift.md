# Swift

- **Covers:** Swift 5.5 to 6.4, iOS 15 to 27
- **Declared version:** Swift rows follow the compiler: the `swift-tools-version` line of
  `Package.swift`, or the Xcode version an Xcode project's CI pins, otherwise
  `swift --version`. `swiftLanguageModes` and `SWIFT_VERSION` set the language mode, not the
  compiler, and gate only entries marked with a mode. A flag named beside the mode enables
  the entry without it, through `.enableUpcomingFeature` or `SWIFT_UPCOMING_FEATURE_*`. iOS
  rows and entries marked with an iOS version follow the deployment target in `platforms:`
  or `IPHONEOS_DEPLOYMENT_TARGET`. For macOS subtract 3 up to iOS 18. From 26 both match.
- **Release notes:** `https://www.swift.org/blog/swift-X.Y-released/`, and
  `https://developer.apple.com/documentation/updates/swiftui` for iOS
- **Format:** `swift format -i` when there is a `.swift-format`, SwiftFormat (a different
  tool) when there is a `.swiftformat`, otherwise the surrounding style
- **Modernize:** none for most forms. Compiler deprecation warnings name the replacement.
  `swiftformat --lint --swift-version X.Y --rules swiftTestingTestCaseNames,redundantSwiftTestingSuite`
  on the test directories reports older Swift Testing forms, whichever tool formats the
  project (SwiftFormat 0.60, names from Swift 6.2). Without `--lint` it rewrites them.
  `swift build -Xswiftc -enable-upcoming-feature -Xswiftc ExistentialAny:migrate` reports
  missing `any` (from 6.2). `swift package migrate` rewrites the whole target and its
  manifest, so run it only when asked.

| Since | Prefer |
| --- | --- |
| 5.5 | `async`/`await`, `async let`, `withThrowingTaskGroup`, `actor`, `@MainActor`, `AsyncStream`, `withCheckedThrowingContinuation`, synthesized `Codable` for enums with associated values |
| 5.6 | `any P`, `#unavailable` |
| 5.7 | `if let x`, `some P` parameters, `some Collection<Int>`, `any Collection<Int>` and `#/regex/#` (iOS 16), `/regex/` (iOS 16, and mode 6 or `BareSlashRegexLiterals`) |
| 5.8 | implicit `self` after `guard let self` |
| 5.9 | `if` and `switch` expressions, `package` access, `AsyncStream.makeStream(of:)`, `#Preview`, `withDiscardingTaskGroup` (iOS 17) |
| 5.10 | `@main` over `@UIApplicationMain`, protocols nested in types |
| 6.0 | `count(where:)`, `sending`, `internal import`, `for x in repeat each`, `swiftLanguageModes`, `import Testing`, `@Test(arguments:)`, `#expect`, `#require`, `@Entry`, `Mutex` and `Atomic` (iOS 18) |
| 6.1 | trailing commas in parameter and argument lists, `nonisolated` on types and extensions, `withTaskGroup` without `of:`, the error `#expect(throws:)` returns, `TestScoping` |
| 6.2 | `@concurrent`, `nonisolated(nonsending)`, `.defaultIsolation(MainActor.self)`, `@MainActor P` conformances, `Span`, `.treatAllWarnings(as:)`, ``@Test func `name with spaces`()``, `isolated deinit` (iOS 18.4), `Task.immediate`, `Observations`, `[3 of Int]`, and `ForEach` over `enumerated()` (iOS 26) |
| 6.3 | `weak let`, `Module::name`, `@c` over `@_cdecl`, `Test.cancel()` |
| 6.4 | `some P?`, `await` in `defer`, `await Result { }`, memberwise `init` that leaves out initialized `private` properties, `withTaskCancellationShield` and `withContinuation(of:)` (iOS 27) |
| iOS 15 | `formatted()` and `FormatStyle`, `Date(_:strategy:)`, `String(localized:)`, `URLSession.data(for:)`, `.task`, `foregroundStyle`, `tint`, `\.dismiss`, `confirmationDialog`, `overlay { }` and `background { }` |
| iOS 16 | `Task.sleep(for:)`, `Duration`, `ContinuousClock`, `replacing(_:with:)`, `Regex`, `URL.documentsDirectory`, `appending(path:)`, `NavigationStack`, `navigationDestination(for:)`, `scrollIndicators`, `onGeometryChange` |
| iOS 17 | `@Observable`, `@Bindable`, `@Environment(Model.self)`, `#Predicate`, `onChange(of:)` with zero or two closure parameters, `containerRelativeFrame`, `sensoryFeedback`, `ContentUnavailableView` |
| iOS 18 | `Tab`, `ScrollPosition`, `toolbarVisibility` |
| iOS 26 | `WebView`, `NotificationCenter.MainActorMessage`, `Text` interpolation over `Text` `+` |

## Best practice

- Value types, actors, `Mutex`, or `sending` over `@unchecked Sendable` and
  `nonisolated(unsafe)`, which compile with the race still in place.
- `@concurrent` for work that must leave the caller's actor. A plain `nonisolated` async
  function leaves it, unless `NonisolatedNonsendingByDefault` is enabled.
- The target's default isolation first, then annotations. Under `defaultIsolation` or
  `SWIFT_DEFAULT_ACTOR_ISOLATION` set to `MainActor`, omit `@MainActor` and mark types used
  off it `nonisolated`, `Codable` models included. Otherwise mark `@Observable` UI models
  `@MainActor`.
- `@State` for an `@Observable` model the view owns, over `@StateObject`, `@ObservedObject`,
  and `@Published`.
- `await`, `.task`, or a task group over `DispatchQueue`, `MainActor.run`, and `Task { }` in
  a loop, which loses cancellation and errors.
- Plain `throws` over `throws(E)`, except for errors handled exhaustively within the package
  or passed through by generic code.
- Swift Testing over XCTest, except for UI and performance tests. No package dependency, no
  `test` prefix, `@Suite` only for a name or traits, and `init`/`deinit` over
  `setUp`/`tearDown`.
- `clipShape(.rect(cornerRadius:))` over `cornerRadius`, and `topBarLeading` over
  `navigationBarLeading`. Many replaced SwiftUI forms compile without a warning.
