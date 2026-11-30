# WWDC26 — What’s new in Swift

- **Session:** 262
- **발표:** Becca, Evan (Swift team)
- **Source:** https://developer.apple.com/videos/play/wwdc2026/262/
- **범위:** Swift 6.3 / 6.4
- **작성 기준:** Apple 공식 Transcript 전체 및 Code 섹션
- **코드 안내:** 아래 코드는 세션에 나온 문법과 API를 작은 독립 예제로 재구성한 설명용 코드다. 주변 타입과 구현은 생략했으며 Swift 6.4 컴파일러로 실행 검증하지 않았다. 세부 선언은 공식 Code 섹션을 참고한다.

---

## 🎯 한 줄 요약

Swift 6.3·6.4는 일상적인 코드의 불필요한 문법을 줄이고, 플랫폼 간 코드 재사용을 확대하며, 소유권을 기반으로 복사와 참조 카운팅 비용을 줄이는 안전한 고성능 프로그래밍을 지원한다.

## 🧭 세션 타임라인

| 시간 | 주제 |
|---|---|
| 0:07 | Introduction |
| 0:44 | Everyday Language Improvements |
| 1:55 | anyAppleOS Availability |
| 3:02 | @diagnose Attribute |
| 3:52 | Module Selectors (::) |
| 5:59 | Library Updates |
| 6:16 | Standard Library |
| 7:31 | Swift Testing Updates |
| 9:29 | Subprocess 1.0 |
| 10:14 | Foundation |
| 11:59 | Beyond Apple Platforms |
| 12:35 | Swift–C Interoperability |
| 15:09 | Swift–Java |
| 16:03 | Editor support |
| 16:44 | WebAssembly & JavaScriptKit |
| 18:08 | Embedded Swift |
| 19:59 | Performance Tuning |
| 21:29 | Optimizer Control |
| 24:29 | Ownership System & Noncopyable Types |
| 26:18 | Iterable & Borrow/Mutate Accessors |
| 28:57 | UniqueBox, UniqueArray, Ref |
| 31:11 | The Future of Swift |

---

## ✍️ Everyday language improvements

### Optional opaque / existential types

Swift 6.4에서는 `(some P)?`, `(any P)?`에 필요하던 괄호를 생략할 수 있다.

```swift
// Swift 6.4 syntax
func render(_ item: some Renderable?) { /* ... */ }
let item: any Renderable? = nil
```

`some`과 `any`의 의미 자체를 변경한 것은 아니다. Optional 표기의 우선순위 때문에 발생하던 문법적 불편을 제거한 것이다.

### Task error diagnostics 및 async defer

실패할 수 있는 `Task`의 오류를 무시하면 경고를 표시한다. 오류를 내부에서 처리하거나 Task 핸들을 유지해 이후 확인한다. `defer`에서도 async 호출이 가능해진다.

```swift
let task = Task { try await performOperation() }
defer { await releaseResource() }
try await task.value
```

별도의 Task를 시작했다는 이유로 오류가 자동으로 상위 호출자에게 전파되는 것은 아니다. 핸들을 보존하는 경우에도 실제 결과를 처리하는 경로가 있어야 한다.

### Sendable: weak let / ~Sendable

```swift
final class Connection: Sendable {
    weak let owner: Owner?
    // initializer omitted
}

class LocalContext: ~Sendable { }
```

- `weak let`: 약한 참조를 재할당하지 않는다는 의도를 표현한다. weak var 때문에 불필요하게 `@unchecked Sendable`을 적용하던 경우를 줄인다. 다른 Sendable 조건까지 면제하는 것은 아니다.
- `~Sendable`: Sendable이 아닌 타입임을 명시한다. 해당 클래스의 모든 하위 클래스까지 Sendable이 될 수 없도록 금지하는 것은 아니다. 세션은 하위 클래스의 `@unchecked Sendable` 선언을 예로 든다.

### Memberwise initializer

```swift
struct Job {
    internal var title: String
    private var attempts: Int = 0
}
```

private 필드까지 포함하는 초기화 경로 외에, 기본값이 있는 private 필드를 숨긴 internal memberwise initializer가 생성되는 사례를 소개한다. `Job(title:)`를 다른 파일에서도 사용할 수 있어 별도의 전달용 initializer 작성이 줄어든다. 모든 private 필드의 접근 제어를 해제하는 기능은 아니다.

---

## 🍎 anyAppleOS: 플랫폼별 availability 통합

Apple OS의 버전 번호가 정렬된 상황에서 동일 버전을 반복하는 코드를 줄인다.

```swift
@available(anyAppleOS 27, *)
func configureFeature() { /* ... */ }

@available(anyAppleOS 27, *)
@available(tvOS, unavailable)
func configureUnsupportedOnTV() { /* ... */ }

#if os(anyAppleOS)
// Apple platform-specific declarations
#endif
```

| 목적 | 표현 |
|---|---|
| Apple OS 공통 버전 | `@available(anyAppleOS 27, *)` |
| 특정 OS 예외 | 개별 `@available` 추가 |
| 컴파일 조건 | `#if os(anyAppleOS)` |

배포 대상의 버전 검사는 계속 필요하다. 이 문법은 지원 플랫폼이나 API의 실제 availability를 변경하지 않는다.

---

## 🚦 @diagnose: 선언 단위 진단 정책

프로젝트 전체의 경고 설정을 바꾸는 대신 특정 선언에서 필요한 진단 정책을 적용한다.

```swift
@diagnose(DeprecatedDeclaration, as: ignored, reason: "Legacy compatibility")
func useLegacyAPI() { /* ... */ }

@diagnose(StrictMemorySafety, as: warning)
func parseSensitiveData() { /* ... */ }

@diagnose(ErrorInFutureSwiftVersion, as: error)
func migratedCode() { /* ... */ }
```

| Diagnostic group | 처리 | 적용 목적 |
|---|---|---|
| `DeprecatedDeclaration` | `ignored` | 제한된 레거시 호환 코드 |
| `StrictMemorySafety` | `warning` | 안전성 검토 범위 강화 |
| `ErrorInFutureSwiftVersion` | `error` | 미래의 컴파일 오류 선제 대응 |

Embedded Swift와 full Swift를 함께 지원하는 라이브러리에서는 `EmbeddedRestrictions` 진단 그룹도 활용할 수 있다. 경고 무시는 안전성 문제 자체를 해결하는 수단이 아니므로 이유와 적용 범위를 분명히 한다.

---

## 🧩 Module selectors (`::`) — Swift 6.3

```swift
import ModuleA
import ModuleB

let value = ModuleA::Item()
worker.ModuleB::perform()
```

일반적인 점 표기는 왼쪽 이름을 타입으로 해석할 수 있다. 모듈명과 타입명이 겹치면 `ModuleA.Item`이 의도와 달라질 수 있지만 `ModuleA::Item`은 모듈을 명시한다. 멤버 앞에서도 사용할 수 있으므로 서로 다른 모듈이 같은 이름의 extension 메서드를 제공하는 상황을 해결한다.

특히 다른 개발자가 관리하는 모듈 사이의 충돌과 macro expansion처럼 import 환경을 미리 알기 어려운 생성 코드에 유용하다. 의도적으로 충돌하는 API를 설계하라는 권장은 아니다.

---

## 📚 Standard Library

### Task cancellation shield

```swift
withTaskCancellationShield {
    finishPendingWrite()
}
```

shield 내부에서는 cancellation 검사 결과가 false로 나타난다. 취소가 발생해도 이미 시작된 작업을 정리할 수 있다. 파일 기록 완료나 rollback 같은 짧은 구간에만 사용한다. 취소 자체를 없애거나 긴 작업 전체를 보호하는 용도로 확대하지 않는다.

### Dictionary.mapKeyedValues

```swift
let quantities = ["coffee": 2, "tea": 3]
let labels = quantities.mapKeyedValues { name, count in
    "\(name): \(count)"
}
```

`mapValues`와 달리 key도 매핑 closure에서 사용할 수 있다. key는 유지하면서 value 타입을 바꿀 수 있어 key/value 튜플로 새 Dictionary를 구축하는 중간 단계가 줄어든다.

### FilePath

```swift
var path: FilePath = "/tmp/reports"
path.components.append("daily")
```

Swift System의 FilePath를 기반으로 표준 라이브러리에 경로 타입이 도입된다. 플랫폼마다 다른 파일 경로 표현을 문자열 분리/합치기로 직접 처리하는 부담을 줄인다. 세션 Code 섹션에는 macOS의 `..namedresource/rsrc` 경로를 일반 component와 구분하는 예가 있다.

---

## 🧪 Swift Testing

### Issue severity

```swift
if remainingCapacity < 0.10 {
    Issue.record("Reserve below target", severity: .warning)
}
#expect(remainingCapacity > 0.02)
```

warning으로 기록한 진단과 실제 실패 조건을 분리할 수 있다. 조사할 가치가 있지만 CI를 차단할 정도가 아닌 문제에 활용한다.

### Dynamic cancellation

```swift
@Test(arguments: testCases)
func verify(input: Input) throws {
    if !input.isSupported {
        try Test.cancel("Unsupported test case")
    }
    #expect(input.isValid)
}
```

parameterized test 중 특정 argument만 동적으로 취소할 수 있다. 실패로 처리하거나 나머지 검증을 억지로 실행할 필요가 없다.

### Flaky tests / XCTest interoperability

- `swift test`: 성공 또는 실패까지 반복하는 모드와 최대 반복 횟수 제어. 성공할 때까지 반복할 경우 실패한 테스트만 재실행한다.
- XCTest assertion을 Swift Testing에서 호출하거나 Swift Testing의 `#expect`를 XCTestCase에서 사용하는 양방향 상호 운용이 가능해진다.
- 기존 프로젝트에서 cross-framework issue가 경고로 보고될 수 있다. 실제 테스트 실패로 승격하는 설정을 확인한다. 정확한 모드별 동작은 별도 세션 [Migrate to Swift Testing](https://developer.apple.com/videos/play/wwdc2026/267/)을 참고한다.

---

## 🖥️ Subprocess 1.0

프로세스 실행 API가 정식 1.0에 도달했다. 실행 객체, 오류 처리, 출력 소비 방식, 플랫폼별 process descriptor 및 종료 상태 표현이 개선된다.

출력 흐름:

```text
Subprocess.run
  └─ execution
      ├─ standard output: AsyncBufferSequence
      └─ standard error: AsyncBufferSequence (설정에 따라)
            ↓ strings()
         비동기 문자열 스트림
```

`.sequence`로 출력을 스트리밍하고 `strings()`로 줄 단위로 소비할 수 있다. 문자 경계를 고려한 처리로 멀티바이트 문자열이 버퍼 경계에서 깨지는 문제를 줄인다. 각 출력 스트림은 한 번만 생성되는 모델이다. 공식 예제는 `ls` 출력에서 `.obj` 파일을 필터링하고 `closureOutput`을 비동기 순회한다.

---

## 🏗️ Foundation

### ProgressManager

진행률을 구성하는 계층과 관찰하는 계층을 분리한다. 세션 예제는 총 100 단위의 ProgressManager에 하위 작업을 할당하고, 하위 작업을 세 단계로 나누어 완료량을 기록한다.

```swift
let manager = ProgressManager(totalCount: 100)
// manager의 작업에 할당된 Subprogress를 async 함수에 전달
func execute(_ progress: consuming Subprogress? = nil) async throws {
    let stage = progress?.start(totalCount: 2)
    try await prepare()
    stage?.complete(count: 1)
    try await commit()
    stage?.complete(count: 1)
}
```

Code 섹션에는 `Observations`를 사용해 `fractionCompleted`를 비동기로 관찰하는 패턴과 `summary(of:)`로 타입 안전한 추가 metadata를 집계하는 예가 있다. `Subprogress`는 consuming 인자로 전달된다. 공식 예제의 주변 progress/metadata 선언은 모두 공개되어 있지 않으므로 완전한 구현으로 간주하지 않는다.

### Foundation 구현의 Swift 전환

| 대상 | 개선 영역 |
|---|---|
| `Data` | span access, equality, iteration, mutation |
| `Data` ↔ `NSData` | Apple 플랫폼에서 bridging 비용 감소 |
| `NSURL` / `CFURL` | 공통 Swift 구현 |

공개 API를 유지한 채 기존 구현을 Swift로 옮기는 사례다. 세션은 구체적인 보편적 성능 개선 비율을 제시하지 않는다.

---

## 🌐 Beyond Apple Platforms

### Swift–C interoperability: @C

Swift 6.4의 `@C`를 사용해 Swift 함수가 C 호출 경계에 노출될 수 있다. C 호환 정수, 포인터, 가져온 C 구조체 및 정수 raw value enum 등 호환 타입이 필요하며 컴파일러가 경계를 검사한다.

두 가지 이전 경로:

| 상황 | 처리 |
|---|---|
| 기존 C header에 선언이 존재 | `@C` + `@implementation`으로 Swift 구현 제공 |
| Swift에서 새로운 함수를 추가 | `@C`로 선언, 컴파일러가 C interop header 생성 |

세션의 발사 일정 예제는 launch window의 길이, 여러 window의 합계, 평균을 계산하는 C 코드를 Swift로 이동한다. 기존 header에 선언된 API는 구현만 교체하고 신규 API는 생성된 header에서 접근한다. 안전한 interop wrapper는 pointer/count 조합 대신 Span으로 호출하는 방식을 제공한다. C++20 span과 Swift Span 사이의 bridging도 개선된다.

**주의:** 이 세션의 별도 Code 탭에는 @C 전체 선언 예제가 없으므로 임의의 C ABI 함수 시그니처를 완성 코드로 제공하지 않는다.

### Swift–Java 및 Android

Swift-Java가 지원하는 범위가 async/throwing 함수, constrained extensions, Java 클래스의 Swift protocol conformance까지 확장된다. Android의 Java/Kotlin 호출 환경에서 Swift 코드 재사용을 위한 기반이다. Swift 6.3에서 공식 Android SDK가 출시됐다.

### Editor / toolchain

- VS Code Swift extension에 Swiftly 통합: 에디터에서 toolchain 설치 및 선택.
- OpenVSX 배포: VSCodium, Cursor, Kiro, Antigravity 등에서도 이용 가능.
- 프로젝트 생성, 실행, 테스트, 문서 생성을 돕는 시작 체크리스트.

### WebAssembly / JavaScriptKit

Swift 코어 로직을 Wasm으로 컴파일하고 JavaScriptKit을 통해 웹 API와 연결한다. Goodnotes는 기존 Swift 코드를 웹에 재사용한 사례이며, 해당 팀의 벤치마크에서 safe bridging이 기존 dynamic bridging보다 **35~40배** 빨랐다. 이는 특정 bridging 비교 수치로, 모든 웹앱의 실행 속도가 40배 빨라진다는 의미는 아니다.

웹은 바이너리를 전달해야 하므로 실행 속도뿐 아니라 다운로드 크기 역시 중요하다. Embedded Swift 개선과도 연결되는 제약이다.

### Embedded Swift

- Existential types: 서로 다른 conforming type을 공통 protocol 기반으로 취급.
- Untyped throws: 고정된 typed throws 이외의 오류 모델 지원.
- DWARF debug info: 실행 바이너리에 디버깅용 타입 레이아웃을 모두 넣지 않고도 core dump 분석 지원 개선.
- `EmbeddedRestrictions`: full Swift와 Embedded Swift 사이의 기능 차이 진단.

Embedded Swift는 여전히 전체 언어의 일부 기능만 지원한다. 모든 full Swift 코드를 그대로 사용할 수 있다고 해석하면 안 된다.

---

## ⚡ Performance tuning: optimizer control

### Inlining

```swift
@inline(always)
func initialBins() -> InlineArray<256, Int> {
    InlineArray(repeating: 0)
}
```

세션은 256개 Int의 histogram을 만드는 함수에서 초기화 로직을 호출하는 예를 사용한다. 인라이닝하면 호출 오버헤드뿐 아니라 호출 지점에서 알려진 조건을 활용해 불필요한 분기까지 제거할 수 있다.

| Attribute | 의미 |
|---|---|
| `@inline(never)` | 인라이닝 방지 |
| `@inline(always)` | Swift 6.4에서 인라이닝 강제 요청 |

동적 dispatch 등으로 실제 인라이닝이 불가능할 수 있으며 클래스 메서드에서는 `final`도 고려한다. 과도한 인라이닝은 코드 크기를 키우고 오히려 느려질 수 있다.

### Specialization — Swift 6.3

```swift
@specialized(where Values == [UInt8])
func sumBytes<Values: Sequence>(_ values: Values) -> Int
where Values.Element == UInt8 {
    values.reduce(0) { $0 + Int($1) }
}
```

Generic 함수의 특정 concrete type 조합을 위해 별도 최적화 버전 생성을 요청한다. 라이브러리에서 실제 호출 타입을 컴파일러가 미리 알기 어려운 상황에 유용하다. 특수화된 함수는 별도 공개 함수명으로 호출하는 방식이 아니다. 바이너리 증가와 실제 처리 시간의 균형이 중요하다.

---

## 🧠 Ownership system

### Copy / borrow / mutate

| 접근 | 읽기 | 쓰기 | 핵심 비용 및 제한 |
|---|---|---|---|
| Copy | 독립 값 읽기 | 독립 값 변경 | 데이터 복사 가능성 |
| Borrow | 원래 저장소 읽기 | 접근 중 원본 변경 금지 | 수명 및 exclusivity 검사 |
| Mutate | 독점 접근 | 제자리 변경 | 다른 접근과 중첩 금지 |

객체 참조 전달도 retain/release 비용을 수반할 수 있고, raw pointer를 통한 접근은 수명과 접근 규칙을 직접 관리해야 한다. Swift ownership은 이러한 접근 계약을 컴파일러가 검증하도록 만드는 방향이다. 일반 Swift 코드를 모두 ownership 문법으로 바꾸라는 의미는 아니다.

### Noncopyable / nonescapable 확장

| Protocol | Noncopyable 타입 지원 | Nonescapable 타입 지원 |
|---|---|---|
| `Equatable` | 가능 | 가능 |
| `Comparable` | 가능 | 가능 |
| `Hashable` | 가능 | 세션에서 명시하지 않음 |

associated type에도 `~Copyable`, `~Escapable` 제약을 사용할 수 있다. `~Copyable`은 복사 가능한 타입까지 금지하는 제약이 아니라 Copyable을 요구하지 않는다는 의미다.

---

## 🔁 Iterable: borrow 기반 for-in

Swift 6.4에서는 `Sequence`에 더해 `Iterable`을 for-in의 기반으로 사용할 수 있다.

| 비교 | Sequence | Iterable |
|---|---|---|
| Element 전달 | 값 획득 | borrow |
| Iterator | 개별 요소 반환 | Span 단위 배치 |
| Noncopyable element | 일반 Sequence 모델의 제약 | 지원 |
| 오류 | 일반 동기 Sequence 모델 | typed failure 가능 |
| 순회 중 원본 변경 | 접근 모델에 따라 가능 | borrow exclusivity 적용 |
| 둘 다 채택한 타입 | 우선 선택 | Sequence가 없을 때 선택 |

공식 Code 섹션(25:46)은 `Iterable<Element, Failure>` 및 `IterableIteratorProtocol<Element, Failure>` 선언을 보여준다. 핵심 요구사항:

- `Element: ~Copyable`
- `Failure: Error = Never`
- iterator 자체에 `~Copyable`, `~Escapable` 허용
- `makeIterableIterator()` 및 `underestimatedCount`
- iterator의 `nextSpan(maximumCount:) throws(Failure) -> Span<Element>`
- `skip(by:)`로 건너뛰기 지원

```text
makeIterableIterator()
    ↓
nextSpan(maximumCount: ...)
    ↓
span의 각 element를 borrow하여 처리
    ↓
다음 span 요청 → 빈 span이면 순회 종료
```

한 번에 큰 Span을 반환할 수 있는 데이터 구조에서는 iterator 호출 횟수가 줄어든다. 객체나 copy-on-write 값도 불필요한 reference counting을 줄일 수 있다. 단, 순회 중 원본을 수정하려는 기존 코드에는 exclusivity 제한을 고려해야 한다.

---

## 🔓 borrow / mutate accessors

기존 computed property의 get/set은 대형 값의 부분 변경 시 값을 가져온 뒤 수정하고 다시 저장하는 형태가 될 수 있다. 세션의 UniqueBox 예시는 64비트 환경에서 Int 256개를 저장한 InlineArray(2 KiB)를 사용한다.

```swift
// 세션의 pointer-backed property에서 accessor 핵심만 재구성
var value: Value {
    borrow { storage.pointee }
    mutate { &storage.pointee }
}
```

`borrow`는 기존 저장소의 읽기 접근, `mutate`는 독점적인 변경 접근을 제공한다. 단일 배열 요소를 바꾸기 위해 전체 2 KiB 값을 왕복 복사하는 문제를 피하고 noncopyable Value도 취급할 수 있다. raw pointer 기반 전체 구현은 수명 관리가 필요하므로 직접 구현하기보다 제공되는 표준 타입을 먼저 고려한다.

---

## 📦 새 표준 라이브러리 타입

| API | 역할 |
|---|---|
| `UniqueBox` | 단독 소유의 값 저장소, noncopyable value 지원 |
| `UniqueArray` | 가변 크기의 noncopyable 배열, noncopyable element 지원 |
| `withTemporaryAllocation` | `OutputSpan`을 통한 안전한 임시 메모리 사용 |
| `Continuation` | 컴파일 타임에 resume의 단일 실행 검증 |
| `Ref` | 하나의 값에 대한 읽기 접근을 담는 타입 |
| `MutableRef` | 하나의 값에 대한 독점 변경 접근을 담는 타입 |

`Continuation`은 세션에서 CheckedContinuation보다 강한 컴파일 타임 검사와 UnsafeContinuation에 해당하는 효율성을 목표로 소개한다. `Ref` / `MutableRef`는 nonescapable이므로 저장소의 접근 수명을 무시한 채 영구 참조처럼 다룰 수 없다. 변수에 저장하거나 함수 인자 및 반환 타입, generic API에서 사용할 수 있다.

### MutableRef: 반복 Dictionary lookup 줄이기

기존 방식에서는 반복문 안에서 같은 key의 dictionary subscript를 계속 평가한다.

```swift
for event in events {
    if event.isRelevant {
        counts[id, default: 0] += 1
    }
}
```

기존의 hoisting 방법은 `inout` 인자를 받는 내부 함수로 반복문을 이동하는 것이다. MutableRef를 이용하면 lookup을 반복문 밖으로 꺼낼 수 있다.

```swift
var counter = MutableRef(&counts[id, default: 0])
for event in events {
    if event.isRelevant {
        counter.value += 1
    }
}
```

`counter`가 유지되는 동안 해당 저장소의 독점 접근이 계속된다. 같은 dictionary를 동시에 다른 방식으로 접근하는 구조를 만들지 않도록 주의한다. 또한 default subscript 접근 자체가 반복문 밖으로 이동하므로, 갱신이 전혀 없는 경로에서도 원래 코드와 동일한 의미인지 확인하는 것이 좋다(예제 적용 시 검토 사항).

---

## 🛠️ Swift ecosystem

Swift Build가 Swift Package Manager의 기본 build backend가 되어 Xcode와 package build 사이의 일관성을 개선한다. Build and Packaging, Networking, Windows workgroup이 새롭게 언급되며 Android workgroup은 공식 SDK 출시를 달성했다. Swift Forums를 통해 각 작업에 참여할 수 있다.

---

## 📋 적용 체크리스트

### 일상 코드 및 마이그레이션

- [ ] optional some/any, async defer 등 새로운 문법의 toolchain 요구사항 확인
- [ ] 오류를 무시하는 Task 및 Task 핸들의 결과 처리 점검
- [ ] weak var 때문에 사용하던 `@unchecked Sendable` 재검토
- [ ] availability 선언 통합 및 OS별 예외 유지
- [ ] 진단 정책 변경을 필요한 선언으로 제한
- [ ] 이름 충돌 시 module selector 적용

### 라이브러리

- [ ] cancellation shield 범위를 완료/rollback 구간으로 제한
- [ ] dictionary 변환에 `mapKeyedValues` 적용 검토
- [ ] cross-platform FilePath 사용 가능성 검토
- [ ] Swift Testing issue severity, 동적 취소, 반복 실행 및 interop 설정 확인
- [ ] Subprocess 1.0 전환 시 스트림 및 오류 처리 검증
- [ ] ProgressManager의 subprogress 할당 및 관찰 구조 검토

### 성능과 메모리 안전성

- [ ] 인라이닝/특수화 전후의 실행 시간과 바이너리 크기 측정
- [ ] 복사 및 ARC 비용이 집중된 경로 식별
- [ ] Sequence와 Iterable의 우선순위 및 exclusivity 차이 확인
- [ ] 대형 값 접근 시 borrow/mutate 검토
- [ ] UniqueBox/UniqueArray 적용 시 소유권 전환 확인
- [ ] 임시 메모리와 continuation의 안전한 API 검토
- [ ] MutableRef의 접근 수명 및 반복문 외부 lookup 이동에 따른 의미 변화 검증

---

## 🔑 핵심 메시지

Swift 6.3과 6.4의 중요한 연결점은 표현력, 상호 운용성, 메모리 안전성을 하나의 언어 설계로 발전시키는 것이다. 단순 문법 개선부터 기존 C 코드의 점진적 이전, 그리고 복사 없이 저장소를 사용하는 ownership까지 선택적으로 도입할 수 있다. 특히 성능 전용 기능은 병목이 확인된 구간에 적용하며, 일반 코드의 가독성과 안전성을 유지한다.

## 🔗 공식 자료

- [What’s new in Swift — WWDC26 (Transcript / Code)](https://developer.apple.com/videos/play/wwdc2026/262/)
- [Migrate to Swift Testing — WWDC26](https://developer.apple.com/videos/play/wwdc2026/267/)
- [Swift Blog](https://www.swift.org/blog/)
- [Swift Documentation](https://www.swift.org/documentation/)
- [Swift Forums](https://forums.swift.org/)
