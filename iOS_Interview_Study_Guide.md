# R - iOS | Interview Study Guide

15 practical questions • concise interview answers • Swift examples • key follow-up points

## 1. ARC and retain cycles

Interview answer: ARC tracks strong references to class instances and deinitializes an instance when its strong-reference count reaches zero. Value types do not use reference counting in the same way.

- Strong references keep objects alive; weak references do not and become nil automatically; unowned references do not retain and must never outlive their target.
- Cycles commonly occur between delegates, parent/child objects, stored closures capturing self, and timers/subscriptions. Use weak delegates, capture lists, cancellation, and Instruments Leaks/Memory Graph.
### Swift example

```swift
class Screen {
    var onDone: (() -> Void)?
    func setup() { onDone = { [weak self] in self?.finish() } }
    func finish() {}
}
```

## 2. Decode a JSON users array

Interview answer: Use Codable and JSONDecoder to map the top-level users key to strongly typed models. Handle malformed input using throws.

- Expected payload: {"users":[{"name":"Ana","email":"a@example.com"}]}
- Validate or normalize email separately if business rules require it.
### Swift example

```swift
struct User: Decodable { let name: String; let email: String }
struct UsersResponse: Decodable { let users: [User] }
func parseUsers(_ data: Data) throws -> [User] {
    try JSONDecoder().decode(UsersResponse.self, from: data).users
}
```

## 3. MVVM-C versus MVC

Interview answer: MVVM-C separates presentation (View), UI state/logic (ViewModel), and navigation (Coordinator). The Model represents domain data and rules.

- ViewController binds UI to ViewModel; Coordinator creates screens, owns navigation flow and handles deep links.
- Compared with massive MVC controllers, this improves testability, modularity, reuse and navigation consistency, at the cost of more types and coordination.
- Avoid making ViewModels depend directly on UIKit navigation APIs.
### SwiftUI MVVM-C example

```swift
import SwiftUI
@MainActor final class LoginViewModel: ObservableObject {
    @Published var username = ""
    var onLogin: (() -> Void)?
    func login() { onLogin?() }
}
struct LoginView: View {
    @StateObject var model: LoginViewModel
    var body: some View {
        VStack {
            TextField("Username", text: $model.username)
            Button("Continue") { model.login() }
        }
    }
}
// Coordinator wires onLogin to a NavigationStack route.
```

## 4. Record audio using AVFoundation

Interview answer: Request microphone permission, configure AVAudioSession, create an AVAudioRecorder with a writable file URL and encoding settings, prepare, record, then stop.

- Add NSMicrophoneUsageDescription to Info.plist and handle denial.
- Choose a .m4a URL in Documents or Caches; set category .playAndRecord (and mode/options if needed); activate session.
- Handle interruptions, route changes, errors, background recording requirements and session deactivation.
### Swift example

```swift
import AVFoundation
// After microphone permission is granted:
let session = AVAudioSession.sharedInstance()
try session.setCategory(.playAndRecord, mode: .default)
try session.setActive(true)
let url = FileManager.default.urls(for: .documentDirectory,
    in: .userDomainMask)[0].appendingPathComponent("memo.m4a")
let settings: [String: Any] = [
    AVFormatIDKey: Int(kAudioFormatMPEG4AAC),
    AVSampleRateKey: 44_100, AVNumberOfChannelsKey: 1,
    AVEncoderAudioQualityKey: AVAudioQuality.high.rawValue
]
let recorder = try AVAudioRecorder(url: url, settings: settings)
recorder.prepareToRecord(); recorder.record()
// Retain recorder as a property; later call recorder.stop().
```

## 5. Concurrent API calls with Swift Concurrency

Interview answer: async let starts two independent requests concurrently; awaiting both produces a combined typed result. Errors propagate and cancellation should be respected.

- Use async let when both requests are known up front; use a task group for dynamic collections.
- Do not block the main actor with expensive parsing or CPU work.
### Swift example

```swift
struct Profile: Decodable { let name: String }
struct Settings: Decodable { let theme: String }
struct Dashboard { let profile: Profile; let settings: Settings }
func loadDashboard() async throws -> Dashboard {
    async let profile = fetch(Profile.self, from: URL(string: "https://api.example.com/profile")!)
    async let settings = fetch(Settings.self, from: URL(string: "https://api.example.com/settings")!)
    return try await Dashboard(profile: profile, settings: settings)
}
func fetch<T: Decodable>(_ type: T.Type, from url: URL) async throws -> T {
    let (data, response) = try await URLSession.shared.data(from: url)
    guard (response as? HTTPURLResponse)?.statusCode == 200 else {
        throw URLError(.badServerResponse)
    }
    return try JSONDecoder().decode(T.self, from: data)
}
```

### SwiftUI usage example

```swift
@MainActor final class DashboardModel: ObservableObject {
    @Published private(set) var dashboard: Dashboard?
    @Published private(set) var errorMessage: String?
    func refresh() async {
        do { dashboard = try await loadDashboard() }
        catch { errorMessage = error.localizedDescription }
    }
}
struct DashboardView: View {
    @StateObject private var model = DashboardModel()
    var body: some View {
        Group {
            if let data = model.dashboard { Text(data.profile.name) }
            else { ProgressView() }
        }
        .task { await model.refresh() }
    }
}
```

## 6. TLS/SSL pinning

Interview answer: Pinning adds a restriction to normal TLS certificate validation: the server must also match an expected certificate or public key. It can reduce exposure to compromised or unwanted trust anchors.

- Prefer ATS and system trust validation first. Never accept an invalid certificate merely because its hash matches.
- Implement URLSessionDelegate challenge handling for serverTrust, evaluate SecTrust, then compare a bundled certificate/public-key pin; cancel on mismatch.
- Plan backup pins, certificate rotation, expiry, monitoring and recovery. Pinning can break networking after legitimate certificate changes.
### Swift example

```swift
// Conceptual delegate flow (not a complete production implementation):
// 1. Receive URLAuthenticationChallenge for serverTrust.
// 2. Evaluate SecTrust with host-specific SSL policy.
// 3. Extract verified leaf/intermediate public key.
// 4. Compare SHA-256 SPKI digest with configured primary/backup pins.
// 5. On match use credential; otherwise cancel challenge.
// Do not bypass default trust evaluation.
```

## 7. Debug a navigation crash

Interview answer: Reproduce with consistent steps, read the exception and symbolic stack trace, and identify the first application frame.

- Add an Exception Breakpoint and symbolic breakpoints; inspect call stack, variables and thread state in Xcode Debug Navigator/LLDB.
- Check force unwraps, invalid index paths, deallocated delegates, storyboard identifiers, lifecycle assumptions and off-main-thread UI updates.
- Use Address Sanitizer for memory corruption, Thread Sanitizer for races, Zombies for messaging deallocated objects, and Memory Graph for leaks.
- Write a regression UI/unit test after the fix.
## 8. XCTest discount calculation

Interview answer: Keep the calculation pure and verify normal, boundary and invalid inputs. Decide how invalid percentages are handled explicitly.

- Example contract: percent is clamped to 0...100; negative prices are rejected.
### Swift example

```swift
enum PricingError: Error { case negativePrice }
func discountedPrice(_ price: Decimal, percent: Int) throws -> Decimal {
    guard price >= 0 else { throw PricingError.negativePrice }
    let rate = Decimal(min(100, max(0, percent))) / 100
    return price * (1 - rate)
}
import XCTest
final class PricingTests: XCTestCase {
    func testTwentyPercentDiscount() throws {
        XCTAssertEqual(try discountedPrice(100, percent: 20), 80)
    }
    func testClampsPercent() throws {
        XCTAssertEqual(try discountedPrice(100, percent: 120), 0)
    }
    func testRejectsNegativePrice() {
        XCTAssertThrowsError(try discountedPrice(-1, percent: 10))
    }
}
```

## 9. Improve iOS performance

Interview answer: Measure before optimizing, using Instruments Time Profiler, Allocations, Leaks, Network and Core Animation tools.

- Slow scrolling: reuse cells, prefetch data, downsample images, cache decoded thumbnails and avoid layout work in cellForRow.
- Main-thread hangs: move JSON parsing, disk access and image processing off the main actor; update UI on MainActor.
- Memory growth: remove retain cycles, bound caches and cancel unused tasks; monitor memory pressure.
- Slow launch/network: lazy-load nonessential work, batch requests, use pagination, caching and appropriate compression.
## 10. Swift Package Manager

Interview answer: SPM is Apple’s integrated dependency/build system. It supports versioned packages, reproducible resolution, targets and test targets.

- In Xcode choose File > Add Package Dependencies, paste the package repository URL, choose a version rule, select the target, then import the module.
- Commit Package.resolved for application projects; review licenses, transitive dependencies and package updates.
- Use local packages to modularize app features and shared code.
## 11. Protocol-oriented programming

Interview answer: POP models capabilities with protocols and composes behavior via conformances and protocol extensions rather than deep inheritance.

- Structs, enums and classes can conform; value semantics reduce shared mutable state.
- Protocol extensions provide defaults, while dependency injection through protocols makes testing easier.
- Use classes when identity, shared state or Objective-C interoperability is needed.
### Swift example

```swift
protocol DisplayNameProviding { var displayName: String { get } }
extension DisplayNameProviding {
    func greeting() -> String { "Hello, \(displayName)" }
}
struct Customer: DisplayNameProviding { let displayName: String }
print(Customer(displayName: "Ana").greeting())
```

## 12. Reusable UIView profile component

Interview answer: Create a self-contained UIView that exposes a configuration model and uses stack views/Auto Layout. Avoid embedding screen-specific navigation logic.

- Support image, name, subtitle and optional metadata; use a layout enum (.compact/.expanded).
- Expose configure(with:), Dynamic Type, VoiceOver labels, placeholders and asynchronous image cancellation/reuse.
- Keep layout constraints internally owned; allow color/font overrides through configuration.
### Swift example

```swift
import UIKit
struct ProfileConfig {
    let name: String; let subtitle: String
    let expanded: Bool
}
final class ProfileView: UIView {
    private let nameLabel = UILabel()
    private let subtitleLabel = UILabel()
    private lazy var stack = UIStackView(arrangedSubviews: [nameLabel, subtitleLabel])
    override init(frame: CGRect) {
        super.init(frame: frame)
        stack.axis = .vertical; stack.spacing = 6
        addSubview(stack); stack.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            stack.leadingAnchor.constraint(equalTo: leadingAnchor, constant: 16),
            stack.trailingAnchor.constraint(equalTo: trailingAnchor, constant: -16),
            stack.topAnchor.constraint(equalTo: topAnchor, constant: 12),
            stack.bottomAnchor.constraint(equalTo: bottomAnchor, constant: -12)
        ])
        nameLabel.font = .preferredFont(forTextStyle: .headline)
        subtitleLabel.font = .preferredFont(forTextStyle: .subheadline)
        nameLabel.adjustsFontForContentSizeCategory = true
        subtitleLabel.adjustsFontForContentSizeCategory = true
    }
    required init?(coder: NSCoder) { fatalError("Use init(frame:)") }
    func configure(with model: ProfileConfig) {
        nameLabel.text = model.name; subtitleLabel.text = model.subtitle
        stack.spacing = model.expanded ? 12 : 6
    }
}
```

### SwiftUI alternative

```swift
struct ProfileCard: View {
    let name: String
    let subtitle: String
    var compact = false
    var body: some View {
        VStack(alignment: .leading, spacing: compact ? 4 : 12) {
            Text(name).font(.headline)
            Text(subtitle).font(.subheadline).foregroundStyle(.secondary)
        }
        .padding()
        .frame(maxWidth: .infinity, alignment: .leading)
        .background(.thinMaterial, in: RoundedRectangle(cornerRadius: 12))
        .accessibilityElement(children: .combine)
    }
}
```

## 13. Synchronous versus asynchronous work

Interview answer: Synchronous code executes in sequence and the caller waits for it to return. Asynchronous code can suspend while waiting, allowing other work to progress without blocking a thread.

- Use synchronous code for quick calculations and immediate state updates.
- Use async/await for network requests, file I/O and long-running operations; await is a suspension point, not necessarily a new thread.
- Use Task for structured entry points and MainActor for UI state. Cancellation and actor isolation matter.
### SwiftUI task lifecycle

```swift
struct SearchResultsView: View {
    @State private var query = ""
    @State private var results: [String] = []
    var body: some View {
        List(results, id: \.self) { Text($0) }
            .searchable(text: $query)
            .task(id: query) {
                guard !query.isEmpty else { results = []; return }
                do {
                    try await Task.sleep(for: .milliseconds(300))
                    try Task.checkCancellation()
                    results = [query] // Replace with async API search.
                } catch { /* Cancelled or failed */ }
            }
    }
}
```

## 14. Store and retrieve a password in Keychain

Interview answer: Use Security.framework SecItemAdd and SecItemCopyMatching with generic-password items. Prefer an accessibility class suited to the threat model.

- Never store passwords in UserDefaults or log them; use a server-issued token instead of retaining raw passwords where possible.
- Choose kSecAttrAccessibleWhenUnlockedThisDeviceOnly for device-bound data that need not migrate; handle duplicate/update/delete and OSStatus errors.
### Swift example

```swift
import Security
func saveSecret(_ secret: String, account: String) -> OSStatus {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: "com.example.myapp",
        kSecAttrAccount as String: account
    ]
    SecItemDelete(query as CFDictionary)
    var item = query
    item[kSecValueData as String] = Data(secret.utf8)
    item[kSecAttrAccessible as String] = kSecAttrAccessibleWhenUnlockedThisDeviceOnly
    return SecItemAdd(item as CFDictionary, nil)
}
func loadSecret(account: String) -> String? {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: "com.example.myapp",
        kSecAttrAccount as String: account,
        kSecReturnData as String: true,
        kSecMatchLimit as String: kSecMatchLimitOne
    ]
    var result: CFTypeRef?
    guard SecItemCopyMatching(query as CFDictionary, &result) == errSecSuccess,
          let data = result as? Data else { return nil }
    return String(data: data, encoding: .utf8)
}
```

## 15. Core Data versus UserDefaults

Interview answer: UserDefaults is a lightweight key-value preference store; Core Data is an object graph and persistence framework for structured, related records and queries.

- UserDefaults: theme, onboarding flag, notification preference, small settings. Not a secure store or large database.
- Core Data: offline orders, notes, relationships, predicates, sorting, batching and migrations; requires schema/context management.
- For new projects also consider SwiftData when deployment targets and requirements allow; use Keychain for credentials.
## Last-minute interview checklist

- Explain the trade-off, not just the definition.
- Mention lifecycle, error handling, thread safety and testing for code questions.
- For security, distinguish TLS trust validation from additional pin checks.
- For performance, name the exact Instruments tool and the metric you would inspect.
Study note: Examples are illustrative. Replace sample URLs, identifiers and error handling with production configuration; validate code against your deployment target and SDK.

# iOS | One-Page Quick Reference

15 essential interview answers • last-minute revision

Answer formula: definition → example → trade-off → testing/debugging.
