# WWDC26 — What's new in the Foundation Models framework

- **Session:** 241
- **Speakers:** Erik Hornberger, Zhen Li
- **Source:** https://developer.apple.com/videos/play/wwdc2026/241/
- **작성 기준:** Apple 공식 전체 transcript 및 Code 섹션. 관련 공식 문서의 보충 설명은 출처를 별도 표시한다.
- **주제:** Foundation Models, Apple Intelligence, Agentic AI, Private Cloud Compute, Vision, Swift

---

## 🎯 한 줄 요약

Foundation Models가 단일 온디바이스 모델용 인터페이스에서 **모델 교체, 멀티모달 입력, 시스템 도구, 동적 컨텍스트 구성과 평가를 지원하는 agentic AI 프레임워크**로 확장된다.

## 🧭 세션 구성

| 시간 | 주제 |
|---|---|
| 0:00 | Introduction |
| 2:34 | New on-device model |
| 3:21 | Vision |
| 4:20 | Private Cloud Compute |
| 6:46 | Model abstraction |
| 7:32 | Partner integrations |
| 9:40 | System tools |
| 10:57 | Dynamic Profiles |
| 13:46 | Model composition |
| 15:30 | Evaluations |
| 16:02 | fm CLI |
| 17:13 | Python SDK |
| 17:55 | Open source / utilities |
| 19:24 | Next steps |

## 🧱 전체 구조

```text
Application / Swift / Python / CLI
                 |
      LanguageModelSession
                 |
       LanguageModel protocol
       /        |          \
   Local       PCC       Third-party
       \        |          /
     Instructions / Tools / Profiles
                 |
          Evaluations
```

위 그림은 세션의 구성 요소를 설명하기 위해 재구성한 개념도다. CLI와 Python의 지원 기능이 Swift API와 모두 동일하다는 의미는 아니다.

## 🧠 온디바이스 모델과 토큰 관리

새 모델은 논리·도구 호출을 개선한다. iOS 26.4부터 context 크기와 토큰 수를 조회할 수 있으며, guardrail의 오탐도 줄이는 방향으로 개선된다.

### Context budget

설명용 예제:

```swift
import FoundationModels

func inspectBudget(prompt: String) async throws {
    let localModel = SystemLanguageModel()
    let capacity = localModel.contextSize
    let promptTokens = try await localModel.tokenCount(for: prompt)
    print("Prompt: \(promptTokens), capacity: \(capacity)")
}
```

**수치 주의:** 세션 Code 섹션의 출력 예시는 8,192이고, [PCC 비교 문서](https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute)는 온디바이스를 4K로 표기한다. 두 값을 보편적인 단일 제한으로 합치지 않는다. 실제 모델의 `contextSize`를 조회한다.

### 구현 관점 (재구성)

- 입력 문자열 길이와 토큰 수는 동일하지 않다.
- 요청 하나의 토큰 수만으로 전체 세션의 가용량을 판단하지 않는다.
- 대화가 길어지는 경우 지시문, 이전 대화, 도구 출력, 이미지, 생성 결과까지 고려한 예산 정책을 둔다.
- 모델 변경 시 context budget과 지원 기능을 다시 확인한다.

---

## 🖼️ Vision: 이미지 입력

`Attachment`를 통해 텍스트와 이미지를 함께 전달한다. `UIImage`, `NSImage`, `CGImage`, Core Image, `CVPixelBuffer`, 파일 URL을 지원한다. 큰 이미지는 토큰·지연 비용이 증가한다.

### 설명용 Swift 예제

```swift
import FoundationModels
import CoreGraphics

func describeCraft(_ photo: CGImage) async throws -> String {
    let analysisSession = LanguageModelSession()
    let result = try await analysisSession.respond {
        "Identify the materials and colors in this craft."
        Attachment(photo)
    }
    return result.content
}
```

### 입력 형태별 선택

| 입력 형태 | 적합한 용도 |
|---|---|
| `UIImage` / `NSImage` | 플랫폼 UI 이미지 |
| `CGImage` / Core Image | 이미지 처리 파이프라인 |
| `CVPixelBuffer` | 카메라·영상 프레임 |
| File URL | 저장된 이미지 파일 |

### 📖 공식 문서 보충: multimodal prompting

출처: [Analyzing images with multimodal prompting](https://developer.apple.com/documentation/foundationmodels/analyzing-images-with-multimodal-prompting)

- 프레임워크가 필요한 색상 변환과 스케일링을 수행한다. 모델 입력을 위해 반드시 고정 종횡비로 패딩할 필요는 없다.
- 분석 대상이 일부 영역이면 ROI 전처리를 고려한다. 파일 기반 입력은 유효한 이미지 URL을 사용한다.
- 회전되지 않은 카메라 입력에는 `Attachment`의 `orientation`을 지정할 수 있다.
- 분류 결과는 `@Generable` enum으로 제한할 수 있다. 도구가 이미지에 접근해야 하면 attachment의 `label(_:)`로 식별한다.

설명용 예제:

```swift
@Generable
enum MaterialCategory {
    case paper, fabric, wood, other
}

func classifyMaterial(_ photo: CGImage) async throws -> MaterialCategory {
    let session = LanguageModelSession()
    let result = try await session.respond(
        generating: MaterialCategory.self,
        options: GenerationOptions(samplingMode: .greedy)
    ) {
        "Classify the main craft material."
        Attachment(photo)
    }
    return result.content
}
```

---

## ☁️ Private Cloud Compute (PCC)

`PrivateCloudComputeLanguageModel`은 32K context와 reasoning을 제공한다. 별도의 개발자 API key 없이 이용하며 watchOS 27에도 진입한다. 발표 기준 최초 다운로드 200만 미만 개발자는 cloud API 비용이 없고 사용자별 일일 quota 및 entitlement가 적용된다.

### 📖 공식 문서 보충: 모델 비교

출처: [Adding server-side intelligence with Private Cloud Compute](https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute)

| 항목 | SystemLanguageModel | PrivateCloudComputeLanguageModel |
|---|---|---|
| 실행 | 기기 내부 | Apple 서버 |
| 오프라인 | 가능 | 불가 |
| 요청 제한 | 문서상 별도 일일 quota 없음 | 사용자별 일일 quota |
| Reasoning level | 미지원 | light / moderate / deep |
| Context | 런타임 조회 | 32K |
| 인증 키 | 불필요 | 불필요 |

PCC는 별도의 managed entitlement가 필요하다. OS availability와 `model.availability`를 확인하고, 네트워크 실패나 이용 불가에 대한 온디바이스 대체 경로를 설계한다.

```swift
func brainstorm(_ topic: String) async throws -> String {
    let cloudModel = PrivateCloudComputeLanguageModel()
    let cloudSession = LanguageModelSession(model: cloudModel)
    let result = try await cloudSession.respond(
        to: topic,
        contextOptions: ContextOptions(reasoningLevel: .deep)
    )
    return result.content
}
```

### Reasoning level 선택

| 값 | 검토할 조건 |
|---|---|
| `.light` | 짧은 응답과 빠른 처리 |
| `.moderate` | 일반적인 복합 문제 평가의 시작점 |
| `.deep` | 다단계 추론 및 여러 제약 비교 |

추론이 깊을수록 비용과 latency, context 사용량이 증가할 수 있다. 실제 기능 품질을 측정한 후 선택한다.

### Quota 처리

문서에서 확인되는 주요 API:

- `quotaUsage.status`, `isLimitReached`, `resetDate`
- `limitIncreaseSuggestion`: iCloud+ 업그레이드 경로
- `PrivateCloudComputeLanguageModel.Error.quotaLimitReached(_:)`

일일 quota 소진은 짧은 rate-limit 대기와 다르다. Xcode Scheme > Run > Options의 simulated availability 설정에서 quota 임박·초과 상황을 시험할 수 있다.

### 정책과 개인정보

세션의 다운로드 조건을 모든 개발자에게 무조건 무료라는 의미로 해석하지 않는다. entitlement, 사용량, 지원 국가와 기기의 조건을 [Accessing Private Cloud Compute](https://developer.apple.com/private-cloud-compute/)에서 별도로 확인한다.

---

## 🔌 Model abstraction layer

`LanguageModel` 프로토콜을 통해 `LanguageModelSession`의 기반 모델을 교체한다. `CoreAILanguageModel`, `MLXLanguageModel`과 Anthropic·Google의 Swift 패키지가 생태계에 추가된다.

| 구현 | 분류 |
|---|---|
| `SystemLanguageModel` | Apple 온디바이스 |
| `PrivateCloudComputeLanguageModel` | Apple 서버 |
| `CoreAILanguageModel` | 로컬 Core AI 통합 |
| `MLXLanguageModel` | 로컬 MLX 통합 |
| Partner Swift packages | 외부 서버 모델 |

### 📖 관련 세션 보충

출처: [Bring an LLM provider to the Foundation Models framework — 339](https://developer.apple.com/videos/play/wwdc2026/339/)

모델 통합은 공통 대화 기록과 도구 인터페이스를 활용하면서 공급자별 응답 metadata나 새로운 modality, 서버 측 도구를 확장할 수 있다. 공통 프로토콜은 모든 모델의 기능 및 오류 특성이 동일하다는 보장이 아니다.

개념적 분리:

```text
Feature layer
  - prompts / instructions
  - structured output
  - application tools
        |
Session layer
        |
Provider adapter
  - model-specific capabilities
  - authentication
  - quota / billing
```

외부 서비스의 인증·과금은 공급자 정책을 따른다. 앱 바이너리에 private key를 내장하지 않고 OAuth 등의 안전한 방식으로 받은 토큰을 Keychain에 보관한다.

### Usage 측정

세션에서 공개한 usage API를 활용한 재구성 예제:

```swift
func logUsage(_ session: LanguageModelSession) async throws {
    let reply = try await session.respond(to: "Suggest an origami project.")
    let usage = reply.usage
    let input = usage.input.totalTokenCount
    let cached = usage.input.cachedTokenCount
    let output = usage.output.totalTokenCount
    let reasoning = usage.output.reasoningTokenCount
    print(input, cached, output, reasoning)
}
```

| 지표 | 측정 목적 |
|---|---|
| `input.totalTokenCount` | 전체 입력 사용량 |
| `input.cachedTokenCount` | cache 재사용량 |
| `output.totalTokenCount` | 전체 출력 사용량 |
| `output.reasoningTokenCount` | reasoning에 소비한 출력 토큰 |

세션과 응답의 usage를 구분한다. 요금 추정 시 공급자의 cached input, output, reasoning 과금 규칙을 별도로 적용해야 하며, 총량과 세부 지표를 단순 합산해 중복 계산하지 않도록 한다.

---

## 🛠️ System tools: Vision과 Spotlight

`BarcodeReaderTool`, `OCRTool`이 시각 정보의 정확한 추출을 보조하고 Spotlight 기반 검색이 로컬 RAG를 지원한다.

### 📖 공식 문서 보충: 이미지 도구

출처: [Analyzing images with multimodal prompting](https://developer.apple.com/documentation/foundationmodels/analyzing-images-with-multimodal-prompting)

```swift
import Vision

func readLabel(_ image: CGImage) async throws -> String {
    let session = LanguageModelSession(tools: [OCRTool(), BarcodeReaderTool()])
    let result = try await session.respond {
        "Extract text and barcode data from this product label."
        Attachment(image).label("product-label")
    }
    return result.content
}
```

커스텀 도구는 `ImageReference`를 인자로 받아 세션 기록의 attachment를 해석할 수 있다. 이미지 자체를 문자열로 재생성하는 방식이 아니다.

### RAG의 개념적 데이터 흐름

```text
User question
    -> model selects search tool
    -> Spotlight index retrieves relevant app data
    -> model receives retrieved context
    -> answer grounded in that context
```

세션 241은 Spotlight 검색 도구의 존재와 활용 목적을 소개한다. 검색 인덱스의 상세 구성이나 권한, 검색 결과 hydration 구현은 [LLM search using Core Spotlight — 246](https://developer.apple.com/videos/play/wwdc2026/246/)에서 다룬다.

### 📖 Tool calling 보충

출처: [Expanding generation with tool calling](https://developer.apple.com/documentation/foundationmodels/expanding-generation-with-tool-calling)

도구는 앱이 제공하는 데이터 조회나 동작을 모델에 연결한다. 모델이 도구를 선택하고 인자를 생성하면 앱의 `call(arguments:)`가 실행되고 결과가 모델로 돌아간다. 여러 호출이 동시에 일어날 수 있으므로 공유 상태와 외부 부작용을 안전하게 관리한다.

---

## 🔀 Dynamic Profiles — Agentic app의 핵심

Crafts 데모는 사진 분석 결과를 journal에 저장한 뒤 brainstorming으로 전환한다. 기존에는 transcript를 옮기며 세션을 재생성했지만, `DynamicProfile`은 하나의 세션에서 지시문·도구·모델을 전환한다.

### 기존 구조와 변경점

| 관심사 | 수동 구성 | Dynamic Profile |
|---|---|---|
| 모드 전환 | 세션 재생성 | 활성 profile 선택 |
| 대화 기록 | 명시적 전달 | 단일 세션에서 유지 |
| 도구 | 모드별 수동 주입 | profile body에서 선언 |
| 모델 | 새 세션에 주입 | `.model(...)` |
| Reasoning | 요청 옵션 관리 | `.reasoningLevel(...)` |

### 단일 Profile에서 시작하기

다음 코드는 발표 구조를 다른 이름과 지시문으로 재구성한 예시이며 실제 앱의 도구 구현은 생략했다.

```swift
struct AnalysisProfile: LanguageModelSession.DynamicProfile {
    var body: some DynamicProfile {
        Profile {
            Instructions {
                "Inspect the craft and record its materials."
            }
            SaveCraftDetailsTool()
        }
    }
}

let craftSession = LanguageModelSession(profile: AnalysisProfile())
```

### 상태에 따라 Profile 전환

```swift
struct JournalProfile: LanguageModelSession.DynamicProfile {
    let state: JournalState

    var body: some DynamicProfile {
        if state.isBrainstorming {
            Profile {
                Instructions {
                    "Suggest new craft ideas from the journal."
                }
                SaveIdeasTool()
            }
            .model(state.cloudModel)
            .reasoningLevel(.deep)
        } else {
            Profile {
                Instructions {
                    "Analyze craft images and record findings."
                }
                SaveCraftDetailsTool()
                EnterBrainstormModeTool(state: state)
            }
        }
    }
}
```

`JournalState`, `SaveCraftDetailsTool`, `SaveIdeasTool`, `EnterBrainstormModeTool`은 설명용 앱 타입이다. 상태는 observable 데이터 모델에 두고 모드 변경 도구를 통해 전환할 수 있다. 데이터 저장과 상태 변경은 앱이 수행한다.

```text
Craft analysis (local)
  -> save findings
  -> update app mode
  -> next request resolves brainstorm profile
  -> PCC + deep reasoning
  -> save ideas
```

### 📖 공식 문서 보충: DynamicInstructions와 DynamicProfile

출처: [Composing dynamic sessions with instructions and profiles](https://developer.apple.com/documentation/foundationmodels/composing-dynamic-sessions-with-instructions-and-profiles)

| 구성 요소 | 역할 |
|---|---|
| `DynamicInstructions` | 요청 전 지시문·도구 재평가, 여러 항목 조합 가능 |
| `LanguageModelSession.Profile` | 지시문·도구 및 모델 설정 결합 |
| `LanguageModelSession.DynamicProfile` | 조건에 따라 정확히 하나의 profile 선택 |

다음 모델 요청 시 새 profile의 설정이 반영된다. `DynamicProfileBuilder`는 단일 활성 profile이라는 제약을 컴파일 시 검사한다. 따라서 여러 독립 `if`로 profile을 추가하는 대신 `if/else`나 `switch`를 사용한다.

### Modifier 우선순위

1. `respond` 호출 지점의 generation options
2. 활성 profile에 가장 가까운 modifier
3. 상위 dynamic profile modifier (기본값)

라이프사이클 callback은 값의 override와 달리 중첩된 profile의 callback이 함께 실행된다.

| Modifier | 시점 |
|---|---|
| `.onActivate` | 활성화 |
| `.onDeactivate` | 비활성화 |
| `.onPrompt` | prompt 추가 후 모델 요청 전 |
| `.onResponse` | 응답 생성 후 |
| `.onToolCall` | 도구 실행 시 |
| `.onToolOutput` | 도구 출력 생성 시 |

Callback에서 던진 오류는 세션 호출로 전달된다. 권한 정책 검증 등에 활용할 수 있다. 캐시 활용을 위해 조건부 지시문과 도구를 가능한 한 기존 구성 뒤에 추가한다.

### 운영 시 검토할 설계 항목 (재구성)

- Local에서 cloud로 이동할 때 이전 history 중 전달할 정보의 범위를 검토한다.
- Tool 이름·인자·동작이 모델 전환 후에도 의도대로 작동하는지 테스트한다.
- 세션 상태를 명시적 앱 상태와 연결하고 도구 호출에 의한 상태 변경을 기록한다.
- 오류, quota 소진, 취소, 재시도에 대한 대체 경로를 준비한다.
- 사용자 권한과 부작용이 있는 동작을 모델의 자유로운 판단에만 맡기지 않는다.

---

## 📊 Evaluations

비결정적 모델 출력은 Evaluations를 이용해 정량적으로 평가한다. 프롬프트와 모델 변경의 품질 영향을 비교하는 과정이 중요하다.

### 평가 계획 예시 (설명용, 세션의 실제 측정 결과가 아님)

| 평가 항목 | 평가 데이터 | 관찰 값 |
|---|---|---|
| Image understanding | 정답이 표시된 craft 사진 | 재료·색상 분류 정확도 |
| Tool calling | 도구 사용이 필요한 요청 | 올바른 도구 및 인자 선택 |
| Mode routing | 분석과 아이디어 생성 요청 | 목표 profile 도달 여부 |
| RAG | 정답이 인덱스에 있는 질문 | 근거 일치 여부 |
| Performance | 고정 prompt 집합 | 응답 지연·토큰 사용량 |
| Reliability | quota 및 오류 조건 | 대체 경로 성공률 |

변경 전후 동일한 데이터셋을 사용한다. 평균 점수뿐 아니라 실패 사례를 확인하고 정확도와 속도 사이의 trade-off를 고려한다.

관련 세션: [Meet the Evaluations framework — 298](https://developer.apple.com/videos/play/wwdc2026/298/), [Create robust evaluations for agentic apps — 299](https://developer.apple.com/videos/play/wwdc2026/299/).

---

## 💻 macOS 27: fm CLI

`fm`으로 터미널에서 모델을 호출하며 대화 실험과 이미지 기반 파일명 생성, 스크립트 자동화가 가능하다.

### 📖 심화 세션 보충: CLI 사용법

출처: [Build AI-powered scripts with the fm CLI and Python SDK — 334](https://developer.apple.com/videos/play/wwdc2026/334/)

macOS 27에 기본 포함된 `fm`의 명령:

| 명령 | 용도 |
|---|---|
| `fm` | 명령 목록 |
| `fm chat` | 대화형 실험 |
| `fm respond` | 단발 응답 및 스크립트 |
| `fm schema object` | 구조화 출력 schema |
| `fm respond --help` | 옵션 확인 |

설명용 명령:

```bash
fm respond "Describe the valley fold technique."
fm respond "Suggest a filename for this craft photo." --image craft.jpg
fm respond "Propose a detailed crafting plan." --model pcc
```

대화형 모드의 `/model`로 모델을 바꾸고 `/save`로 대화를 저장할 수 있다. `--schema`를 사용하면 JSON 결과를 후속 스크립트에 연결할 수 있다.

파일 이동처럼 부작용이 있는 자동화는 출력 검증·dry-run·사용자 확인을 별도로 구성하는 것이 바람직하다. 이는 본 문서의 구현 체크 항목이다.

---

## 🐍 Foundation Models SDK for Python

Python에서도 Apple 온디바이스 모델을 활용한다. 세션 241은 모델 availability 확인과 기본 응답 생성을 시연한다.

심화 세션 334 기준: Apple Silicon Mac, Xcode, Python 3.10 이상이 필요하며 설치 명령은 `pip install apple_fm_sdk`다. 텍스트·이미지, streaming, tool calling, guided generation을 활용할 수 있다.

```python
import asyncio
import apple_fm_sdk as fm

async def main():
    local_model = fm.SystemLanguageModel()
    available, reason = local_model.is_available()
    if not available:
        print(reason)
        return
    assistant = fm.LanguageModelSession(model=local_model)
    result = await assistant.respond(prompt="Suggest three paper crafts.")
    print(result)

asyncio.run(main())
```

위는 단독 스크립트 형태로 재구성한 예제다. Swift 코드와 달리 Python SDK의 실제 API 지원 범위를 별도로 확인한다.

심화 세션은 Jupyter에서 여러 프롬프트의 결과를 생성한 뒤 Pandas로 정리하고 judge model로 평가하는 과정도 소개한다. Python 기반 실험과 Swift 앱의 배포 구현을 분리해 비교할 수 있다.

---

## 🌐 Open source 및 Framework Utilities

Apple은 Foundation Models의 core와 별도 Utilities 패키지를 오픈소스로 공개하는 방향을 발표했다. Utilities는 OS 릴리스 사이에도 발전하는 실험적 구성 요소를 제공한다.

| 구성 | 용도 |
|---|---|
| Core framework | 공통 모델 인터페이스 및 세션 |
| Transcript management modifiers | 기록 관리 |
| Skill API | 필요한 절차적 지식 로딩 |
| Chat Completions compatible model | 호환 서버 연결 |

Linux에서 Swift 기반 LLM 애플리케이션을 구성할 수 있는 방향도 소개한다. 이것이 Apple의 온디바이스 모델 또는 PCC가 모든 Linux 환경에서 직접 실행된다는 뜻은 아니다. 공개된 패키지의 실제 버전과 플랫폼별 구현 지원 범위는 별도 확인이 필요하다.

---

## 📋 구현 체크리스트

아래는 발표 및 보충 문서에서 도출한 점검 항목이며 Apple이 그대로 제공한 체크리스트는 아니다.

### Model / context
- [ ] 모델 availability와 OS 버전 확인
- [ ] `contextSize`의 하드코딩 제거
- [ ] token count 및 대화 기록의 크기 점검
- [ ] 모델별 modality와 tool calling 지원 차이 검증
- [ ] PCC entitlement와 일일 quota 확인
- [ ] PCC 연결 실패 시 대체 경로 검토
- [ ] 외부 공급자 인증 정보의 안전한 보관
- [ ] 사용량과 과금 지표 분리

### Vision / RAG
- [ ] 입력 이미지 방향 및 크기 확인
- [ ] `Attachment`의 label 지정 여부 확인
- [ ] OCR·barcode 도구 필요성 검토
- [ ] structured output에 대한 오류 처리
- [ ] Spotlight 인덱스의 데이터 최신성과 접근 범위 확인

### Agentic workflows
- [ ] 앱 상태와 profile selection 연결
- [ ] 한 시점에 하나의 활성 profile 구성
- [ ] 모드별 도구와 지시문 최소화
- [ ] 모델 전환 시 history 및 개인정보 경계 검토
- [ ] 도구 실행 권한과 부작용 검증
- [ ] profile modifier 우선순위 테스트
- [ ] 전환·도구 실패·quota 상황 재현

### Quality / tooling
- [ ] 대표 평가 데이터셋 준비
- [ ] 모델·프롬프트 변경 전후 비교
- [ ] 품질·latency·token 사용량 측정
- [ ] fm CLI로 빠른 실험
- [ ] Python SDK 기반 평가 파이프라인 필요성 검토
- [ ] 공개 패키지의 실제 배포 조건 확인

---

## 🧠 핵심 메시지

모델 자체와 모델을 활용하는 앱의 실행 흐름을 분리한다. 어떤 모델이 적합한지, 어떤 정보와 도구를 제공할지, 언제 다른 profile로 전환할지를 앱의 요구사항에 맞춰 구성하고 평가한다.

## 🔗 공식 자료

- [WWDC26 241 — What's new in the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2026/241/)
- [WWDC26 242 — Build agentic app experiences with the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2026/242/)
- [WWDC26 319 — Build with the new Apple Foundation Model on Private Cloud Compute](https://developer.apple.com/videos/play/wwdc2026/319/)
- [WWDC26 339 — Bring an LLM provider to the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2026/339/)
- [WWDC26 237 — What's new in image understanding](https://developer.apple.com/videos/play/wwdc2026/237/)
- [WWDC26 246 — LLM search using Core Spotlight](https://developer.apple.com/videos/play/wwdc2026/246/)
- [WWDC26 298 — Meet the Evaluations framework](https://developer.apple.com/videos/play/wwdc2026/298/)
- [WWDC26 334 — Build AI-powered scripts with the fm CLI and Python SDK](https://developer.apple.com/videos/play/wwdc2026/334/)
- [Composing dynamic sessions with instructions and profiles](https://developer.apple.com/documentation/foundationmodels/composing-dynamic-sessions-with-instructions-and-profiles)
- [Analyzing images with multimodal prompting](https://developer.apple.com/documentation/foundationmodels/analyzing-images-with-multimodal-prompting)
- [Adding server-side intelligence with Private Cloud Compute](https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute)
- [Expanding generation with tool calling](https://developer.apple.com/documentation/foundationmodels/expanding-generation-with-tool-calling)

### 작성 범위 및 검증 한계

세션 241의 공식 transcript와 Code 섹션을 확인했고, 세션이 링크한 공식 API 문서 및 명시한 심화 자료를 보충 근거로 사용했다. 원문 코드를 그대로 복제하지 않고 설명용으로 재구성했으므로 앱 타입, 초기화, 에러 처리 등 주변 구현은 추가해야 한다. Swift·Python SDK 컴파일 및 실제 기기 실행은 검증하지 않았다. 발표 당시 지원 및 정책을 문서화한 것으로, 현재 배포 상태나 과금 조건을 독립적으로 보증하지 않는다.
