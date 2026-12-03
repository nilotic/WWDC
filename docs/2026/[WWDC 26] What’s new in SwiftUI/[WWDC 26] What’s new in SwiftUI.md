# WWDC26 — What’s new in SwiftUI

- Session: 269
- 발표: Steven, Julia (UI Frameworks)
- 공식 영상: https://developer.apple.com/videos/play/wwdc2026/269/
- 기준: Apple 공식 전체 transcript 및 Code 섹션
- 보충 자료: Apple Developer Documentation, TN3211 (별도 표시)
- 코드: API 사용 흐름을 보여주는 재구성 예제. Xcode 27에서 컴파일하지 않았으며, 생략된 앱 구현은 별도로 작성해야 한다.

---

## 🎯 핵심 요약

SwiftUI의 2027 OS 릴리스는 Liquid Glass 및 리사이징, 문서 I/O 구조, 재정렬과 프레젠테이션, 이미지 캐싱, 상태 초기화 및 빌드 성능을 개선한다. 특히 Xcode 27의 `@State` 매크로와 통합 `ContentBuilder`는 이전 OS를 대상으로 빌드하는 프로젝트에도 중요한 변화다.

## 🧭 세션 구성

| 시간 | 주제 |
|---|---|
| 0:00 | Introduction |
| 2:12 | Refreshed look and feel |
| 8:06 | Document-based apps |
| 15:18 | Presentation and interaction |
| 19:58 | Data flow and performance |
| 27:25 | Next steps |

## 🎨 Refreshed look and feel

스티커 편집 앱으로 기능을 시연한다. Liquid Glass 외관과 tint slider 대응은 자동 적용되며, Mac의 interactive glass와 iPad의 비활성 창 표현도 개선된다. iPhone 앱의 리사이징은 iPhone Mirroring 및 iPad 실행 환경에서 중요해졌다. Xcode 27 Live Preview의 resize handle로 확인한다.

### 창 활성 상태 및 메뉴 아이콘 (3:20–3:34)

```swift
struct AccountFooter: View {
    @Environment(\.appearsActive) private var active

    var body: some View {
        AccountButton()
            .opacity(active ? 1.0 : 0.5)
    }
}
```

`appearsActive`는 커스텀 요소를 시스템의 비활성 창 표현에 맞추는 데 활용한다. 메뉴 아이콘을 명시적으로 노출하려면 `Label`에 `.labelStyle(.titleAndIcon)`을 적용한다. iPad/Mac 메뉴의 기본 아이콘 수가 줄어들므로 중요한 항목만 강조한다.

### Prominent tab과 Toolbar (5:12–7:37)

| API | 역할 |
|---|---|
| `Tab(role: .prominent)` | 중요한 탭의 특별한 배치 |
| `.visibilityPriority(.high)` | 공간 부족 시 우선 노출 |
| `ToolbarOverflowMenu` | 항상 overflow에 들어가는 동작 |
| `.topBarPinnedTrailing` | trailing 위치에 고정되는 항목 |
| `.toolbarMinimizeBehavior(.onScrollDown, for: .navigationBar)` | 스크롤에 따라 navigation bar 축소 |

```swift
TabView {
    Tab { LibraryScreen() }
    Tab { FavoritesScreen() }
    Tab(role: .prominent) { BasketScreen() }
}
```

```swift
EditorScreen()
    .toolbar {
        ToolbarItemGroup {
            Button("Undo", action: undo)
            Button("Redo", action: redo)
        }
        .visibilityPriority(.high)
        ToolbarOverflowMenu {
            Button("Export", action: export)
            Button("Reset", action: reset)
        }
        ToolbarItem(placement: .topBarPinnedTrailing) {
            Button("Share", action: share)
        }
    }
```

```swift
ScrollView {
    LibraryContent()
}
.toolbarMinimizeBehavior(.onScrollDown, for: .navigationBar)
```

**문서 보충:** `ToolbarOverflowMenu`는 toolbar 모드나 사용자 커스터마이징과 관계없이 overflow 항목으로 지정하는 컨테이너다. 공식 availability는 iOS/iPadOS/Mac Catalyst/visionOS 27부터이며 macOS는 해당 문서에 명시되지 않는다. 시스템이 공간에 따라 항목을 숨기는 동작과, 의도적으로 overflow에 넣는 동작을 구분해야 한다.

- https://developer.apple.com/documentation/swiftui/toolbaroverflowmenu
- 혼합 UIKit 앱의 리사이징: https://developer.apple.com/videos/play/wwdc2026/278/

## 📁 Document-based apps

### 문서 생성 컨텍스트 (9:47–10:01)

스티커 페이지를 빈 문서 또는 사진 선택으로 시작하도록 `DocumentCreationSource`를 분리한다. 생성 closure가 context를 받아 생성 경로에 맞는 초기 UI를 구성한다.

```swift
extension DocumentCreationSource {
    static let emptyPage = Self(id: "empty")
    static let importPhoto = Self(id: "importPhoto")
}
```

```swift
DocumentGroupLaunchScene("New Collage") {
    NewDocumentButton("Blank", source: .emptyPage)
    NewDocumentButton("From Photo", source: .importPhoto)
}
DocumentGroup { document in
    CollageEditor(document: document)
} makeDocument: { configuration, context in
    CollageDocument(configuration: configuration, context: context)
}
```

위 `CollageDocument` initializer는 앱이 구현하는 예시이며, context 내부 접근 API는 이 세션 Code 섹션에 나오지 않아 임의로 추가하지 않았다.

### 새로운 문서 모델 — 공식 API 문서 보충

`Document`는 `ReadableDocument`와 `WritableDocument`를 결합한다. 읽기 전용 문서는 `ReadableDocument`만 채택할 수 있다. 문서 모델은 class 기반이며 Observation과 함께 사용한다. 새 API의 availability는 iOS/iPadOS/Mac Catalyst/macOS/visionOS 27이다.

| 기존 | 새 구조 |
|---|---|
| `FileDocument`의 value semantics | `Document`의 reference semantics |
| `ReferenceFileDocument`와 `@Published` | `@Observable` 문서 |
| `FileWrapper` 중심 I/O | URL 기반 직접 I/O 또는 FileWrapper adapter |
| 문서 모델과 파일 직렬화 결합 | `DocumentReader`, `DocumentWriter` 분리 |
| `FileDocument` binding 변경 감지 | Observation 및 명시적 undo 등록 |

```text
편집 UI ← Observation → Document model
                           │
                 snapshot / apply
                           │
                 Writer / Reader
                           │
                    coordinated I/O
```

문서 기반 앱에서는 `DocumentGroup`을 첫 번째 scene으로 구성해 시스템 문서 관리 인프라를 활성화한다. launch scene을 사용하는 예는 별도로 제공된다. 저장·열기·충돌 해결·undo 관리 기능을 앱에서 모두 직접 구축할 필요는 없지만, 새 모델에서 undo action 등록 책임까지 자동으로 사라지는 것은 아니다.

출처: [Document](https://developer.apple.com/documentation/swiftui/document), [Updating your document-based app](https://developer.apple.com/documentation/swiftui/updating-your-document-based-app)

### WritableDocument와 snapshot (11:25–13:18)

저장 과정은 상태 캡처, writer 구성, 파일 기록을 구분한다. 모델의 live state를 디스크 작업 내내 참조하는 대신 저장 시점의 snapshot을 넘긴다.

```swift
@Observable
final class CollageDocument: WritableDocument {
    static let writableContentTypes: [UTType] = [.collage, .png]

    @MainActor
    func snapshot(contentType: UTType) async throws -> sending CollageSnapshot {
        capturePage()
    }

    func writer(configuration: sending WriteConfiguration) -> sending CollageWriter {
        CollageWriter(format: configuration.contentType)
    }
}
```

`CollageSnapshot`, `capturePage()`, `.collage`는 앱 구현 요소다. `.collage`는 자체 UTType 등록이 필요하다.

**원문 주의:** 공식 영상 11:34–12:13 Code에는 `writableDocumentTypes`라고 표기되지만, 14:35 Code 및 `WritableDocument` 공식 API는 `writableContentTypes`를 사용한다. 이 문서는 후자를 채택했다. 영상의 `Writer<Snapshot>` 표기도 실제 generic 타입 설계가 아니라 설명용으로 보고, 아래에서는 구체 타입으로 재구성했다.

```swift
struct CollageWriter: DocumentWriter {
    let format: UTType

    nonisolated func write(
        snapshot: sending CollageSnapshot,
        to destination: URL,
        previous: sending CollageSnapshot?,
        progress: consuming Subprogress
    ) async throws {
        // Compare snapshots and update changed package files.
        // Or flatten the collage for image export.
    }
}
```

공식 API의 Topics에는 `write(snapshot:to:previous:progress:)`가 명시된다. 일부 Overview 예제는 `write(content:...)`를 사용하므로 실제 SDK 선언을 확인해야 한다. 위 코드는 세션과 Topics 표기를 따른다.

- `snapshot`: 현재 문서의 저장용 데이터
- `previous`: 이전 저장 snapshot (없을 수 있음)
- `destination`: coordinated write 대상
- `progress`: 진행률 전달용 Foundation `Subprogress`

출처: [WritableDocument](https://developer.apple.com/documentation/swiftui/writabledocument), [DocumentWriter](https://developer.apple.com/documentation/swiftui/documentwriter)

### 읽기와 쓰기의 대칭 구조 (13:27)

| 읽기 | 쓰기 |
|---|---|
| `readableContentTypes` | `writableContentTypes` |
| `reader(configuration:)` | `writer(configuration:)` |
| Reader의 파일 읽기 | Writer의 파일 쓰기 |
| `apply(snapshot:previous:)` | `snapshot(contentType:)` |

**공식 문서 보충 — 기존 FileWrapper 기반 파일도 유지할 수 있다.** 전체 앱을 URL 기반 I/O로 한 번에 이전할 필요는 없다. 작은 텍스트 파일의 예시:

```swift
@Observable
final class MemoDocument: Document {
    static let readableContentTypes: [UTType] = [.plainText]
    var bodyText = ""

    func reader(configuration: sending ReadConfiguration)
        -> sending FileWrapperDocumentReader<String> {
        FileWrapperDocumentReader(configuration) { wrapper in
            guard let bytes = wrapper.regularFileContents else {
                throw CocoaError(.fileReadCorruptFile)
            }
            return String(decoding: bytes, as: UTF8.self)
        }
    }

    func writer(configuration: sending WriteConfiguration)
        -> sending FileWrapperDocumentWriter<String> {
        FileWrapperDocumentWriter(configuration) { text, _ in
            FileWrapper(regularFileWithContents: Data(text.utf8))
        }
    }

    @MainActor
    func snapshot(contentType: UTType) async throws -> sending String {
        bodyText
    }

    @MainActor
    func apply(snapshot: sending String, previous: sending String?) async throws {
        bodyText = snapshot
    }
}
```

### Incremental I/O, 진행률 및 PNG export (13:18–14:56)

세션의 스티커 문서는 사진, 배치 정보, 스티커 리소스를 담은 package다. snapshot 비교로 변경 파일만 저장하며, PNG export는 Core Graphics로 합성한다.

**공식 문서 보충 — 저장 설계 체크:**

- 읽기/쓰기 snapshot은 서로 다른 타입이어도 된다.
- `read`/`write` 밖에서 파일에 접근할 때는 configuration의 `makeFileCoordinator()`를 사용한다. iCloud 등 다른 프로세스와 파일 접근 충돌을 피해야 한다.
- 진행률은 `progress.start(totalCount:)`로 시작하고 작업 단위마다 `complete(count:)`를 호출한다. UI 노출 여부는 시스템이 결정한다.
- 사용자 편집마다 환경의 `undoManager`에 undo action을 등록해야 autosave가 동작한다.
- `FileWrapperDocumentReader`/`FileWrapperDocumentWriter`는 기존 직렬화 방식을 유지할 때 유용하다.

예제 진행률 패턴 (앱 구현 부분 생략):

```swift
let reporter = progress.start(totalCount: changedAssets.count + 1)
try saveManifest()
reporter.complete(count: 1)
for asset in changedAssets {
    try saveAsset(asset)
    reporter.complete(count: 1)
}
```

출처: [Handling advanced document scenarios](https://developer.apple.com/documentation/swiftui/handling-advanced-document-scenarios), [Updating your document-based app](https://developer.apple.com/documentation/swiftui/updating-your-document-based-app)

## 🧩 Presentation and interaction

### Reorderable containers (15:58–16:48)

`ForEach.reorderable()`과 `reorderContainer(for:)`를 결합한다. List와 LazyVGrid에서 같은 재정렬 구조를 사용하며 watchOS에서도 가능해졌다.

```swift
List {
    ForEach(assets) { asset in
        AssetRow(asset: asset)
    }
    .reorderable()
}
.reorderContainer(for: Asset.self) { changes in
    changes.apply(to: &assets)
}
```

```swift
LazyVGrid(columns: columns) {
    ForEach(assets) { asset in
        AssetTile(asset: asset)
    }
    .reorderable()
}
.reorderContainer(for: Asset.self) { changes in
    changes.apply(to: &assets)
}
```

`apply(to:)`는 세션에서 직접 구현한 helper이지 SwiftUI 기본 API라고 가정하면 안 된다. 세션은 Swift Collections의 OrderedDictionary를 사용한다.

**공식 API 문서 보충:** `ReorderDifference<ItemID, CollectionID>`는 이동 대상인 `sources`와 최종 배치 정보 `destination`을 제공하는 Sendable 값이다. UI가 드래그와 애니메이션을 맡더라도 앱이 데이터 순서 변경을 반영해야 한다. 다음은 세션 helper의 재구성 예시다.

```swift
import OrderedCollections

extension ReorderDifference where CollectionID == ReorderableSingleCollectionIdentifier {
    func apply(to items: inout [some Identifiable<ItemID>]) {
        var ordered = OrderedDictionary(
            uniqueKeys: items.map(\.id), values: items
        )
        let offset: Int
        switch destination.position {
        case .before(let anchor):
            offset = ordered.keys.firstIndex(of: anchor) ?? ordered.count
        case .end:
            offset = ordered.count
        }
        ordered.move(keys: sources, to: offset)
        items = ordered.values.elements
    }
}
```

위 helper는 단일 collection용이다. `ItemID`의 유일성과 실제 배열 갱신을 확인하고 다중 section 간 이동은 관련 drag-and-drop 세션의 API를 참고한다.

- [ReorderDifference](https://developer.apple.com/documentation/swiftui/reorderdifference)
- [Swift Collections](https://github.com/apple/swift-collections)

### Swipe actions와 item binding (18:15–19:35)

`swipeActions`가 List 외의 뷰에도 적용된다. 외부 scroll container에 `swipeActionsContainer()`를 적용하여 여러 row의 동작을 조율한다.

```swift
ScrollView {
    LazyVStack {
        ForEach(assets) { asset in
            AssetRow(asset: asset)
                .swipeActions {
                    Button("Remove", role: .destructive) {
                        remove(asset)
                    }
                }
        }
    }
}
.swipeActionsContainer()
```

`confirmationDialog`와 `alert`는 optional item binding을 지원한다.

```swift
@State private var pendingRemoval: Asset?

// Set pendingRemoval to the selected asset in a context menu.
CanvasView()
    .confirmationDialog("Remove asset?", item: $pendingRemoval) { asset in
        Button("Remove", role: .destructive) { remove(asset) }
    }
```

`alert("Remove asset?", item: $pendingRemoval)`에도 동일한 방식의 action closure를 사용한다.

## 🚀 Data flow and performance

### AsyncImage — HTTP cache (19:58–21:18)

2027 OS에서 서버 캐시 헤더를 존중하는 기본 HTTP caching이 자동 적용된다. `URLRequest`와 `asyncImageURLSession`으로 캐시 정책 및 session을 조절한다.

**공식 API 문서 보충:** 캐시 대상은 다운로드한 image data이며, transport protocol의 정책을 따른다. 디코딩된 이미지 객체를 무조건 영구 보관한다는 의미는 아니다. 개별 요청에는 URLRequest, 뷰 계층에는 custom URLSession을 사용한다.

```swift
enum GalleryNetworking {
    static let imageSession: URLSession = {
        let configuration = URLSessionConfiguration.default
        configuration.urlCache = URLCache(
            memoryCapacity: 32 * 1024 * 1024,
            diskCapacity: 128 * 1024 * 1024
        )
        return URLSession(configuration: configuration)
    }()
}
```

```swift
ForEach(photos) { photo in
    AsyncImage(request: URLRequest(
        url: photo.url,
        cachePolicy: .useProtocolCachePolicy
    ))
}
.asyncImageURLSession(GalleryNetworking.imageSession)
```

위 캐시 크기는 재구성 예시다. 세션의 예시는 memory 64 MiB, disk 256 MiB와 `.returnCacheDataElseLoad` 정책을 사용한다. 기존 이미지 파이프라인을 교체하기 전에 HTTP 정책, 만료, 오류, 메모리 사용량을 확인한다. 이미지 자체의 `.resizable()`은 `AsyncImage`가 아니라 로딩된 `Image`에 적용한다.

출처: [AsyncImage](https://developer.apple.com/documentation/swiftui/asyncimage)

### @State — 매크로와 lazy initialization (23:08)

Xcode 27에서는 `@State`가 property wrapper에서 macro로 변경된다. `@Observable` 클래스 초기화 지연은 iOS 17/macOS 14 및 대응 OS까지 backport된다.

```swift
@Observable
final class GalleryModel {
    var assets: [Asset] = []
}

struct GalleryScreen: View {
    @State private var model = GalleryModel()

    var body: some View {
        Text("\(model.assets.count)")
    }
}
```

**공식 State/TN3211 보충:** 기존에는 SwiftUI가 실제 state storage를 유지해도 뷰 값 재생성 과정에서 inline initializer가 평가되어 불필요한 객체가 만들어질 수 있었다. 새 매크로에서는 해당 state의 초기값이 필요한 시점에 생성된다. 같은 view identity에 대한 최적화이며, identity가 종료된 후에도 객체가 유지되는 singleton 기능은 아니다.

| 구분 | 기존 toolchain | Xcode 27 |
|---|---|---|
| `@State` | Property wrapper | Macro |
| 클래스 inline initializer | View 재생성 시 평가될 수 있음 | Lazy initialization |
| 저장 값 | SwiftUI가 관리 | SwiftUI가 관리 |
| Observation | 읽은 속성 의존성 추적 | 동일한 모델 |

`@State`로 보관한 observable 객체 자체를 교체할 때는 binding이 필요할 수 있지만 속성 편집은 참조 또는 `@Bindable`로 처리한다. `@State`를 부모가 관리하는 모든 모델에 일괄 적용할 이유는 없다.

출처: [State()](https://developer.apple.com/documentation/swiftui/state())

### State 초기화 오류 (23:48–24:02)

세션에서는 inline default와 `init` 대입이 중복된 선언에서 컴파일 오류를 보여준다. 해결 방법은 inline default를 제거하는 것이다. TN3211은 non-State stored property를 먼저 초기화하도록 추가로 권고한다.

```swift
struct DetailScreen: View {
    let title: String
    @State private var model: DetailModel

    init(title: String) {
        self.title = title
        self.model = DetailModel(title: title)
    }

    var body: some View { Text(title) }
}
```

## 🛠 ContentBuilder — 컴파일 성능 (24:20–26:07)

중첩 `Section`, `Group`, `ForEach`의 builder overload 탐색 비용을 줄이기 위해 `ContentBuilder`를 통합한다. 새 toolchain에서 최소 배포 버전과 무관하게 컴파일 성능 개선을 활용할 수 있다.

**공식 ContentBuilder 문서 보충:** `ContentBuilder`는 `ViewBuilder`의 typealias다. build 단계에서는 content별 protocol 제약을 요구하지 않고, 생성된 타입의 conditional conformance를 이용한다. View, toolbar, commands 등에 공통 구성 요소를 사용할 수 있다. 타입 안전성을 포기하는 방식은 아니다.

```swift
@ContentBuilder
var editorTools: some ToolbarContent {
    ToolbarItem {
        Button("Save", action: save)
    }
    ToolbarItem {
        Button("Export", action: export)
    }
}
```

```swift
@ContentBuilder
func summary(for count: Int) -> some View {
    Text("Items")
    Text(count.formatted())
}
```

공식 문서: https://developer.apple.com/documentation/swiftui/contentbuilder

## ⚠️ TN3211 — Xcode 27 소스 호환성 점검 (별도 공식 기술 문서)

| 문제 | 대응 |
|---|---|
| State 초기화 순서 | 일반 stored property부터 초기화 |
| inline default + init 대입 | 초기값의 출처 하나만 유지 |
| 다른 property wrapper와 State 조합 | 추가 wrapper 제거 |
| private State의 synthesized memberwise init 의존 | 명시적 initializer 작성 |
| background/overlay의 ShapeStyle overload 모호성 | closure 형태 사용 |
| 다른 모듈의 Color/Text 등 충돌 | module qualification 적용 |
| `TupleView`를 nested generic constraint로 사용 | opaque type 또는 `TupleContent` 검토 |
| MapKit과 빈 builder의 충돌 | 명시적으로 `EmptyContent()` / `EmptyView()` 반환 |
| 이전 OS 대상으로 분기가 매우 많은 Chart | 별도 `@ChartContentBuilder` 함수로 분리 |

```swift
// ShapeStyle overload 충돌 회피
Text("Example")
    .overlay { Color.orange.opacity(0.2) }

// 이름 충돌 해소
SwiftUI.Color.clear
```

`TupleContent`의 지원 OS보다 이전 버전을 대상으로 한다면 `TupleView`를 명시적으로 구성하는 대안이 있다. Chart 문제는 TN3211에서 이전 OS 배포 대상의 약 10개 이상 분기를 가진 경우로 설명한다. 모든 `ViewBuilder`를 일괄 수정해야 하는 것은 아니다.

출처: [TN3211](https://developer.apple.com/documentation/technotes/tn3211-resolving-swiftui-source-incompatibilities-for-state-and-contentbuilder)

## 🤖 Xcode 27 Agent skills (26:07–27:25)

세션은 SwiftUI Specialist Skill과 What's New in SwiftUI Skill을 소개한다. Coding Assistant에서 사용하거나 외부 도구로 export한다.

```bash
xcrun agent skills export
```

## 📋 적용 및 검증 체크리스트

아래는 세션과 공식 문서를 바탕으로 구성한 검증 항목이며, Apple 원문 체크리스트를 인용한 것이 아니다.

- [ ] Xcode 27 빌드 후 새 Liquid Glass와 비활성 창 표현 확인
- [ ] Live Preview에서 iPhone 앱의 가로/세로 리사이징 및 좁은 폭 확인
- [ ] Toolbar의 필수 동작, 우선순위, overflow 정책 분리
- [ ] Navigation bar 축소 시 콘텐츠 및 safe area 검증
- [ ] 문서의 read/write snapshot과 live model 분리
- [ ] 변경 파일만 저장되는지, 새 문서의 첫 저장도 정상인지 확인
- [ ] 파일 접근 coordination, undo/redo, autosave, export 검증
- [ ] 재정렬 시 UI 순서와 원본 배열 순서 일치 확인
- [ ] List 외 swipe actions, 연속 row 조작, 삭제 확인 테스트
- [ ] HTTP 캐시 헤더 및 custom URLSession 설정 점검
- [ ] Observable 클래스의 불필요한 초기화가 제거되는지 측정
- [ ] State의 초기화 순서 및 중복 초기값 확인
- [ ] TN3211에 나온 overload, TupleView, MapKit, Charts 관련 빌드 오류 점검
- [ ] 최신 OS뿐 아니라 기존 배포 대상 OS에서도 회귀 테스트

## 🔗 관련 자료

- [WWDC26 — What’s new in SwiftUI](https://developer.apple.com/videos/play/wwdc2026/269/)
- [Modernize your UIKit app](https://developer.apple.com/videos/play/wwdc2026/278/)
- Code-along: Build powerful drag and drop in SwiftUI (공식 세션 Related Videos)
- [Document](https://developer.apple.com/documentation/swiftui/document)
- [WritableDocument](https://developer.apple.com/documentation/swiftui/writabledocument)
- [DocumentWriter](https://developer.apple.com/documentation/swiftui/documentwriter)
- [Updating your document-based app](https://developer.apple.com/documentation/swiftui/updating-your-document-based-app)
- [Handling advanced document scenarios](https://developer.apple.com/documentation/swiftui/handling-advanced-document-scenarios)
- [State()](https://developer.apple.com/documentation/swiftui/state())
- [ContentBuilder](https://developer.apple.com/documentation/swiftui/contentbuilder)
- [TN3211](https://developer.apple.com/documentation/technotes/tn3211-resolving-swiftui-source-incompatibilities-for-state-and-contentbuilder)

