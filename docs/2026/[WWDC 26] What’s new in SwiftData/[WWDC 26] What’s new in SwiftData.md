# WWDC26 — What’s new in SwiftData

- Session: 274
- Source: https://developer.apple.com/videos/play/wwdc2026/274/
- Speaker: Thomas (SwiftData Engineering)
- 기준: Apple 공식 transcript / Code
- 범위: Apple 2027 releases (발표 표기)

## 🧭 세션 구성

| 시간 | 주제 |
|---|---|
| 0:00 | Introduction |
| 0:53 | Sectioning your fetches |
| 2:56 | Using custom types |
| 6:26 | Observing data stores with ResultsObserver |
| 9:41 | Observing history with HistoryObserver |
| 12:20 | Next steps |

## 🎯 한 줄 요약

SwiftData의 조회·저장·변경감지가 확장된다. 그룹화된 UI, 외부 Codable 타입 저장, SwiftUI 밖의 조회결과 관찰, persistent history 기반 동기화를 지원한다.

## 🗂️ Sectioned fetching — SampleTrips

목적지별 여행 그룹화: `sectionBy`에 String KeyPath를 전달한다. `trips`는 여전히 `[Trip]`이고, `_trips.sections`로 그룹에 접근한다. `section.id`는 목적지이며 section 자체는 모델 컬렉션이다.

```swift
// 설명용 재구성: Trip, TripListItem은 기존 앱 모델/UI
struct GroupedTrips: View {
    @Query(sort: \Trip.startDate, sectionBy: \.destination)
    private var trips: [Trip]

    var body: some View {
        List {
            ForEach(_trips.sections) { group in
                Section(group.id) {
                    ForEach(group) { item in
                        TripListItem(trip: item)
                    }
                }
            }
        }
    }
}
```

> 원문 차이: Code 탭의 내부 반복은 `ForEach(trips)`이나 transcript는 현재 section을 순회하라고 설명한다. 위 예제는 후자를 따른다.

## 📦 Custom types — Codable escape hatch

`MKMapItem.Identifier`는 외부 클래스여서 SwiftData가 스키마를 추론하지 못한다. `.codable`은 타입 자체에 직렬화를 위임한다.

```swift
// 설명용 모델 프로퍼티 발췌
@Attribute(.codable)
var mapItemIdentifier: MKMapItem.Identifier?
```

| 항목 | 일반 SwiftData 모델/지원 값 타입 | `.codable` |
|---|---|---|
| 저장 | 스키마 기반 | 인코딩된 표현 |
| Predicate | 지원 타입에서 가능 | 내부 값 불투명 |
| SortDescriptor | 지원 타입에서 가능 | 불가 |
| 타입 구조 변경 | 스키마 마이그레이션 대상 가능 | 자체 변경으로 마이그레이션 미발생 |
| 호환성 | 모델링/마이그레이션 | Codable의 양방향 호환성 |

자체 타입은 일반 모델링 우선; 외부 타입에 한해 우회 수단으로 고려한다. 좌표 및 표시용 destination과 식별자를 분리한다.

## 🔭 ResultsObserver — SwiftUI 밖의 조회결과

`@Query`는 SwiftUI에서 우선 사용한다. `ResultsObserver`는 Swift Observation으로 같은 조회 패턴(필터링·정렬·섹션)을 뷰 밖에 제공한다.

```text
ModelContext → ResultsObserver → Observation → derived state
```

SampleTrips의 지도 카메라: 여행 삭제 → 결과 갱신 → 지도 bounds 재계산.

```swift
// 설명용 발췌: @MainActor 컨트롤러의 초기화 과정
let source = try ResultsObserver<Trip, Never>(modelContext: context)
// source는 컨트롤러에 보관
tracking = withContinuousObservation(options: [.didSet]) { [weak self] _ in
    guard let self else { return }
    self.bounds = self.calculateBounds(trips: source.results)
}
```

- `Never`: 세션의 비섹션 조회 예제.
- `ObservationTracking.Token`: 관찰 수명 동안 보관.
- `.didSet`: 변경된 결과 기반 파생 상태 계산.

## 🕰️ HistoryObserver — persistent history

저장마다 변경내용·출처·고유 token을 담은 transaction이 기록된다. `HistoryObserver.eventCounter` 증가를 관찰한 뒤 `ModelContext.fetchHistory`로 실제 이력을 조회한다. 모델 타입과 transaction author 필터를 지원한다.

```text
Save → History transaction → eventCounter → fetchHistory → sync
```

```swift
// 설명용 발췌: 동기화 객체의 관찰 시작 부분
let history = try HistoryObserver(
    authors: ["App"],
    modelContainer: container
)
// history와 tracking은 동기화 객체에 보관
tracking = withContinuousObservation(options: .didSet) { [weak self] _ in
    _ = history.eventCounter
    self?.processChanges()
}
```

`App` author만 관찰하는 예제는 서버에서 받은 변경을 다시 서버에 전송하는 순환을 방지하려는 구성이다. `eventCounter`는 transaction token이나 변경 목록이 아니다.

## ⚖️ 관찰 방식 선택

| 요구 | API | 관찰 대상 |
|---|---|---|
| SwiftUI 목록 | `@Query` | 조회 결과 |
| SwiftUI 그룹 목록 | `@Query(sectionBy:)` | 섹션 |
| 비-View 파생 상태 | `ResultsObserver` | 조회 결과 |
| 서버/확장 동기화 | `HistoryObserver` | 이력 추가 |

## 📋 구현 점검표 — 정리용 테스트 제안

아래는 발표 내용을 적용할 때 확인할 테스트이며, 발표에서 완성된 구현을 제공한 항목은 아니다.

- [ ] 동일 목적지/상이한 목적지/빈 결과의 그룹 표시 확인
- [ ] 내부 반복이 전체 배열이 아닌 현재 그룹을 대상으로 하는지 확인
- [ ] 목적지 변경 및 삭제 후 그룹 이동/제거 검증
- [ ] `.codable` 사용 전 Predicate 및 정렬 요구 검토
- [ ] 이전 저장 데이터의 디코딩 및 버전 간 호환성 테스트
- [ ] Observer와 tracking token의 수명 검증
- [ ] 지도 초기값 및 삽입·삭제 후 파생 상태 테스트
- [ ] History 조회 진행 위치를 별도로 관리하는 동기화 설계 검토
- [ ] 서버 변경의 재전송 방지 및 오류 후 재시도 테스트

## 🧠 핵심 메시지

조회결과 관찰과 변경이력 관찰은 서로 다른 목적이다. 외부 타입 저장은 조회 능력과의 절충이다.

## 🔗 함께 보면 좋은 자료

- [What’s new in SwiftData — WWDC26](https://developer.apple.com/videos/play/wwdc2026/274/)
- [SwiftData](https://developer.apple.com/documentation/swiftdata)
- Code-along: Add persistence with SwiftData (WWDC26, 공식 페이지 관련 영상)
- Track model changes with SwiftData history (WWDC24, 공식 페이지 관련 영상)

---
작성 범위: 공식 transcript 및 Code를 기반으로 요약했다. 코드 블록은 독립 실행 프로젝트가 아니라 설명용 재구성/발췌이며 실제 SDK 컴파일은 검증하지 않았다. 서버 동기화의 구체적 네트워크 프로토콜, 재시도 및 체크포인트 구현은 발표에서 제공하지 않는다.
