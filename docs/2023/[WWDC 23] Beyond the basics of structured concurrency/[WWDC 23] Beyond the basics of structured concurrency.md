# Beyond the basics of structured concurrency

- WWDC23 · Session 10170
- Swift Concurrency · Swift 5.9 · Task Groups · Swift on Server
- [Apple Developer 공식 영상 (한국어)](https://developer.apple.com/kr/videos/play/wwdc2023/10170/)
- [Apple Developer 공식 영상 (영어)](https://developer.apple.com/videos/play/wwdc2023/10170/)

<br>

## ✨ 개요

Swift의 Structured Concurrency는 단순히 여러 비동기 작업을 동시에 실행하는 문법이 아니다. 작업의 수명, 취소, 우선순위 및 실행 맥락을 부모-자식 관계로 구성하여 복잡한 비동기 코드를 추론하고 관리할 수 있도록 하는 모델이다.

이 세션은 여러 작업으로 구성되는 수프 조리 과정을 예제로 삼아 Task Tree를 설명하고, 이를 서버에서 실행되는 다수의 요청을 관리하는 구조로 확장한다.

주요 내용은 다음과 같다.

- Task Tree를 기반으로 한 자동 취소 전파와 우선순위 상승
- 실행 중인 작업과 일시 중단된 작업에서의 협력적 취소 처리
- TaskGroup의 동시 실행 작업 수 제한
- Swift 5.9에서 소개된 DiscardingTaskGroup을 통한 리소스 관리
- Task-local values의 상속, 범위 및 중첩 바인딩
- SwiftLog의 MetadataProvider를 이용한 맥락 기반 로깅
- Swift Distributed Tracing을 이용한 분산 시스템의 실행 관계 분석

**핵심은 개별 Task를 만드는 것보다 작업 사이의 관계를 명확하게 표현하는 것이다.**

이 문서는 WWDC23의 공식 자막, 챕터 및 코드 섹션을 바탕으로 정리한 것이다. 아래 Swift 예제는 세션의 패턴을 독립적인 예제로 재구성한 것이며, 원본 시연 앱 전체를 제공하는 것은 아니다.

<br>

## 🌳 Structured Concurrency와 Task Tree (0:56–3:44)

### 구조화된 작업과 비구조화된 작업

Swift의 async/await는 비동기 함수가 중단되었다가 재개되는 지점을 표현한다. 그러나 async 함수 호출이 항상 새로운 Task를 생성하는 것은 아니다.

동시에 실행할 새로운 작업을 만들 때에는 async let, TaskGroup, Task, Task.detached 등의 방법을 선택할 수 있다.

| 구분 | async let | TaskGroup | Task { } | Task.detached { } |
| --- | --- | --- | --- | --- |
| 구조화된 작업 | O | O | X | X |
| 생성 작업 수 | 일반적으로 정적 | 실행 시 동적 | 개별 생성 | 개별 생성 |
| 수명 | 선언된 범위 안 | 그룹 범위 안 | 독립적 | 독립적 |
| 부모 취소 자동 전파 | O | O | X | X |
| Task-local 값 | 상속 | 상속 | 생성 시 상속 | 기본적으로 상속하지 않음 |
| 우선순위 | 기본적으로 부모 상속 | 기본적으로 부모 상속 | 현재 맥락 활용 | 명시적 선택 가능, 2023년 모델에서 부모 맥락을 자동 상속하지 않음 |
| 결과 수집 | 바인딩을 await | next(), 비동기 반복 등 | handle.value | handle.value |

Task { }는 현재 actor 문맥과 task-local 값 등에 접근할 수 있지만, 그렇다고 호출한 Task의 구조화된 자식이 되는 것은 아니다. 취소 및 수명 관리는 별도로 고려해야 한다.

### 고정 개수 작업 — async let

예를 들어 프로필, 설정, 알림을 구하기 위해 각각 비동기 함수를 호출한다고 가정한다.

비구조화된 방식은 각 작업의 handle을 직접 관리한다.

```swift
func loadDashboard() async throws -> Dashboard {
    let profileTask = Task { try await fetchProfile() }
    let settingsTask = Task { try await fetchSettings() }
    let alertsTask = Task { try await fetchAlerts() }

    return try await Dashboard(
        profile: profileTask.value,
        settings: settingsTask.value,
        alerts: alertsTask.value
    )
}
```

동시에 시작할 작업 개수가 정해져 있다면 async let으로 의도를 표현할 수 있다.

```swift
func loadDashboard() async throws -> Dashboard {
    async let profile = fetchProfile()
    async let settings = fetchSettings()
    async let alerts = fetchAlerts()

    return try await Dashboard(
        profile: profile,
        settings: settings,
        alerts: alerts
    )
}
```

각 async let 바인딩은 별도의 자식 Task를 시작한다. 결과가 필요할 때 await하며, 세 작업의 실제 완료 순서는 정해져 있지 않다.

첫 번째 방식에서는 함수가 오류와 함께 종료되어도 아직 실행 중인 독립적인 Task가 계속 실행될 수 있다. 두 번째 방식에서는 구조화된 자식의 수명이 해당 범위에 제한되어 취소 및 종료를 더 쉽게 추론할 수 있다.

### 동적 개수 작업 — TaskGroup

입력 데이터의 개수에 따라 실행해야 하는 작업 수가 달라지는 경우에는 TaskGroup이 적합하다.

```swift
func fetchAll(_ ids: [Int]) async throws -> [Record] {
    try await withThrowingTaskGroup(of: Record.self) { group in
        for id in ids {
            group.addTask {
                try await fetchRecord(id)
            }
        }

        var records: [Record] = []
        for try await record in group {
            records.append(record)
        }
        return records
    }
}
```

TaskGroup을 순회할 때에는 등록 순서가 아니라 완료된 결과를 받아온다. 입력 순서가 필요한 경우 각 작업의 인덱스를 결과에 포함해 복원해야 한다. 이 예제의 Record, Dashboard 및 fetch 함수들은 설명을 위한 앱 고유 타입과 함수이다.

### Task Tree

```text
loadDashboard (부모)
├── fetchProfile
├── fetchSettings
└── fetchAlerts
    ├── fetchAlert(1)
    ├── fetchAlert(2)
    └── fetchAlert(3)
```

위 계층 관계가 구조화된 Task Tree이다. 실제로 별도의 자식 Task를 만드는 것은 async let과 TaskGroup이며, 단순한 async 함수 호출만으로 별도의 트리 노드가 생기는 것은 아니다.

### 수명과 범위의 정확한 의미

발표에서는 구조화된 작업이 범위를 벗어나지 않는다는 특성을 강조한다. 세부적으로는 두 API의 동작을 구분해야 한다.

- async let: 아직 await하지 않은 자식 Task는 범위 종료 시 취소되고 종료까지 기다린다.
- TaskGroup: 그룹의 본문이 정상적으로 반환하면 남은 Task의 완료를 기다린다. 정상 반환만으로 모든 자식에게 자동 취소를 요청하지는 않는다.
- ThrowingTaskGroup: 그룹 본문이 오류를 던져 종료되면 아직 실행 중인 자식을 취소하고 모두 종료할 때까지 기다린다.
- 부모 Task 자체를 취소하면 구조화된 자식으로 취소가 전파된다.
- 그룹 내 작업을 명시적으로 모두 취소하려면 group.cancelAll()을 호출한다.

따라서 구조화된 작업을 사용한다고 해서 임의의 시점에 함수가 즉시 종료되는 것이 아니다. 취소된 자식도 실제 실행을 마쳐야 부모가 그 범위를 벗어날 수 있다.

<br>

## 🛑 Task Cancellation — 협력적 취소 (3:44)

### 취소는 강제 종료가 아니다

Swift의 취소 메커니즘은 작업을 더 이상 계속할 필요가 없다는 상태를 전달한다. 자식 Task의 취소 상태는 자동 전파되지만 실행을 중단할지는 해당 작업과 호출하는 API의 구현에 달려 있다.

| API | 역할 |
| --- | --- |
| task.cancel() | 특정 Task에 취소 요청 |
| group.cancelAll() | 현재 및 이후에 추가되는 그룹 내 Task에 취소 상태 전달 |
| Task.isCancelled | 현재 Task의 취소 상태 확인 |
| Task.checkCancellation() | 취소 상태이면 CancellationError 발생 |
| group.addTaskUnlessCancelled() | 취소된 그룹에 불필요한 새 작업을 추가하지 않음 |

취소되기 전에 수행할 수 있는 최선의 결과를 반환해야 하는지, 오류를 던져 호출자에게 중단을 전달할지는 작업의 의미에 맞게 결정한다.

```swift
func processRecords(_ ids: [Int]) async throws -> [Record] {
    var records: [Record] = []

    for id in ids {
        try Task.checkCancellation()
        records.append(try await fetchRecord(id))
    }

    try Task.checkCancellation()
    return records
}
```

취소 확인 자체에는 await가 필요하지 않으므로 비동기 함수뿐 아니라 Task 내부에서 실행되는 동기 함수에서도 사용할 수 있다.

비용이 큰 연산 전이나 긴 루프의 적절한 경계에서 취소를 확인하여 필요 없어진 연산을 줄인다.

### Cancellation Race

취소 여부를 한 번 확인한 뒤, 그 결과가 함수 끝까지 유지된다고 가정해서는 안 된다. 검사가 끝난 직후에도 취소가 발생할 수 있기 때문이다.

```swift
try Task.checkCancellation()
let result = try await performRequest()
// 이 대기 중 취소가 발생했을 수 있다.
try Task.checkCancellation()
return result
```

마지막 검사를 추가해도 검사와 후속 상태 변경 사이의 경쟁 가능성이 완전히 없어지는 것은 아니다. 외부 상태를 변경하거나 UI에 결과를 반영할 때에는 결과의 유효성도 함께 관리해야 한다.

<br>

## 🔔 withTaskCancellationHandler — 중단된 작업의 취소 (5:26)

### Polling의 한계

Task.isCancelled 및 Task.checkCancellation()은 현재 실행 중인 코드가 직접 호출해야 동작한다. AsyncSequence의 next()에서 새로운 이벤트나 데이터가 들어오기를 기다리는 동안 Task가 일시 중단되어 있다면 직접 취소 상태를 검사할 기회가 없을 수 있다.

예를 들어 이벤트 스트림을 비동기로 소비하는 코드는 다음 요소가 도착할 때까지 대기할 수 있다.

```swift
for try await event in events {
    try Task.checkCancellation()
    try await handle(event)
}
```

AsyncSequence는 AsyncIteratorProtocol의 next()를 통해 값을 제공하고, nil을 반환하면 반복이 종료된다. 취소 이후 더 이상 이벤트가 발생하지 않는 상황에서도 기다림을 해제할 수 있는 설계가 필요하다.

### Cancellation Handler의 동작

```swift
try await withTaskCancellationHandler {
    try await operation()
} onCancel: {
    cancelUnderlyingOperation()
}
```

- operation: 실제로 수행하는 비동기 작업
- onCancel: 취소 시 외부 리소스에 취소를 전달하거나 상태를 변경하는 동기 처리
- 이미 취소된 Task에서 호출하면 onCancel이 operation 실행보다 먼저 호출되지만, operation 자체도 실행된다.
- 실행 도중 취소되면 onCancel이 operation과 동시에 실행될 수 있다.
- onCancel을 실행했다고 일시 중단된 operation이 자동으로 재개되거나 종료되는 것은 아니다.

### 취소 가능한 수신기 예제

```swift
protocol CancellableEventSource: Sendable {
    func receive() async throws -> Event?
    func cancel()
}

struct EventIterator {
    let source: any CancellableEventSource

    func next() async throws -> Event? {
        let source = self.source

        return try await withTaskCancellationHandler {
            try Task.checkCancellation()
            let event = try await source.receive()
            try Task.checkCancellation()
            return event
        } onCancel: {
            source.cancel()
        }
    }
}
```

이 예제에서 source.cancel()은 스레드 안전하며 중복 호출을 처리할 수 있어야 한다. 또한 대기 중인 receive()를 실제로 해제하거나 종료하는 동작을 자체적으로 제공해야 한다. Event와 수신기의 구체 구현은 앱에 맞게 정의한다.

단순히 취소 플래그만 변경하고 수신기가 플래그를 확인할 기회를 얻지 못하면 계속 대기할 수 있다. Continuation을 사용하는 구현에서는 완료와 취소가 경쟁해도 한 번만 재개되도록 상태를 관리해야 한다.

### Actor와 취소 처리의 차이

발표에서는 취소 핸들러와 AsyncSequence의 operation이 동시에 접근하는 단순한 상태 머신에 Swift Atomics를 적용한다. onCancel은 async 함수가 아니므로 actor-isolated 메서드를 직접 await할 수 없다.

다음처럼 별도의 비구조화 Task를 생성하는 접근은 취소 처리가 언제 실행될지에 대한 추가 문제를 만든다.

```swift
// 동기적인 취소 통지가 필요한 경우 적절하지 않을 수 있음
onCancel: {
    Task {
        await state.cancel()
    }
}
```

actor가 잘못된 방식이라는 의미는 아니다. actor는 앱의 복합 상태 관리에 적합하지만, 즉시 처리해야 하는 동기 취소 신호와 공유 상태에는 별도의 동기화 설계가 필요할 수 있다.

세션에서 언급한 대안은 Swift Atomics, Lock, DispatchQueue 등이다. 예를 들어 독립적인 Bool 취소 플래그는 다음과 같이 구성할 수 있다.

```swift
import Atomics

final class CancellationFlag: Sendable {
    private let cancelled = ManagedAtomic(false)

    var isCancelled: Bool {
        cancelled.load(ordering: .relaxed)
    }

    func cancel() {
        cancelled.store(true, ordering: .relaxed)
    }
}
```

여기서 relaxed ordering은 다른 공유 상태를 공개하거나 동기화하지 않는 독립된 플래그에 한정한 예시다. 실제 상태 머신에서 복수의 필드나 continuation의 정확한 종료를 보장하려면 그에 맞는 원자적 전이 또는 Lock 설계가 필요하다. Lock을 보유한 채 Task 취소 또는 continuation 재개를 수행하면 데드락이 발생할 수 있으므로 공식 API의 관련 주의사항을 확인한다.

<br>

## ⚡ Task Priority 및 Priority Inversion (8:36)

### 우선순위 상속

Task Priority는 작업의 중요도에 대한 정보이다. 구조화된 자식 Task는 생성 시 명시적으로 다른 우선순위를 지정하지 않으면 부모의 우선순위를 상속한다.

예를 들어 사용자 입력에 직접 대응하는 작업과 나중에 표시할 데이터를 미리 가져오는 작업은 긴급도가 다를 수 있다.

### Priority Inversion

높은 우선순위 Task가 낮은 우선순위 Task의 결과를 기다리는데, 낮은 우선순위 Task가 다른 작업에 밀려 실행되지 못하면 높은 우선순위 작업도 진행할 수 없게 된다.

Swift는 대기 관계를 고려해 필요할 때 낮은 우선순위 작업의 우선순위를 높인다. 이 상승은 구조화된 자식 작업에도 전파된다.

```text
낮은 우선순위의 작업 A
├── 자식 A1
└── 자식 A2

높은 우선순위의 작업 B가 A의 결과를 await
        ↓
A 및 구조화된 자식들의 우선순위 상승
```

TaskGroup의 다음 결과를 기다리는 상황에서는 어느 자식이 가장 먼저 완료될지 알 수 없으므로 해당 그룹 안의 자식들에 대한 우선순위 전파가 고려된다.

세션 기준으로 이미 상승한 Task의 우선순위는 해당 Task 수명이 끝날 때까지 유지된다. 임의로 우선순위를 다시 낮추는 방식은 제공되지 않는다.

### 중요한 제한

- 높은 우선순위를 지정한다고 실행 순서가 엄격하게 보장되는 것은 아니다.
- Task Priority는 특정 스레드에 작업을 배치하는 API가 아니다.
- Task의 동시 실행과 여러 CPU 코어에서의 실제 병렬 실행은 다르다.
- actor isolation, executor의 가용성, I/O 대기 등의 요인이 실제 실행에 영향을 준다.

<br>

## 🚦 TaskGroup의 동시 실행 개수 제한 (10:23)

### Task Explosion

TaskGroup을 사용하면 모든 입력을 개별 자식 작업으로 생성하기 쉽다. 그러나 수천 개의 작업을 미리 등록할 경우 작업 상태, 대기 중인 요청, 메모리 및 외부 서비스의 리소스 사용량이 증가할 수 있다.

동시 실행 작업 수를 제한하는 목적은 CPU 스레드 수를 직접 제어하는 것이 아니다. 네트워크 연결, 메모리, 파일 및 기타 외부 자원의 사용량을 관리하기 위한 것이다.

### Bounded Concurrency 패턴

세션은 먼저 설정한 수만큼 작업을 생성하고, 완료된 결과 하나를 소비할 때마다 새 작업 하나를 추가하는 방식으로 동시 작업 수를 제한한다.

```text
최대 동시 작업 수: 3

초기: A · B · C
B 완료 → D 추가: A · C · D
A 완료 → E 추가: C · D · E
D 완료 → F 추가: C · E · F
남은 데이터 없음 → 실행 중인 작업 완료 대기
```

일정한 크기의 배치를 통째로 기다리는 방식과 달리 기존 작업 하나가 완료되면 바로 다음 작업을 시작할 수 있다. 처리 시간이 서로 다른 작업에서 빈 슬롯을 효율적으로 활용할 수 있다.

### 결과 순서를 유지하는 일반화 예제

```swift
func concurrentMap<Input: Sendable, Output: Sendable>(
    _ inputs: [Input],
    limit: Int,
    transform: @escaping @Sendable (Input) async throws -> Output
) async throws -> [Output] {
    precondition(limit > 0)

    try Task.checkCancellation()

    return try await withThrowingTaskGroup(
        of: (Int, Output).self
    ) { group in
        var pending = inputs.enumerated().makeIterator()
        var completed: [(Int, Output)] = []
        completed.reserveCapacity(inputs.count)

        for _ in 0..<min(limit, inputs.count) {
            guard let (index, input) = pending.next() else { break }
            guard group.addTaskUnlessCancelled(operation: {
                try Task.checkCancellation()
                return (index, try await transform(input))
            }) else {
                throw CancellationError()
            }
        }

        while let result = try await group.next() {
            completed.append(result)
            try Task.checkCancellation()

            if let (index, input) = pending.next() {
                guard group.addTaskUnlessCancelled(operation: {
                    try Task.checkCancellation()
                    return (index, try await transform(input))
                }) else {
                    throw CancellationError()
                }
            }
        }

        try Task.checkCancellation()
        return completed
            .sorted { $0.0 < $1.0 }
            .map { $0.1 }
    }
}
```

```swift
let records = try await concurrentMap(ids, limit: 3) { id in
    try await fetchRecord(id)
}
```

부모 Task만 입력 iterator와 결과 배열을 수정하며, 자식 Task에는 해당 작업에 필요한 값을 전달한다. 이 방식은 자식 작업에서 부모의 변경 가능한 변수를 직접 캡처하는 것을 피한다.

이 예제는 세션의 리소스 제한 패턴에 입력 순서 복원과 취소 방어를 추가한 별도의 교육용 예제다. 입력 및 결과 전체를 배열로 보관하므로, 대용량 또는 무한 스트림에서 메모리 사용량을 제한하려면 결과를 순차적으로 소비하거나 스트리밍하는 별도의 설계가 필요하다.

### 오류 정책

일반 ThrowingTaskGroup은 자식의 오류를 수집하는 시점에 확인하고 처리할 수 있다. 오류를 그룹 밖으로 전파할 경우 남은 자식에게 취소가 전달된다.

일부 실패를 허용하거나 재시도가 필요한 작업은 오류를 처리할 정책을 별도로 정한다. 단순히 모든 자식이 종료되기를 기다리는 것만으로 오류가 반드시 호출자에게 전달되는 것은 아니다.

<br>

## 🧹 DiscardingTaskGroup — 결과가 필요 없는 작업 (12:22)

Swift 5.9에서 소개된 DiscardingTaskGroup은 개별 결과를 수집할 필요가 없는 구조화된 작업에 적합하다.

| 비교 항목 | 일반 TaskGroup | DiscardingTaskGroup |
| --- | --- | --- |
| 자식의 결과 | 수집 가능 | 개별 결과 없음 |
| 완료된 작업 | 결과를 소비할 때까지 관련 리소스가 유지될 수 있음 | 완료 시 그룹이 관련 리소스를 정리 |
| 결과 반복 | next(), for await 등 | 제공하지 않음 |
| 장시간 요청 처리 | 결과 소비 루프 필요 | 결과를 유지하지 않는 작업에 적합 |
| Throwing 버전의 자식 오류 | 소비하고 처리하거나 그룹 밖으로 전파 | 오류 발생 시 다른 자식 자동 취소 |

일반적인 TaskGroup<Void>도 결과 타입 자체는 Void이지만, 결과를 수집하지 않으면 완료된 작업과 관련된 리소스가 그룹 내부에 유지될 수 있다는 문제가 있다. DiscardingTaskGroup은 이 경우를 위해 결과가 필요 없다는 의도를 명시한다.

### API 종류

- withDiscardingTaskGroup
- withThrowingDiscardingTaskGroup
- DiscardingTaskGroup
- ThrowingDiscardingTaskGroup

### 여러 장기 실행 작업의 종료 제어 예제

```swift
enum ServiceStop: Error {
    case deadline
}

func runWorkers(
    workers: [Worker],
    duration: Duration
) async throws {
    do {
        try await withThrowingDiscardingTaskGroup { group in
            for worker in workers {
                group.addTask {
                    try await worker.run()
                }
            }

            group.addTask {
                try await Task.sleep(for: duration)
                throw ServiceStop.deadline
            }
        }
    } catch ServiceStop.deadline {
        // 의도한 종료 사유만 정상 종료로 처리
    }
}
```

이 패턴에서는 타이머 Task가 오류를 던지면 그룹에 남아 있는 작업들이 자동으로 취소된다. worker.run()은 해당 취소에 협력해야 한다. 예상하지 못한 다른 오류는 호출자에게 전달한다.

일반 ThrowingTaskGroup으로 먼저 완료되는 작업의 결과를 기다리고 cancelAll()을 호출하는 방식과 달리, ThrowingDiscardingTaskGroup은 자식 오류를 통한 sibling cancellation을 직접 지원한다.

### 선택 기준과 한계

- 개별 결과를 반환하고 싶으면 일반 TaskGroup을 사용한다.
- 개별 결과가 없으며 장시간 실행 중 완료된 작업의 상태를 빠르게 정리해야 하면 DiscardingTaskGroup이 적합하다.
- DiscardingTaskGroup도 모든 자식 Task가 종료할 때까지 범위를 벗어나지 않는다.
- 완료된 작업의 리소스 정리와 동시에 등록할 작업 수의 제한은 별개 문제다. DiscardingTaskGroup 자체에 자동 동시성 제한 기능이 있는 것은 아니다.

<br>

## 🧬 Task-local Values — 작업 범위의 실행 맥락 (13:53)

Task-local 값은 현재 Task 및 파생된 작업이 공통 맥락을 공유하도록 하는 메커니즘이다.

요청 ID, 사용자에게 노출되지 않는 추적용 ID, 현재 처리 단계처럼 명시적으로 모든 함수에 인자로 전달하기 번거로운 정보를 제공할 수 있다.

### 선언과 범위 바인딩

```swift
enum RequestContext {
    @TaskLocal static var requestID: String?
    @TaskLocal static var stage: String?
}
```

정적 프로퍼티로 선언하지만 일반 static var처럼 직접 대입하지 않는다. 프로퍼티 래퍼의 projected value를 사용하여 값이 필요한 범위를 정의한다.

```swift
await RequestContext.$requestID.withValue("REQ-42") {
    await processRequest()
}
```

processRequest() 및 이 범위에서 생성된 구조화된 자식 작업들은 해당 requestID를 조회할 수 있다. 바인딩 범위를 벗어나면 호출자의 기존 값으로 돌아간다. 값이 바인딩되지 않았을 때는 기본값을 사용하며, Optional의 nil은 맥락 부재를 표현하기에 편리하다.

### 값 검색 및 Shadowing

```swift
await RequestContext.$stage.withValue("request") {
    print(RequestContext.stage ?? "-") // request

    await RequestContext.$stage.withValue("database") {
        await queryDatabase()
        print(RequestContext.stage ?? "-") // database
    }

    print(RequestContext.stage ?? "-") // request
}
```

같은 key에 대해 내부 범위에서 새로운 값을 바인딩하면 이전 값을 덮어쓰는 것이 아니라 해당 범위에서 가린다. 범위를 벗어나면 원래의 값이 다시 관찰된다.

개념적으로 자식은 자신에게 설정된 값이 없으면 상위 맥락의 값을 검색한다. Swift 런타임은 이러한 조회를 최적화한다.

### 구조화된 작업 및 비구조화된 작업과의 관계

```swift
func inspectContexts() async {
    await RequestContext.$requestID.withValue("REQ-42") {
        let regular = Task {
            RequestContext.requestID
        }

        let detached = Task.detached {
            RequestContext.requestID
        }

        print(await regular.value ?? "-")  // REQ-42
        print(await detached.value ?? "-") // -

        await withTaskGroup(of: String?.self) { group in
            group.addTask {
                RequestContext.requestID
            }
            if let value = await group.next() {
                print(value ?? "-")
            }
        }
    }
}
```

Task { }도 생성 시 task-local 값을 상속한다는 점이 중요하다. 하지만 그 Task의 수명은 구조화되지 않으므로 바인딩 범위보다 오래 살아남을 수 있다.

Task.detached는 현재 task-local 맥락을 자동 상속하지 않는다. 필요한 값은 명시적으로 전달하고 detached Task 안에서 다시 바인딩해야 한다.

### Thread-local과의 차이

Swift의 비동기 작업은 suspension point 전후에 같은 스레드에서 재개된다는 보장이 없다. 따라서 Task 중심의 실행 맥락에는 Thread-local 저장소보다 Task-local 값이 적합하다.

Task-local 값은 실행 맥락의 전달 수단이지 공유 가변 상태를 자동으로 안전하게 만드는 수단은 아니다. 저장하는 데이터의 Sendable 제약과 동시 접근 안전성은 별도로 고려한다.

<br>

## 📝 SwiftLog 및 MetadataProvider (16:58–18:58)

### 요청 맥락을 모든 로그에 전달하기

서버가 여러 요청을 동시에 처리할 때 로그 메시지 자체만으로 특정 요청의 흐름을 추적하기 어려울 수 있다. 모든 함수에 요청 ID를 전달하고 로그마다 동일한 메타데이터를 반복해서 작성하면 누락이나 잘못된 정보 기록의 가능성이 커진다.

SwiftLog는 여러 로깅 백엔드를 사용할 수 있는 공통 API이다. Apple 플랫폼에서 직접 로그를 기록할 때에는 세션이 권장하는 OSLog도 함께 고려한다.

SwiftLog 1.5의 MetadataProvider는 로깅 시점에 맥락으로부터 메타데이터를 제공할 수 있도록 한다.

### Task-local 값 기반 메타데이터

```swift
import Logging

let requestMetadata = Logger.MetadataProvider {
    var fields: Logger.Metadata = [:]

    if let requestID = RequestContext.requestID {
        fields["request.id"] = .string(requestID)
    }

    return fields
}

let stageMetadata = Logger.MetadataProvider {
    guard let stage = RequestContext.stage else {
        return [:]
    }
    return ["request.stage": .string(stage)]
}

let provider = Logger.MetadataProvider.multiplex([
    requestMetadata,
    stageMetadata
])

LoggingSystem.bootstrap(
    StreamLogHandler.standardOutput,
    metadataProvider: provider
)

let logger = Logger(label: "RequestService")
```

MetadataProvider.multiplex를 사용하면 각각의 책임에 따라 구성한 여러 공급자를 결합할 수 있다. 로깅 시스템의 bootstrap은 프로세스 초기화 시 한 번 수행한다.

```swift
await RequestContext.$requestID.withValue("REQ-42") {
    logger.info("Request started")

    await RequestContext.$stage.withValue("database") {
        logger.info("Fetching records")
        await queryDatabase()
    }

    logger.info("Request finished")
}
```

개념적인 출력은 다음과 같다. 실제 형식은 선택한 로깅 백엔드에 따라 달라진다.

```text
INFO request.id=REQ-42 Request started
INFO request.id=REQ-42 request.stage=database Fetching records
INFO request.id=REQ-42 Request finished
```

맥락 정보를 로그 호출에서 반복적으로 작성하지 않아도 되므로 비즈니스 로직과 로그 메타데이터 생성을 분리할 수 있다. 개인정보나 인증 정보를 task-local 값과 로그 메타데이터에 저장하지 않도록 필요한 필드의 범위를 제한해야 한다.

<br>

## 🕸️ Swift Distributed Tracing — 분산 실행 추적 (18:58–23:38)

### 로컬 프로파일링과 서버의 차이

Apple 플랫폼에서는 Instruments의 Swift Concurrency 도구를 통해 Task의 관계와 실행을 분석할 수 있고, HTTP Traffic 도구를 통해 네트워크 요청을 관찰할 수 있다.

그러나 클라이언트가 서버 응답을 기다리는 시간만 보여주는 프로파일로는 서버 내부에서 어떤 연산이 오래 걸렸는지 직접 확인할 수 없다. 여러 서비스에 걸쳐 연결된 실행 범위를 추적할 수 있어야 한다.

Swift Distributed Tracing은 Task-local 맥락 전달과 분산 트레이싱을 위한 API를 제공한다. OpenTelemetry 생태계와 연계된 추적 백엔드 및 도구를 활용할 수 있으며, 세션에서는 Zipkin과 Jaeger가 예시로 등장한다.

### Trace, Span, Attributes

| 용어 | 의미 |
| --- | --- |
| Trace | 하나의 논리적 요청이 여러 작업 또는 서비스로 이어지는 전체 흐름 |
| Span | 이름과 시작·종료 시간 등을 갖는 특정 실행 구간 |
| Trace ID | 같은 Trace에 속하는 Span들을 연관시키는 식별자 |
| Parent Span | 상하위 실행 관계를 표현하는 상위 Span |
| Attributes | 해당 Span의 추가 맥락 및 메타데이터 |

Span은 전체 함수뿐 아니라 함수 안의 특정 처리 구간에도 적용할 수 있다. 로그와 달리 실행 구간의 시간과 작업 간 관계를 함께 표현할 수 있는 것이 중요하다.

### withSpan 사용

```swift
import Tracing

func loadSummary(for requestID: String) async throws -> Summary {
    try await withSpan(#function) { span in
        span.attributes["request.id"] = requestID

        async let profile = fetchProfile()
        async let records = fetchRecords()

        let summary = try await Summary(
            profile: profile,
            records: records
        )
        return summary
    }
}
```

세션에서는 변동하는 식별자를 매번 span 이름에 넣는 대신, 간결하고 일관된 이름과 별도의 span attributes를 사용하는 방식을 설명한다. 예를 들어 함수 이름과 요청 ID를 분리하면 같은 종류의 작업을 분석하기 쉽다.

withSpan은 해당 실행 구간을 계측한다. 라이브러리와 추적 시스템을 구성하면 작업이 던진 오류 및 구간별 성능 정보도 추적하는 데 활용할 수 있다.

### 여러 서비스 간 관계

```text
Trace: Request 42
└── Gateway /summary
    ├── Profile Service
    │   └── Database Query
    └── Records Service
        ├── Database Query
        └── Format Response
```

서버 내부 로직을 별도 서비스로 이동할 때에도 추적 맥락을 네트워크 경계를 넘어 전파하면 서로 다른 프로세스에서 생성된 Span을 동일한 Trace로 묶을 수 있다.

Task-local은 프로세스 내부에서 자연스럽게 맥락을 전달할 수 있지만, 그것만으로 다른 서버에 해당 값이 자동 전송되는 것은 아니다. 네트워크 계층에서 trace context를 요청에 삽입하고 수신 측에서 추출하는 HTTP/RPC 계측 및 tracer/exporter 설정이 전제된다.

가능하다면 클라이언트와 서버, 서비스 간 호출을 모두 계측하여 전체 실행 흐름을 파악한다.

### Observability 활용

- 요청 내부에서 실제로 시간이 오래 걸리는 작업 확인
- 순차적인 병목과 동시에 실행되는 구간 비교
- 개별 Span의 오류와 연관 작업 파악
- 서비스 경계를 넘는 호출 관계 확인
- 로그의 요청 ID 및 추적 ID와 함께 장애 원인 조사

<br>

## 🧭 개발 패턴 선택 가이드

| 상황 | 적합한 방식 |
| --- | --- |
| 독립적인 비동기 함수 몇 개를 동시에 시작 | async let |
| 입력 수에 따라 필요한 작업 개수가 변경 | TaskGroup |
| 다수의 요청 때문에 리소스 사용량이 증가 | 완료 시 다음 작업 투입 방식의 bounded TaskGroup |
| 반환할 개별 결과 없이 장시간 처리 | DiscardingTaskGroup |
| 상위 작업이 취소되면 하위 작업도 중단 | 구조화된 Task 및 협력적 취소 검사 |
| 비동기 이벤트를 기다리는 동안 취소 처리 | withTaskCancellationHandler와 취소 가능한 하위 API |
| 요청·추적 맥락을 관련 작업에 전달 | @TaskLocal |
| 일정한 메타데이터를 로그에 포함 | SwiftLog MetadataProvider |
| 서버 간 실행 시간 및 관계 분석 | Swift Distributed Tracing |
| 작업이 호출 범위를 넘어 독립적으로 살아야 함 | 수명 및 취소를 명시적으로 관리하는 Task |

### 코드 리뷰 체크리스트

- async 함수라는 이유만으로 병렬 실행된다고 가정하지 않는가?
- Task { } 또는 Task.detached가 실제로 필요한가?
- 부모 범위의 종료와 자식 작업의 생명주기가 명확한가?
- 취소된 작업이 비용이 큰 연산을 계속하거나 완료된 결과를 잘못 반영하지 않는가?
- Cancellation Handler가 외부 작업을 실제로 중단하거나 대기를 해제하는가?
- 취소 과정에서 공유 상태의 데이터 경쟁 및 continuation 중복 재개가 발생하지 않는가?
- TaskGroup의 완료 순서와 입력 순서를 구분했는가?
- 요청 수, 메모리 사용량 및 외부 리소스를 고려한 동시성 제한이 있는가?
- 개별 결과가 필요 없는 장기 작업에 DiscardingTaskGroup을 고려했는가?
- task-local 맥락이 독립 작업 또는 다른 프로세스로 넘어갈 때 별도 전파가 필요한지 확인했는가?

<br>

## 🎯 핵심 정리

Swift Structured Concurrency의 중요한 특성은 Task Tree가 코드에 나타난 동시 실행 관계를 실행 시점에도 유지한다는 점이다.

- async let과 TaskGroup을 통해 작업의 수명을 범위에 묶는다.
- 취소 요청은 구조화된 자식에게 전달되지만 작업의 실제 종료는 협력적이다.
- TaskGroup의 일반 종료는 모든 자식의 완료를 기다리며, 정상 반환과 취소는 다르다.
- 높은 우선순위 작업의 대기 관계를 고려한 우선순위 상승이 inversion을 완화한다.
- 완료된 작업이 생길 때마다 새로운 작업을 추가하여 동시 처리 리소스를 관리할 수 있다.
- 결과가 필요 없는 장기 작업에는 Swift 5.9의 DiscardingTaskGroup과 ThrowingDiscardingTaskGroup이 유용하다.
- Task-local 값은 작업에 종속된 실행 맥락을 전달하는 기반이 된다.
- 로깅과 분산 트레이싱에서 해당 맥락을 활용해 복잡한 요청의 수행 관계를 분석할 수 있다.

<br>

## ⏱️ 세션 구성

| 시간 | 주제 |
| --- | --- |
| [00:56](https://developer.apple.com/videos/play/wwdc2023/10170/?time=56) | Structured concurrency |
| [03:11](https://developer.apple.com/videos/play/wwdc2023/10170/?time=191) | Task tree |
| [03:44](https://developer.apple.com/videos/play/wwdc2023/10170/?time=224) | Task cancellation |
| [05:26](https://developer.apple.com/videos/play/wwdc2023/10170/?time=326) | withTaskCancellationHandler |
| [08:36](https://developer.apple.com/videos/play/wwdc2023/10170/?time=516) | Task priority |
| [10:23](https://developer.apple.com/videos/play/wwdc2023/10170/?time=623) | Patterns with task groups |
| [11:27](https://developer.apple.com/videos/play/wwdc2023/10170/?time=687) | Limiting concurrent tasks in TaskGroups |
| [12:22](https://developer.apple.com/videos/play/wwdc2023/10170/?time=742) | DiscardingTaskGroup |
| [13:53](https://developer.apple.com/videos/play/wwdc2023/10170/?time=833) | Task-local values |
| [16:58](https://developer.apple.com/videos/play/wwdc2023/10170/?time=1018) | swift-log |
| [17:19](https://developer.apple.com/videos/play/wwdc2023/10170/?time=1039) | MetadataProvider |
| [18:58](https://developer.apple.com/videos/play/wwdc2023/10170/?time=1138) | Task traces |
| [19:46](https://developer.apple.com/videos/play/wwdc2023/10170/?time=1186) | Swift-Distributed-Tracing |
| [20:42](https://developer.apple.com/videos/play/wwdc2023/10170/?time=1242) | Instrumenting distributed computations |
| [23:38](https://developer.apple.com/videos/play/wwdc2023/10170/?time=1418) | Wrap-up |

<br>

## 🔗 참고 자료

### Apple Developer

- [Beyond the basics of structured concurrency — WWDC23 Session 10170](https://developer.apple.com/videos/play/wwdc2023/10170/)
- [TaskGroup](https://developer.apple.com/documentation/swift/taskgroup)
- [withTaskCancellationHandler(operation:onCancel:)](https://developer.apple.com/documentation/swift/withtaskcancellationhandler%28operation%3Aoncancel%3A%29)

### Swift Evolution

- [SE-0304: Structured concurrency](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0304-structured-concurrency.md)
- [SE-0317: async let](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0317-async-let.md)
- [SE-0311: Task Local Values](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0311-task-locals.md)
- [SE-0381: DiscardingTaskGroup](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0381-task-group-discard-results.md)

### 관련 패키지

- [Swift Atomics](https://github.com/apple/swift-atomics)
- [SwiftLog](https://github.com/apple/swift-log)
- [Swift Distributed Tracing](https://github.com/apple/swift-distributed-tracing)

> 정리 범위: WWDC23 발표 당시의 Swift 언어·라이브러리 동작을 중심으로 하며, 범위 종료·취소·오류 처리 세부 동작은 공식 언어 제안서 및 API 문서로 보완했다. 예제 코드는 API의 사용 패턴을 설명하기 위해 재구성한 것으로, 앱 전용 타입·함수와 패키지 설정은 생략했다. 현재 환경에서 Swift 컴파일러를 사용한 빌드 검증은 수행하지 않았다. 실제 프로젝트에는 사용 중인 Swift 버전, 플랫폼 및 패키지 버전에 맞게 적용해야 한다.
