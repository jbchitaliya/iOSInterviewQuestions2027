# Senior iOS Developer Interview Questions & Answers

*(Note: Questions 9 and 10 are identical, so they are combined under a single thorough answer.)*

## 1. Automatic Reference Counting (ARC) and Retain Cycles

ARC manages memory for **reference types** (`class`, actors, and closures) at compile time—not via a runtime garbage collector. Whenever you create an instance of a class, ARC allocates memory and initializes its reference count to `1`. Each additional strong reference increments the count; when a reference leaves scope or is set to `nil`, ARC decrements it. The moment the count hits `0`, ARC immediately invokes `deinit` and frees the memory. Value types (`struct`, `enum`, tuples) live on the stack or inline within their container and don't use ARC directly (though if a struct holds a class reference, that reference is ARC-tracked).

Because ARC tracks references deterministically, you avoid garbage-collection pauses and unpredictable memory spikes. However, ARC can't break **retain cycles**—a graph where two or more objects hold strong references to each other, keeping their counts ≥ 1 forever.

**Common retain-cycle scenarios:**
* **Parent–child / Delegate references:** A `ParentViewModel` holds a strong reference to a `ChildService`, and `ChildService` holds a strong `delegate` back to `ParentViewModel`. Fix by marking the delegate `weak var delegate: SomeDelegate?`.
* **Escaping closures:** A class stores a closure (or passes it to a long-lived service) that captures `self` strongly, creating `self -> closure -> self`. Fix with `[weak self]` or `[unowned self]`.
* **`Timer` and `NotificationCenter`:** `Timer.scheduledTimer` retains its target until invalidated; block-based `NotificationCenter` observers capture `self` unless captured weakly and removed on teardown.

```swift
@Observable
final class ProfileViewModel {
    var status = "Idle"
    private let service: DataService

    init(service: DataService) {
        self.service = service
        self.service.delegate = self // Safe because delegate is weak
    }

    func refresh() {
        // [weak self] prevents self -> closure -> self if service outlives this VM
        service.fetch { [weak self] result in
            guard let self else { return }
            self.status = result
        }
    }

    deinit {
        print("ProfileViewModel deallocated cleanly")
    }
}

protocol DataServiceDelegate: AnyObject { }

final class DataService {
    weak var delegate: DataServiceDelegate?
    func fetch(completion: @escaping (String) -> Void) { completion("Loaded") }
}

extension ProfileViewModel: DataServiceDelegate { }
```

Use `weak` whenever the referenced object can become `nil` during the closure's lifetime (always safer). Use `unowned` only when you can guarantee the referenced object will outlive the reference; otherwise, accessing it crashes at runtime.

## 2. Parsing a JSON List of Users

Use `Codable` and `JSONDecoder` with a wrapper struct matching the root `"users"` key. Keep the decoder function pure, throwing typed errors rather than swallowing failures.

```swift
import Foundation

struct User: Codable, Identifiable, Equatable {
    var id: String { email }
    let name: String
    let email: String
}

struct UsersResponse: Codable {
    let users: [User]
}

enum JSONParsingError: Error {
    case invalidData
    case decodingFailed(Error)
}

func parseUsers(from jsonData: Data) throws -> [User] {
    guard !jsonData.isEmpty else {
        throw JSONParsingError.invalidData
    }
    do {
        let response = try JSONDecoder().decode(UsersResponse.self, from: jsonData)
        return response.users
    } catch {
        throw JSONParsingError.decodingFailed(error)
    }
}
```

**SwiftUI usage:**

```swift
import SwiftUI

struct UsersListView: View {
    @State private var users: [User] = []
    @State private var errorMessage: String?

    var body: some View {
        List(users) { user in
            VStack(alignment: .leading) {
                Text(user.name).font(.headline)
                Text(user.email).font(.subheadline).foregroundStyle(.secondary)
            }
        }
        .overlay {
            if let errorMessage {
                ContentUnavailableView("Failed to Load", systemImage: "exclamationmark.triangle", description: Text(errorMessage))
            }
        }
        .task {
            let sample = #"{"users":[{"name":"Aarav","email":"aarav@example.com"},{"name":"Meera","email":"meera@example.com"}]}"#
            do {
                users = try parseUsers(from: Data(sample.utf8))
            } catch {
                errorMessage = error.localizedDescription
            }
        }
    }
}
```

## 3. MVVM-C Architecture vs. Traditional MVC

**MVVM-C** splits an iOS feature into four roles:
* **Model:** Domain entities, DTOs, and persistence/network logic.
* **View:** Purely declarative UI (`SwiftUI` View or `UIViewController`). It binds to ViewModel state and forwards user intents—no business or navigation logic.
* **ViewModel:** Transforms Model data into UI-ready state, handles validation/side effects, and emits navigation intents via callbacks or coordinator methods.
* **Coordinator:** Owns the navigation flow (creating screens, injecting dependencies, pushing/presenting, and handling deep links).

**Why it beats traditional MVC:**
* **No Massive View Controller:** In UIKit MVC, view lifecycle, networking, formatting, and navigation all collapse into the `UIViewController`. MVVM-C isolates each concern.
* **Unit testability:** ViewModels don't import `UIKit` or manage views, so you can test state transitions and error handling rapidly without instantiating views.
* **Decoupled, reusable screens:** A screen doesn't know what comes before or after it. You can drop the same `LoginView` into onboarding, checkout, or a modal re-auth flow simply by changing the Coordinator.
* **Centralized deep linking:** Coordinators own the navigation stack, making push-notification or universal-link routing straightforward.

**SwiftUI MVVM-C (using `NavigationStack`):**

```swift
import SwiftUI

enum AppRoute: Hashable {
    case userDetail(User)
}

@Observable
final class AppCoordinator {
    var path = NavigationPath()

    func showDetail(for user: User) {
        path.append(AppRoute.userDetail(user))
    }

    func popToRoot() {
        path = NavigationPath()
    }
}

struct RootCoordinatorView: View {
    @State private var coordinator = AppCoordinator()

    var body: some View {
        NavigationStack(path: $coordinator.path) {
            UserFeedView { selectedUser in
                coordinator.showDetail(for: selectedUser)
            }
            .navigationDestination(for: AppRoute.self) { route in
                switch route {
                case .userDetail(let user):
                    Text("Profile: \(user.name)")
                }
            }
        }
    }
}
```

## 4. Recording Audio to a File with AVFoundation

High-level steps:
1. **Configure privacy:** Add `NSMicrophoneUsageDescription` to `Info.plist`.
2. **Configure `AVAudioSession`:** Set category to `.playAndRecord` (with options like `.defaultToSpeaker`), mode to `.default`, and activate the session.
3. **Request permission:** Use `AVAudioApplication.requestRecordPermission()` (iOS 17+) or `session.requestRecordPermission` on older targets.
4. **Choose destination & format:** Build a file URL in the Documents or temporary directory (e.g., `.m4a` using AAC via `kAudioFormatMPEG4AAC`, 44.1 kHz, 1 channel, high quality).
5. **Create and run `AVAudioRecorder`:** Instantiate with the URL and settings dictionary, call `prepareToRecord()`, then `record()` and `stop()`. Handle interruptions (`AVAudioSession.interruptionNotification`) and route changes gracefully.
6. **Release resources:** On `stop()`, deactivate the session if appropriate (`.notifyOthersOnDeactivation`) so background music can resume.

```swift
import AVFoundation
import SwiftUI

@Observable
final class AudioRecorderManager {
    private var recorder: AVAudioRecorder?
    var isRecording = false
    var lastFileURL: URL?

    func toggleRecording() async {
        if isRecording {
            recorder?.stop()
            recorder = nil
            isRecording = false
            try? AVAudioSession.sharedInstance().setActive(false, options: .notifyOthersOnDeactivation)
            return
        }

        let granted = await AVAudioApplication.requestRecordPermission()
        guard granted else { return }

        do {
            let session = AVAudioSession.sharedInstance()
            try session.setCategory(.playAndRecord, mode: .default, options: [.defaultToSpeaker])
            try session.setActive(true)

            let url = FileManager.default.temporaryDirectory
                .appendingPathComponent("recording-\(UUID().uuidString).m4a")
            let settings: [String: Any] = [
                AVFormatIDKey: Int(kAudioFormatMPEG4AAC),
                AVSampleRateKey: 44_100,
                AVNumberOfChannelsKey: 1,
                AVEncoderAudioQualityKey: AVAudioQuality.high.rawValue
            ]

            recorder = try AVAudioRecorder(url: url, settings: settings)
            recorder?.prepareToRecord()
            recorder?.record()
            lastFileURL = url
            isRecording = true
        } catch {
            print("Recording failed: \(error)")
        }
    }
}

struct RecorderView: View {
    @State private var manager = AudioRecorderManager()

    var body: some View {
        Button(manager.isRecording ? "Stop Recording" : "Start Recording") {
            Task { await manager.toggleRecording() }
        }
        .buttonStyle(.borderedProminent)
        .tint(manager.isRecording ? .red : .blue)
    }
}
```

## 5. Concurrent API Calls with Swift Concurrency

When you have a fixed, known number of independent requests, `async let` is cleaner and more expressive than a `TaskGroup`. Both network requests start immediately in parallel, and structured concurrency ensures that if one throws, the other is automatically cancelled when leaving scope.

```swift
struct Profile: Decodable { let name: String }
struct NotificationItem: Decodable { let title: String }

struct DashboardData {
    let profile: Profile
    let notifications: [NotificationItem]
}

func fetchDashboard(profileURL: URL, notificationsURL: URL) async throws -> DashboardData {
    let session = URLSession.shared

    async let profileData = session.data(from: profileURL)
    async let notificationsData = session.data(from: notificationsURL)

    // Both requests are already in flight concurrently
    let ((pData, _), (nData, _)) = try await (profileData, notificationsData)

    let decoder = JSONDecoder()
    let profile = try decoder.decode(Profile.self, from: pData)
    let notifications = try decoder.decode([NotificationItem].self, from: nData)

    return DashboardData(profile: profile, notifications: notifications)
}
```

If the number of endpoints is **dynamic** (e.g., an array of URLs), swap `async let` for `withThrowingTaskGroup`. In SwiftUI, invoke `fetchDashboard` inside `.task { ... }` so it automatically cancels if the view disappears.

## 6. SSL Pinning in iOS

**SSL (TLS) pinning** restricts your app to trusting only specific server certificates or **Subject Public Key Info (SPKI) hashes** rather than any certificate signed by a trusted system Certificate Authority (CA).

**Why it matters:** Standard TLS trusts dozens of system CAs. If an attacker installs a rogue root CA on a device (compromised corporate Wi-Fi, malware, or an inspection proxy) or a CA is breached, they can execute a **Man-in-the-Middle (MITM)** attack to decrypt and modify API traffic. Pinning blocks that attack.

**Best practice—pin the public key, not the full certificate:** Leaf certificates rotate every 90–365 days; if you pin the full certificate and forget to ship an app update beforehand, you brick your app for all users. Pinning the public key hash (along with at least one backup pin for rotation) survives certificate renewals that reuse the same key pair.

**Implementation approaches:**
1. **`Info.plist` App Transport Security (`NSPinnedDomains`):** Available iOS 14+, declarative and zero-code for standard `URLSession` calls. You embed Base64-encoded SHA-256 SPKI hashes under `NSPinnedLeafIdentities` or `NSPinnedCAIdentities`.
2. **`URLSessionDelegate`:** Gives you full programmatic control over validation and fallback logging.

```swift
import Foundation
import Security
import CryptoKit

final class PinningSessionDelegate: NSObject, URLSessionDelegate {
    private let pinnedKeyHashes: Set<String>

    init(pinnedKeyHashes: Set<String>) {
        self.pinnedKeyHashes = pinnedKeyHashes
    }

    func urlSession(
        _ session: URLSession,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void
    ) {
        guard
            challenge.protectionSpace.authenticationMethod == NSURLAuthenticationMethodServerTrust,
            let serverTrust = challenge.protectionSpace.serverTrust,
            let certChain = SecTrustCopyCertificateChain(serverTrust) as? [SecCertificate],
            let leafCert = certChain.first
        else {
            completionHandler(.cancelAuthenticationChallenge, nil)
            return
        }

        // First perform standard system trust evaluation
        var error: CFError?
        guard SecTrustEvaluateWithError(serverTrust, &error) else {
            completionHandler(.cancelAuthenticationChallenge, nil)
            return
        }

        // Then verify the leaf certificate's public key hash against our pins
        guard
            let publicKey = SecCertificateCopyKey(leafCert),
            let keyData = SecKeyCopyExternalRepresentation(publicKey, nil) as Data?
        else {
            completionHandler(.cancelAuthenticationChallenge, nil)
            return
        }

        // For production SPKI pinning, prepend the ASN.1 header matching the key algorithm before hashing
        let hash = Data(SHA256.hash(data: keyData)).base64EncodedString()
        if pinnedKeyHashes.contains(hash) {
            completionHandler(.useCredential, URLCredential(trust: serverTrust))
        } else {
            completionHandler(.cancelAuthenticationChallenge, nil)
        }
    }
}
```

## 7. Debugging a Consistent Crash During Navigation

Because the crash is 100% reproducible, treat it systematically:

1. **Reproduce with an Exception Breakpoint:** In Xcode's Breakpoint Navigator, add an **All Exceptions** (Objective-C / Swift Error) breakpoint. This stops execution at the exact throwing line instead of inside `main` or UIKit's run loop.
2. **Inspect the crash type & stack trace:**
   * `SIGABRT` / `NSInternalInconsistencyException`: Usually a broken Storyboard outlet, missing `reuseIdentifier`, invalid `NavigationPath` / segue identifier, or mutating a `UICollectionView`/`UITableView` out of sync with its data source.
   * `EXC_BAD_ACCESS` (`KERN_INVALID_ADDRESS`): Typically a dangling `unowned` reference, unsafe pointer, or accessing a deallocated Objective-C object.
3. **Enable Xcode Diagnostics (Scheme > Run > Diagnostics):**
   * **Zombie Objects** catches messages sent to deallocated objects immediately.
   * **Address Sanitizer (ASan)** catches memory corruption and use-after-free bugs.
   * **Main Thread Checker** flags UI updates fired from background threads during destination `viewDidLoad` / async callbacks.
4. **Profile with Instruments:**
   * **Allocations / Leaks** to check whether the previous VC isn't deallocating (leading to duplicate observers firing on the second push).
   * **Debug View Hierarchy** if the crash follows a layout/constraint loop.
5. **Isolate SwiftUI-specific causes:** Mutating `@State` or `@Published` synchronously inside a view's `body`, missing `navigationDestination(for:)` handlers, or unstable `Identifiable` IDs causing navigation stack corruption.

## 8. Unit Testing a Discount Calculator with XCTest

Design the function with clear rules (valid percentage range, rounding/flooring at 0) and write focused tests using **Arrange–Act–Assert**.

```swift
import Foundation

enum DiscountError: Error, Equatable {
    case negativePrice
    case invalidPercentage
}

struct DiscountCalculator {
    func finalPrice(for originalPrice: Double, discountPercent: Double) throws -> Double {
        guard originalPrice >= 0 else { throw DiscountError.negativePrice }
        guard (0...100).contains(discountPercent) else { throw DiscountError.invalidPercentage }
        return originalPrice * (1.0 - discountPercent / 100.0)
    }
}
```

```swift
import XCTest

final class DiscountCalculatorTests: XCTestCase {
    private var sut: DiscountCalculator!

    override func setUp() {
        super.setUp()
        sut = DiscountCalculator()
    }

    override func tearDown() {
        sut = nil
        super.tearDown()
    }

    func test_standardDiscount_returnsExpectedPrice() throws {
        let result = try sut.finalPrice(for: 200, discountPercent: 15)
        XCTAssertEqual(result, 170, accuracy: 0.001)
    }

    func test_zeroAndFullDiscount_boundaryValues() throws {
        XCTAssertEqual(try sut.finalPrice(for: 99.99, discountPercent: 0), 99.99, accuracy: 0.001)
        XCTAssertEqual(try sut.finalPrice(for: 99.99, discountPercent: 100), 0, accuracy: 0.001)
    }

    func test_negativePrice_throwsError() {
        XCTAssertThrowsError(try sut.finalPrice(for: -10, discountPercent: 10)) { error in
            XCTAssertEqual(error as? DiscountError, .negativePrice)
        }
    }

    func test_percentageOutOfRange_throwsError() {
        XCTAssertThrowsError(try sut.finalPrice(for: 100, discountPercent: 120)) { error in
            XCTAssertEqual(error as? DiscountError, .invalidPercentage)
        }
    }
}
```

*(Note: For real-money financial code in production, prefer `Decimal` over `Double` to avoid binary floating-point rounding drift.)*

## 9 & 10. Effective Techniques for Improving iOS App Performance

Always profile first with **Instruments** (Time Profiler, Allocations/Leaks, SwiftUI Instrument, Core Animation) so you optimize measured bottlenecks rather than guessing.

* **Keep the main thread strictly for UI:** Decoding a 10 MB JSON payload or resizing images on `@MainActor` causes dropped frames and hangs. Push heavy work to background tasks (`Task.detached` or non-isolated `async` helpers) and hop back to `@MainActor` only to assign the final UI state.
* **Downsample and cache images:** Loading a 4000×3000 photo into an 80×80 thumbnail wastes tens of megabytes of RAM. Downsample via `CGImageSourceCreateThumbnailAtIndex` to the display pixel size and cache via `NSCache` or a disk cache.
* **Use lazy containers for large lists:** In SwiftUI, swapping `VStack` inside a `ScrollView` for `LazyVStack` (or `List`) prevents instantiating thousands of off-screen rows upfront. In UIKit, reuse cells properly and implement `UITableViewDataSourcePrefetching`.
* **Minimize SwiftUI body re-evaluations:** Broad `@Observable` or `ObservableObject` state at the root view invalidates the entire subtree whenever any property changes. Split state into granular child views, pass only the data a view needs, and avoid expensive computations (like creating `DateFormatter` instances) inside `body`.
* **Eliminate off-screen rendering & heavy shadows:** Dynamic `shadow` without `shadowPath`, complex `mask` layers, and unnecessary `.blur()` inside scrolling lists trigger extra GPU passes. Provide explicit `shadowPath` in UIKit or use `.drawingGroup()` selectively in SwiftUI only when measured to help.
* **Fix retain cycles and trim app launch work:** Defer non-critical SDK initialization until after the first frame renders, and verify ViewControllers/ViewModels actually hit `deinit` to keep memory footprint stable.

## 11. Protocol-Oriented Programming (POP) in Swift

In **Object-Oriented Programming (OOP)**, you share behavior through class inheritance. That creates tight coupling, single-inheritance limits, and the *fragile base class* problem (changing a superclass breaks distant subclasses). **Protocol-Oriented Programming (POP)** flips this: you model capabilities as small, focused protocols, provide shared default behavior through **protocol extensions**, and compose them onto **value types** (`struct`, `enum`) or classes.

**Advantages:**
* Works with value types (thread-safe, no unexpected shared mutation, no ARC overhead).
* Supports multiple protocol conformance (composition over inheritance).
* Enables effortless dependency injection and mocking in tests.

```swift
import Foundation

protocol Loadable {
    var isLoading: Bool { get set }
}

protocol AnalyticsTrackable {
    var screenName: String { get }
    func trackView()
}

// Default implementation shared by any conforming struct or class
extension AnalyticsTrackable {
    func trackView() {
        print("Viewed screen: \(screenName)")
    }
}

struct CheckoutSummary: Loadable, AnalyticsTrackable {
    var isLoading: Bool = false
    let screenName = "checkout_summary"
}
```

With OOP, you'd need a `BaseAnalyticsViewController` superclass—forcing inheritance even on types that don't share an "is-a" relationship. With POP, any value or reference type opts into only the traits it needs.

## 12. Custom Reusable `UIView` Profile Component (+ SwiftUI Wrapper)

Decouple the view's layout from any specific model using a configuration struct and style options so the same component renders a compact row, a standard card, or a centered header.

```swift
import UIKit
import SwiftUI

struct ProfileCardConfig {
    enum Layout {
        case compactHorizontal
        case expandedCentered
    }

    let name: String
    let role: String
    let bio: String?
    let avatarImage: UIImage?
    var layout: Layout = .compactHorizontal
    var accentColor: UIColor = .systemBlue
}

final class UserProfileView: UIView {
    private let avatarView = UIImageView()
    private let nameLabel = UILabel()
    private let roleLabel = UILabel()
    private let bioLabel = UILabel()
    private let textStack = UIStackView()
    private let containerStack = UIStackView()

    private var avatarWidthConstraint: NSLayoutConstraint!
    private var avatarHeightConstraint: NSLayoutConstraint!

    override init(frame: CGRect) {
        super.init(frame: frame)
        setupViews()
    }

    required init?(coder: NSCoder) {
        super.init(coder: coder)
        setupViews()
    }

    private func setupViews() {
        backgroundColor = .secondarySystemBackground
        layer.cornerRadius = 16
        layer.masksToBounds = true

        avatarView.contentMode = .scaleAspectFill
        avatarView.clipsToBounds = true
        avatarView.tintColor = .secondaryLabel
        avatarView.translatesAutoresizingMaskIntoConstraints = false

        nameLabel.font = .preferredFont(forTextStyle: .headline)
        nameLabel.adjustsFontForContentSizeCategory = true
        roleLabel.font = .preferredFont(forTextStyle: .subheadline)
        roleLabel.adjustsFontForContentSizeCategory = true
        bioLabel.font = .preferredFont(forTextStyle: .footnote)
        bioLabel.adjustsFontForContentSizeCategory = true
        bioLabel.textColor = .secondaryLabel
        bioLabel.numberOfLines = 0

        textStack.axis = .vertical
        textStack.spacing = 4
        textStack.addArrangedSubview(nameLabel)
        textStack.addArrangedSubview(roleLabel)
        textStack.addArrangedSubview(bioLabel)

        containerStack.spacing = 12
        containerStack.translatesAutoresizingMaskIntoConstraints = false
        containerStack.addArrangedSubview(avatarView)
        containerStack.addArrangedSubview(textStack)
        addSubview(containerStack)

        avatarWidthConstraint = avatarView.widthAnchor.constraint(equalToConstant: 56)
        avatarHeightConstraint = avatarView.heightAnchor.constraint(equalToConstant: 56)

        NSLayoutConstraint.activate([
            avatarWidthConstraint,
            avatarHeightConstraint,
            containerStack.topAnchor.constraint(equalTo: topAnchor, constant: 16),
            containerStack.leadingAnchor.constraint(equalTo: leadingAnchor, constant: 16),
            containerStack.trailingAnchor.constraint(equalTo: trailingAnchor, constant: -16),
            containerStack.bottomAnchor.constraint(equalTo: bottomAnchor, constant: -16)
        ])
    }

    func configure(with config: ProfileCardConfig) {
        nameLabel.text = config.name
        roleLabel.text = config.role
        roleLabel.textColor = config.accentColor
        bioLabel.text = config.bio
        bioLabel.isHidden = config.bio?.isEmpty ?? true
        avatarView.image = config.avatarImage ?? UIImage(systemName: "person.crop.circle.fill")

        switch config.layout {
        case .compactHorizontal:
            containerStack.axis = .horizontal
            containerStack.alignment = .center
            textStack.alignment = .leading
            avatarWidthConstraint.constant = 56
            avatarHeightConstraint.constant = 56
            avatarView.layer.cornerRadius = 28
        case .expandedCentered:
            containerStack.axis = .vertical
            containerStack.alignment = .center
            textStack.alignment = .center
            avatarWidthConstraint.constant = 88
            avatarHeightConstraint.constant = 88
            avatarView.layer.cornerRadius = 44
        }
    }
}

// SwiftUI bridge so the same UIView works natively in SwiftUI
struct UserProfileCardRepresentable: UIViewRepresentable {
    let config: ProfileCardConfig

    func makeUIView(context: Context) -> UserProfileView {
        let view = UserProfileView()
        view.configure(with: config)
        return view
    }

    func updateUIView(_ uiView: UserProfileView, context: Context) {
        uiView.configure(with: config)
    }
}
```

## 13. Synchronous vs. Asynchronous Tasks in Swift

* **Synchronous (`sync`):** Blocks the calling thread until the work finishes and returns immediately before moving to the next line. It is predictable and has zero suspension overhead.
* **Asynchronous (`async`):** Starts work and suspends (or registers a continuation) without blocking the underlying thread, freeing that thread to handle UI touches, animations, or other tasks until the result is ready.

**When to choose each:**
* Use **synchronous** code for fast, deterministic, in-memory operations (formatting a string, filtering a small array, reading a cached dictionary) or when serializing access to a tiny critical section where suspension would add complexity.
* Use **asynchronous** code (`async/await`) for anything that involves I/O, waiting, or heavy computation: network calls, disk reads/writes, CoreData fetches, image processing, and biometric/permission prompts. **Never** run blocking synchronous I/O on `@MainActor`—it freezes the UI and triggers watchdog termination if the app hangs too long at launch or resume.

## 14. Secure Keychain Storage in Swift

Unlike `UserDefaults` (which writes plaintext `.plist` files), the **iOS Keychain** is an encrypted SQLite store managed by the system daemon (`securityd`), backed by hardware encryption keys and protected across backups and app deletions if configured.

```swift
import Foundation
import Security

enum KeychainError: Error {
    case unexpectedStatus(OSStatus)
    case encodingFailed
}

struct KeychainStore {
    let service: String

    func save(password: String, for account: String) throws {
        guard let data = password.data(using: .utf8) else {
            throw KeychainError.encodingFailed
        }

        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account
        ]

        let attributes: [String: Any] = [
            kSecValueData as String: data,
            kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
        ]

        let status = SecItemUpdate(query as CFDictionary, attributes as CFDictionary)
        if status == errSecItemNotFound {
            var addQuery = query
            addQuery.merge(attributes) { _, new in new }
            let addStatus = SecItemAdd(addQuery as CFDictionary, nil)
            guard addStatus == errSecSuccess else {
                throw KeychainError.unexpectedStatus(addStatus)
            }
        } else if status != errSecSuccess {
            throw KeychainError.unexpectedStatus(status)
        }
    }

    func retrievePassword(for account: String) throws -> String? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne
        ]

        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)

        if status == errSecItemNotFound { return nil }
        guard status == errSecSuccess,
              let data = result as? Data,
              let password = String(data: data, encoding: .utf8) else {
            throw KeychainError.unexpectedStatus(status)
        }
        return password
    }

    func deletePassword(for account: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account
        ]
        let status = SecItemDelete(query as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else {
            throw KeychainError.unexpectedStatus(status)
        }
    }
}
```

Key detail: `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` ensures secrets aren't readable while the device is locked and aren't migrated to other devices via unencrypted backups.

## 15. CoreData vs. UserDefaults

| Consideration | UserDefaults | CoreData |
| --- | --- | --- |
| **Underlying storage** | Plaintext `.plist` loaded into memory | SQLite (default), binary, or in-memory object graph |
| **Data size & complexity** | Tiny key-value pairs (bytes/KB) | Large datasets (thousands+ records), relationships, constraints |
| **Querying & sorting** | None (read full value, filter in Swift) | Indexed `NSPredicate`, `NSSortDescriptor`, batch requests |
| **Schema migrations** | Manual key/default handling | Lightweight & heavyweight versioned migrations |
| **Performance** | Slows app launch if bloated | Lazy faulting loads only requested objects |
| **Security** | Unencrypted (never store secrets) | Can combine with `NSFileProtectionComplete` |
| **Concurrency** | Thread-safe for basic reads/writes | Strict context/queue confinement (`perform`, `performAndWait`) |

**When to choose `UserDefaults`:**
* Lightweight user preferences and flags: `hasSeenOnboarding`, `preferredTheme`, `sortOrder`, last sync timestamp.

**When to choose `CoreData` (or `SwiftData` on iOS 17+):**
* Structured domain data with relationships and offline caching: notes, chat threads, shopping carts, task managers, or feed caches requiring pagination, filtering, and undo/redo.

**Never** store auth tokens, passwords, or API secrets in either `UserDefaults` or unencrypted CoreData attributes—use the **Keychain** for those.
