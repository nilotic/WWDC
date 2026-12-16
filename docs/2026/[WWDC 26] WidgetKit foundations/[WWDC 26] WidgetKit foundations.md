# WWDC26 — WidgetKit foundations

- **Session:** 277
- **Speaker:** Jonathan Long, System Experience Engineering
- **Source:** https://developer.apple.com/videos/play/wwdc2026/277/
- **작성 기준:** Apple 공식 전체 transcript 및 Code 섹션 4개
- **주제:** Widget Extension, Timeline, App Intents, Widget Family, Liquid Glass
- **보충 자료:** Apple WidgetKit API 문서 (본문에서 구분)

---

## 🎯 한 줄 요약

WidgetKit의 핵심은 앱의 기능을 작은 화면에 그대로 복제하는 것이 아니라, 필요한 정보를 적절한 시점에 시스템이 표시하도록 준비하고, 사용자의 설정과 상호작용을 지원하는 것이다.

## 🧭 세션 구성

| 시간 | Chapter |
|---|---|
| 0:01 | Introduction |
| 1:03 | Fundamentals |
| 13:15 | Integrate with your app |
| 17:04 | Adapt with the system |

## 📖 발표 내용 요약

### Fundamentals

좋은 위젯의 세 가지 특성: Glanceable(빠르게 파악), Relevant(맥락에 적합), Personalizable(개인화).

Book Club 앱의 세 사례는 서로 다른 갱신 요구사항을 보여 준다.

| 위젯 | 목적 | Reload policy |
|---|---|---|
| Reading Goals | 시간대별 독서 독려 | `.atEnd` |
| Reading Schedule | 날짜별 독서 계획 | `.after(date)` |
| Reading Log | 책별 독서 진행 상황 | `.never` |

앱과 별도의 Widget Extension은 App Group의 공유 저장소를 이용한다. Timeline Entry로 SwiftUI 뷰를 구성하며, 시스템은 아카이브된 결과를 표시한다. Gallery에는 대표 Snapshot을, 데이터 로딩 전에는 동기적으로 생성 가능한 Placeholder를 제공한다.

새로운 `.systemExtraLargePortrait`는 visionOS 26에 이어 iOS·iPadOS·macOS 27로 확대된다. 동일 Provider와 데이터를 활용하되 크기별 뷰를 설계한다.

### Integrate with your app

`widgetURL`로 책 상세 화면에 연결한다. Reading Log는 최근 읽은 책을 기본값으로 설정하고, 각각 다른 책을 지정한 위젯을 여러 개 배치할 수 있다. 설정은 한두 항목으로 간결하게 유지한다. 독서 완료 동작은 App Intent 기반 Button으로 제공한다.

### Adapt with the system

Clear 모드에서 책 표지가 흰 사각형이 되는 문제는 `widgetAccentedRenderingMode(.fullColor)`로 해결한다. 실제 기기, Mac의 remote widget, CarPlay 등 제공되는 환경을 점검한다. Xcode Preview의 family·color scheme·rendering mode와 WidgetKit Developer Mode를 활용한다. 개발 모드에서는 reload budget 제약을 완화할 수 있다.

---

# 🏗️ WidgetKit 아키텍처와 구현

> 이하의 구현 해설과 예제는 위 발표 흐름을 바탕으로 Apple API 문서를 보충하고 독립적으로 재구성한 것이다. 발표 코드 전문이나 완성된 Book Club 프로젝트는 아니다.

## 프로세스와 데이터 흐름

```mermaid
flowchart TD
    A[Containing App] -->|Persist data| B[App Group storage]
    B --> C[Widget Extension / TimelineProvider]
    C --> D[TimelineEntry values]
    D --> E[SwiftUI Widget View]
    E --> F[System rendering]
    A -->|Request reload| G[WidgetCenter]
    G --> C
    F -->|Button or Toggle| H[App Intent]
    H --> B
```

### 각 구성 요소의 책임

| 구성 요소 | 책임 | 설계 시 피할 사항 |
|---|---|---|
| Containing App | 원본 데이터 관리 및 변경 저장 | 메모리에만 변경 사항 유지 |
| App Group | 프로세스 사이의 공유 데이터 | 앱 전용 sandbox에만 위젯 데이터 저장 |
| Widget Extension | 표시할 콘텐츠 준비 | 앱의 전체 화면 로직과 서비스 무조건 초기화 |
| TimelineProvider | 날짜별 화면 데이터 생성 | 모든 표시 시점에 네트워크 요청 필요하도록 설계 |
| TimelineEntry | 하나의 표시 상태 표현 | 뷰에서 누락 데이터를 다시 조회하도록 설계 |
| Widget View | 콘텐츠를 시각적으로 표현 | 지속 실행되는 `@State`에 핵심 데이터 의존 |
| App Intent | 사용자 동작 실행 | 저장 전에 성공 결과 반환 |

이 분리는 UIKit 앱에도 적용된다. Containing App을 SwiftUI로 전환할 필요는 없지만 위젯 콘텐츠는 SwiftUI로 정의한다.

## StaticConfiguration과 AppIntentConfiguration

| 구분 | StaticConfiguration | AppIntentConfiguration |
|---|---|---|
| 사용자 설정 | 별도 설정 없음 | Intent parameter를 이용 |
| Provider | `TimelineProvider` | `AppIntentTimelineProvider` |
| 데이터 결정 | 앱의 데이터 또는 공통 규칙 | 위젯 인스턴스의 설정값 |
| 적합한 예 | 현재 읽는 책, 오늘의 목표 | 선택한 책, 관심 목록 |

Reference: [Creating a widget extension](https://developer.apple.com/documentation/widgetkit/creating-a-widget-extension), [Making a configurable widget](https://developer.apple.com/documentation/widgetkit/making-a-configurable-widget)

## TimelineEntry 설계

다음 예제는 독서 목표를 나타내는 별도의 설명용 모델이다. `date`는 엔트리의 표시 기준 시점이고 나머지는 화면에 필요한 값이다.

```swift
import Foundation
import WidgetKit

struct ReadingEntry: TimelineEntry {
    let date: Date
    let title: String
    let pagesRead: Int
    let dailyTarget: Int
    let message: String
    let bookID: String
}
```

화면이 소비하는 형태로 값을 미리 정리해 두면 앱의 데이터베이스 스키마와 위젯 UI 사이의 결합도를 낮출 수 있다. 예를 들어 책의 전체 메타데이터 대신 제목, 표지 참조, 읽은 페이지 수를 전달한다. 사용자 설정이 있는 위젯이라면 엔트리가 어떤 책을 나타내는지도 명시한다.

## Placeholder, Snapshot, Timeline의 차이

| 요청 | 구현 메서드 | 데이터 전략 |
|---|---|---|
| Placeholder | `placeholder(in:)` | 즉시 반환 가능한 고정 데이터 |
| Snapshot | `getSnapshot(in:completion:)` | Gallery 미리보기 또는 현재 상태 |
| Timeline | `getTimeline(in:completion:)` | 실제 데이터와 미래 표시 시점 |

Placeholder를 로딩 중인 실제 데이터와 동일하게 만들 필요는 없다. 구조와 정보 밀도가 유사한 샘플로 구성한다. 미리보기에서는 사용자 데이터가 없는 설치 직후에도 위젯의 가치를 보여 주도록 설계한다.

## 📦 구현 예제: Reading Goals Widget

아래 코드는 SDK API의 관계를 설명하기 위해 새로 작성한 축소 예제다. 데이터는 고정된 샘플이며 실제 앱의 공유 저장소 연결, 오류 처리 및 타깃 설정을 추가해야 한다.

```swift
import SwiftUI
import WidgetKit

struct ReadingProvider: TimelineProvider {
    private func entry(at date: Date, message: String) -> ReadingEntry {
        ReadingEntry(
            date: date,
            title: "Reading List",
            pagesRead: 12,
            dailyTarget: 30,
            message: message,
            bookID: "sample-book"
        )
    }

    func placeholder(in context: Context) -> ReadingEntry {
        entry(at: .now, message: "Daily goal")
    }

    func getSnapshot(
        in context: Context,
        completion: @escaping (ReadingEntry) -> Void
    ) {
        completion(entry(at: .now, message: "Keep reading"))
    }

    func getTimeline(
        in context: Context,
        completion: @escaping (Timeline<ReadingEntry>) -> Void
    ) {
        let now = Date()
        let entries = [
            entry(at: now, message: "Start reading"),
            entry(at: now.addingTimeInterval(3600), message: "Take a reading break"),
            entry(at: now.addingTimeInterval(7200), message: "Check your progress")
        ]
        completion(Timeline(entries: entries, policy: .atEnd))
    }
}

struct ReadingWidgetView: View {
    let entry: ReadingEntry

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text(entry.title).font(.headline)
            Text(entry.message).font(.subheadline)
            ProgressView(
                value: Double(entry.pagesRead),
                total: Double(entry.dailyTarget)
            )
            Text("\(entry.pagesRead) / \(entry.dailyTarget) pages")
                .font(.caption)
        }
    }
}

struct ReadingWidget: Widget {
    static let kind = "ReadingGoals"

    var body: some WidgetConfiguration {
        StaticConfiguration(
            kind: Self.kind,
            provider: ReadingProvider()
        ) { entry in
            ReadingWidgetView(entry: entry)
                .containerBackground(for: .widget) {
                    Color.indigo.opacity(0.15)
                }
        }
        .configurationDisplayName("Reading Goals")
        .description("Track your daily reading progress.")
        .supportedFamilies([.systemSmall, .systemMedium])
    }
}
```

실제 Extension에는 `@main` 진입점이 필요하다. Xcode에서 생성한 Widget 또는 `WidgetBundle`의 진입점을 사용하고 중복된 `@main` 선언을 만들지 않는다.

`containerBackground(for: .widget)`으로 콘텐츠와 배경의 경계를 정의하면 다양한 placement에서 시스템이 배경을 처리할 수 있다. 화면을 단일 비트맵으로 만들어 전달하는 방식보다 콘텐츠와 배경을 분리하는 구성이 적합하다.

Reference: [Creating a widget extension](https://developer.apple.com/documentation/widgetkit/creating-a-widget-extension)

---

# ⏱️ Timeline reload 정책과 갱신 전략

## Entry advance와 Timeline reload는 서로 다르다

- Entry advance: 이미 준비한 다음 화면 상태로 전환.
- Reload: Provider를 호출해 새로운 Timeline을 생성.

예를 들어 오전 9시, 11시 30분, 오후 1시 데이터를 한 번에 제공했다면 매 시점마다 새로운 서버 요청을 만드는 설계가 필요하지 않다. 다음 데이터의 시점이 예측 가능한지 여부가 정책 선택의 기준이 된다.

| 상황 | 구현 | 고려할 점 |
|---|---|---|
| 다음 상태들의 시각을 예측 가능 | `Timeline(entries: entries, policy: .atEnd)` | 마지막 엔트리 이후 새 데이터 요청 |
| 계획 재계산 시점이 따로 존재 | `Timeline(entries: entries, policy: .after(nextRefresh))` | 지정 시점 이후 새 Timeline 요청 가능 |
| 사용자의 데이터 변경이 갱신 원인 | `Timeline(entries: entries, policy: .never)` | 앱의 변경 이벤트에 reload 연결 |

### `.after(_:)`와 날짜 경계

독서 계획처럼 하루 단위로 의미가 달라지는 기능은 단순히 24시간을 더하기보다 Calendar를 활용할 수 있다.

```swift
let now = Date()
let calendar = Calendar.current
if let nextDay = calendar.dateInterval(of: .day, for: now)?.end {
    let timeline = Timeline(entries: entries, policy: .after(nextDay))
    // completion(timeline)
}
```

위 `entries`는 Provider에서 준비한 배열을 가리킨다. 일광 절약 시간제와 시간대 변경이 있는 환경에서도 날짜 경계가 기대한 의미를 유지하는지 별도로 테스트한다.

**API 명칭 확인:** 발표에서는 `afterDate`라는 표현을 사용하지만 실제 `TimelineReloadPolicy`의 정적 메서드는 `after(_:)`다. `afterDate`를 그대로 Swift 메서드 이름으로 사용하지 않는다.

Reference: [TimelineReloadPolicy](https://developer.apple.com/documentation/widgetkit/timelinereloadpolicy)

## 앱에서 명시적으로 갱신 요청

```swift
WidgetCenter.shared.reloadTimelines(ofKind: ReadingWidget.kind)
```

모든 위젯에 영향을 주는 상태 변경이라면:

```swift
WidgetCenter.shared.reloadAllTimelines()
```

실무에서는 공유 데이터 저장이 성공한 다음 해당 kind의 reload를 요청하는 순서가 중요하다. `reloadTimelines(ofKind:)`는 동일 kind의 여러 인스턴스에 적용되므로 특정 인스턴스만을 갱신하는 메서드처럼 취급하지 않는다.

## Reload budget — 공식 문서 보충

Apple의 [Keeping a widget up to date](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date)는 다음 수치를 설명한다.

- 자주 보는 위젯은 일반적으로 하루 40~70회 refresh budget을 가진다.
- 대략 15~60분 간격에 해당하지만 고정 주기가 아니다.
- 엔트리는 가능하면 약 5분 이상의 간격으로 준비한다.
- 예산은 활성 위젯 인스턴스별로 관리되며 자정에 반드시 초기화되지 않는다.
- 앱 foreground 상태의 reload는 예산 계산에서 제외될 수 있지만, 발표에서 강조하듯 반복적인 요청이 항상 즉시 처리되는 것은 아니다.

정책의 Date는 정확한 실행을 보장하는 타이머가 아니라 reload 가능 시점이다. 서버 갱신을 모든 기기의 자정에 맞추면 요청이 집중될 가능성도 고려해야 한다.

### Live Activities와 구분

수명이 정해져 있고 진행 상태를 더 자주 전달해야 하는 경기, 배송 등의 경험은 Live Activities가 더 적합할 수 있다. 이 세션에서는 ActivityKit 구현을 다루지 않으며 관련 세션인 *Live Activities essentials*로 안내한다.

---

# 📐 Widget Family 및 플랫폼 적응

크기마다 데이터 소스를 새로 구축하기보다는 같은 엔트리를 화면에 맞게 표현하는 설계를 우선 검토한다.

```swift
struct AdaptiveReadingView: View {
    @Environment(\.widgetFamily) private var family
    let entry: ReadingEntry

    var body: some View {
        switch family {
        case .systemSmall:
            VStack {
                Text(entry.title).lineLimit(1)
                Text("\(entry.pagesRead) pages")
            }
        default:
            ReadingWidgetView(entry: entry)
        }
    }
}
```

### 새 family: systemExtraLargePortrait

기존 visionOS용 세로형 대형 family가 iOS, iPadOS, macOS 27에서도 지원된다. 이 크기를 대상으로 계획표, 긴 목록, 여러 날의 일정 같은 콘텐츠의 정보량을 재검토할 수 있다.

```swift
// OS 27을 deployment target으로 가정한 선언 예시
.supportedFamilies([.systemMedium, .systemLarge, .systemExtraLargePortrait])
```

구형 OS를 동시에 지원하는 앱은 family의 availability와 각 플랫폼의 지원 여부에 맞춰 목록을 구성해야 한다. 위 코드는 modifier 사용 형태를 설명하는 발췌 예제로 전체 Widget 선언은 아니다.

| 설계 대상 | 검증 질문 |
|---|---|
| Small | 가장 중요한 값이 바로 보이는가? |
| Medium | 핵심 값과 보조 정보를 함께 표시할 수 있는가? |
| Large / Extra Large | 정보가 늘어나는 대신 단순 여백만 증가하지 않는가? |
| Extra Large Portrait | 세로 공간을 목록이나 일정 표현에 효율적으로 활용하는가? |
| Mac remote / CarPlay | 입력 방식과 표시 환경이 달라져도 의미가 유지되는가? |

Reference: [Preparing widgets for additional platforms, contexts, and appearances](https://developer.apple.com/documentation/widgetkit/preparing-widgets-for-additional-contexts-and-appearances)

---

# 🔗 앱과 위젯 통합

## Deep Link

기본적인 위젯 탭은 앱으로 이동한다. 특정 객체를 표시할 때에는 앱의 첫 화면을 거치지 않고 해당 객체를 보여 주는 흐름을 설계할 수 있다.

```swift
ReadingWidgetView(entry: entry)
    .widgetURL(URL(string: "bookclub://reading/\(entry.bookID)"))
```

앱에 URL scheme을 등록하고 SwiftUI의 URL 수신 또는 UIKit의 scene URL 처리에서 목적지로 라우팅한다. 이 예제의 `bookID`는 URL에 안전한 식별자라고 가정한다. 실제 구현에서는 URLComponents 등을 사용하여 URL을 구성하고 입력값과 객체 존재 여부를 검증한다.

### 라우팅 테스트

| 상태 | 기대 동작 |
|---|---|
| 앱 종료 상태 | 앱 실행 후 올바른 상세 화면 표시 |
| 앱 foreground | 현재 UI에서 해당 화면으로 전환 |
| 삭제된 책 ID | 적절한 대체 화면 또는 안내 |
| 여러 위젯 인스턴스 | 각각 표시하는 객체와 목적지가 일치 |

Reference: [Linking to specific app scenes from your widget or Live Activity](https://developer.apple.com/documentation/widgetkit/linking-to-specific-app-scenes-from-your-widget-or-live-activity)

## ⚙️ Configurable Widget

사용자의 선택은 View의 로컬 상태가 아니라 configuration intent를 통해 모델링한다. `WidgetConfigurationIntent`는 선택 가능한 값을 정의하고 `AppIntentTimelineProvider`는 그 값을 전달받아 엔트리를 준비한다.

다음은 단순 카테고리 선택을 예로 든 독립적인 API 구성이다. 발표의 실제 Book Entity 구현을 복제한 코드는 아니다.

```swift
import AppIntents

enum ReadingCategory: String, AppEnum {
    case current
    case completed

    static var typeDisplayRepresentation: TypeDisplayRepresentation = "Reading Category"
    static var caseDisplayRepresentations: [Self: DisplayRepresentation] = [
        .current: "Current Books",
        .completed: "Completed Books"
    ]
}

struct ReadingConfiguration: WidgetConfigurationIntent {
    static var title: LocalizedStringResource = "Reading Preferences"

    @Parameter(title: "Category", default: .current)
    var category: ReadingCategory
}
```

Provider의 구조:

```swift
struct ConfigurableReadingProvider: AppIntentTimelineProvider {
    func placeholder(in context: Context) -> ReadingEntry {
        sampleEntry()
    }

    func snapshot(
        for configuration: ReadingConfiguration,
        in context: Context
    ) async -> ReadingEntry {
        loadEntry(for: configuration.category)
    }

    func timeline(
        for configuration: ReadingConfiguration,
        in context: Context
    ) async -> Timeline<ReadingEntry> {
        let entry = loadEntry(for: configuration.category)
        return Timeline(entries: [entry], policy: .never)
    }

    // sampleEntry()와 loadEntry(for:)는 앱에서 구현할 함수다.
}
```

Widget 쪽에서는 `AppIntentConfiguration(kind:intent:provider:content:)`으로 위 구성과 Provider를 연결한다. 실제 책 선택에는 `AppEntity` 및 EntityQuery를 이용하는 구성을 검토한다. 대상이 삭제되거나 접근할 수 없을 때의 동작도 정의한다.

Reference: [Making a configurable widget](https://developer.apple.com/documentation/widgetkit/making-a-configurable-widget)

## 🎛️ Interactive Widget — Button과 Toggle

표시되는 SwiftUI View는 계속 실행 중인 앱 화면이 아니다. 따라서 일반적인 앱 내부 버튼처럼 메모리의 상태를 변경하는 것으로 위젯 동작을 구현하지 않는다.

### 독서 완료 Intent의 개념 예제

```swift
struct CompleteChapterIntent: AppIntent {
    static var title: LocalizedStringResource = "Complete Chapter"

    @Parameter(title: "Book ID")
    var bookID: String

    init() {}

    init(bookID: String) {
        self.bookID = bookID
    }

    func perform() async throws -> some IntentResult {
        // 앱과 Extension이 접근 가능한 저장소에 완료 상태를 기록한다.
        // 실제 저장소 API와 오류 처리 구현 필요.
        return .result()
    }
}
```

```swift
Button(intent: CompleteChapterIntent(bookID: entry.bookID)) {
    Label("Complete chapter", systemImage: "checkmark")
}
```

이 코드에서 `perform()`은 동작 위치를 보여 주기 위한 스켈레톤으로 실제 완료 데이터를 저장하지 않는다. 프로덕션 구현에서는 성공 여부와 오류 상태를 저장 모델에 반영해야 한다.

공식 문서의 보충 설명에 따르면 Button 또는 Toggle의 Intent가 끝나면 시스템이 Timeline을 reload한다. 따라서 `perform()`이 반환하기 전에 필요한 비동기 저장 작업을 완료해야 한다. 일반 `AppIntent`는 기본적으로 Widget Extension 프로세스에서 실행될 수 있어 앱의 인메모리 객체만으로 처리할 수 없다.

Toggle은 현재 상태의 Bool 값과 Intent를 연결하고, Button은 일회성 동작에 사용한다. 화면 전환만 필요한 동작은 Intent보다 Link나 widgetURL을 사용한다.

Reference: [Adding interactivity to widgets and Live Activities](https://developer.apple.com/documentation/widgetkit/adding-interactivity-to-widgets-and-live-activities)

---

# 🎨 시스템 appearance와 Liquid Glass

## Rendering Mode의 검증

사용자가 선택한 Home Screen 스타일과 WidgetKit의 실제 렌더링 모드를 구분한다. Full Color, Tinted, Clear 스타일에서 위젯이 어떻게 표현되는지 확인한다. 시스템이 accent 그룹과 배경을 처리하므로 원본 이미지의 채색 방식은 앱 화면과 같지 않을 수 있다.

### 표지 이미지의 예외 처리

독서 위젯의 책 표지처럼 원본 이미지 자체가 콘텐츠 식별에 중요한 경우, 이미지 수준에서 색상 보존을 명시할 수 있다.

```swift
struct ReadingCover: View {
    let assetName: String

    var body: some View {
        Image(assetName, bundle: .main)
            .resizable()
            .widgetAccentedRenderingMode(.fullColor)
            .scaledToFit()
    }
}
```

`widgetAccentedRenderingMode`는 Image에 적용하는 modifier이므로 `resizable()`처럼 Image를 반환하는 작업을 먼저 수행한다. 원본 색상을 유지할 필요가 있는 이미지에 적용하고 나머지 UI는 시스템 스타일과 어울리는지 확인한다.

Reference: [Optimizing your widget for accented rendering mode and Liquid Glass](https://developer.apple.com/documentation/widgetkit/optimizing-your-widget-for-accented-rendering-mode-and-liquid-glass)

## 🧪 테스트 매트릭스

| 테스트 축 | 최소 시나리오 | 검증할 결과 |
|---|---|---|
| Timeline | 첫 실행 / 마지막 entry / reload 지연 | 오래된 화면, 빈 화면 대응 |
| 데이터 | 미설치 상태 / 초기 데이터 / 삭제 / 저장 오류 | 의미 있는 fallback |
| 설정 | 기본값 / 변경 / 두 개 이상의 인스턴스 | 각 인스턴스의 올바른 콘텐츠 |
| Interaction | Button / Toggle / 빠른 반복 탭 | 저장 결과 및 재표시 일치 |
| Deep link | Cold launch / warm launch | 정확한 콘텐츠 목적지 |
| Size | 지원하는 모든 family | 잘림, 과도한 여백, 정보 밀도 |
| Appearance | Full Color / Tinted / Clear | 이미지 식별, 대비, 배경 |
| Placement | iPhone / iPad / Mac / 지원 CarPlay 환경 | 해당 환경의 조작 방식 |
| Budget | Developer Mode 켬 / 끔 | 개발 조건에만 의존하지 않는 갱신 |

Developer Mode는 개발 과정에서 확인을 쉽게 하지만 실제 사용자와 동일한 스케줄링을 검증하는 환경은 아니다. 최종 점검에는 정상적인 시스템 제약을 적용한 실제 기기를 포함한다.

---

# 🔍 공식 Code 섹션 검토

발표 페이지에는 다음 네 가지 예제가 있다. 이 문서는 원문 전체를 복제하지 않고 독립 예제로 API 관계를 재구성했다.

| 시간 | 공식 예제 | 확인 포인트 |
|---|---|---|
| 3:50 | DailyReadingGoalWidget | `StaticConfiguration`, `containerBackground` |
| 12:25 | Supported Families | `.supportedFamilies` |
| 14:03 | Adding deep links | `widgetURL` |
| 18:17 | Accented rendering mode | `.widgetAccentedRenderingMode(.fullColor)` |

### 원문과 재구성 예제의 차이

- 공식 deep link 코드의 `book.bookID`는 해당 closure 안에서 별도로 정의되지 않는다. 공개된 스니펫만으로는 상위 scope가 명확하지 않으므로 설명용 예제는 `entry.bookID`를 사용했다.
- 공식 표지 코드의 `Image(imageName: bundle: .main)`은 일반적인 SwiftUI Image initializer 형태와 다르다. 예제는 `Image(assetName, bundle: .main)`으로 재구성했다. 커스텀 initializer 존재 여부는 발표 페이지에서 확인되지 않는다.
- `afterDate`는 transcript의 표현이며 실제 API는 `.after(_:)`임을 별도로 확인했다.
- `DailyReadingGoalProvider`, `DailyReadingGoalView`, `Background`, 실제 Book 모델 등의 원본 전체 구현은 공개 Code 섹션에 포함되어 있지 않다. 동일한 소스 프로젝트로 복원했다고 주장하지 않는다.

---

# 📋 구현 체크리스트

## Foundation
- [ ] Widget Extension target 및 진입점을 확인한다.
- [ ] Widget kind를 안정적인 식별자로 정의한다.
- [ ] 앱과 Extension의 App Group entitlement 및 공유 데이터 저장 위치를 맞춘다.
- [ ] TimelineEntry의 표시 데이터가 충분한지 점검한다.
- [ ] Placeholder에 파일 또는 네트워크 I/O가 없는지 확인한다.
- [ ] 신규 사용자에게도 의미 있는 gallery preview를 제공한다.

## Update strategy
- [ ] 예상 가능한 콘텐츠 변경 시각을 Timeline으로 표현한다.
- [ ] `.atEnd`, `.after(_:)`, `.never` 중 적절한 정책을 선택한다.
- [ ] 공유 데이터 변경 완료 후 필요한 kind만 reload한다.
- [ ] reload 지연 및 기존 데이터 표시 상황에 대응한다.
- [ ] 실시간 진행 경험에는 Live Activities가 더 적합한지 검토한다.

## Integration
- [ ] Deep link의 객체 식별자와 URL routing을 검증한다.
- [ ] Configuration Intent에 의미 있는 기본값을 제공한다.
- [ ] 서로 다른 설정으로 추가한 여러 위젯을 테스트한다.
- [ ] Button/Toggle의 Intent가 필요한 데이터를 기록하고 종료하는지 확인한다.
- [ ] 앱 종료 상태에서 Intent를 실행해 검증한다.

## Adaptation
- [ ] 지원 family를 선언하고 각 family의 콘텐츠 밀도를 검토한다.
- [ ] OS 27의 `systemExtraLargePortrait` 지원 필요성을 검토한다.
- [ ] `containerBackground`를 사용해 위젯 배경을 구분한다.
- [ ] Full Color, Tinted, Clear 스타일을 실제 기기에서 비교한다.
- [ ] Mac remote widget 및 지원되는 추가 placement를 확인한다.
- [ ] Developer Mode를 끈 상태에서 실제 갱신을 검증한다.

---

# 🧠 핵심 메시지

위젯은 앱과 동일한 실행 모델을 갖는 축소 화면이 아니다. 데이터를 준비하는 과정과 시스템이 이를 표시하는 과정, 사용자의 동작을 처리하는 과정을 분리해 설계해야 한다. 개발 과정에서는 각 위젯의 콘텐츠 변화 원인에 맞는 Timeline 정책, 사용자의 선택에 따른 구성, 시스템 appearance에 맞는 표현을 각각 검증하는 것이 중요하다.

# 🔗 함께 보면 좋은 세션과 자료

- [WWDC26 — WidgetKit foundations](https://developer.apple.com/videos/play/wwdc2026/277/)
- [WWDC26 — Live Activities essentials](https://developer.apple.com/videos/play/wwdc2026/223/)
- WWDC25 — What's new in widgets
- WWDC23 — Bring widgets to life
- WWDC23 — Explore enhancements to App Intents
- WWDC21 — Principles of great widgets
- [WidgetKit documentation](https://developer.apple.com/documentation/widgetkit/)
- [TimelineProvider](https://developer.apple.com/documentation/widgetkit/timelineprovider/)
- [TimelineReloadPolicy](https://developer.apple.com/documentation/widgetkit/timelinereloadpolicy)
- [Widget design — HIG](https://developer.apple.com/design/human-interface-guidelines/widgets)

**검증 범위:** 공식 세션 전체 transcript와 공개 Code 섹션을 확인했다. API 설명은 관련 공식 문서를 참고했다. 설명용 Swift 스니펫은 실제 Xcode 27 SDK에서 빌드하거나 기기에서 실행하지 않았으며, 생략된 공유 저장소와 앱 라우팅 구현은 별도 작성이 필요하다.
