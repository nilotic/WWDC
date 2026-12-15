# WWDC26 — What’s new in Xcode 27

- **Session:** 258
- **Speakers:** Jake, Breckin (Xcode team)
- **Source:** https://developer.apple.com/videos/play/wwdc2026/258/
- **작성 기준:** Apple 공식 전체 transcript 및 연결된 Xcode updates. 심화 설명은 별도 관련 공식 세션을 참조하며 출처를 구분한다.
- **확인일:** 2026-12-07
- **범위:** IDE, Coding Intelligence, Device Hub, Localization, Organizer, Instruments, Xcode Cloud

---

## 🎯 한 줄 요약

Xcode 27은 코드 편집뿐 아니라 아이디어 탐색, Agent 협업, 실제 기기 검증, 다국어 지원, 출시 후 성능 분석과 CI/CD를 하나의 개발 환경에 연결한다.

## 🧭 세션 구성

| 시간 | Chapter |
|---|---|
| 0:07 | Introduction |
| 1:01 | Workspace & Toolbar |
| 2:13 | Themes |
| 5:04 | Inline Issues |
| 6:08 | New Project Workflows |
| 8:40 | Coding Agents in the Editor |
| 9:37 | Device Hub |
| 13:13 | Localization |
| 16:57 | Organizer |
| 21:07 | Instruments & Top Functions |
| 25:48 | Xcode Cloud |
| 27:51 | Next steps |

발표는 Paper Airplanes 앱을 사례로 사용한다. 전반부는 개발 환경과 기능 구현, 후반부는 현지화 및 배포 이후 품질 개선을 다룬다. 아래에서는 발표의 흐름을 유지하되, 관련 공식 세션에서 확인한 세부 기능은 별도로 표시한다. 이 세션에는 독립된 Code 섹션이 없다.

---

# 🖥️ Workspace와 Toolbar

Toolbar가 재구성되어 이전 Jump Bar에 있던 탐색 및 편집 제어가 상단으로 이동했다. 빌드 진행 상황은 제목 아래, Agent 시작 및 Scheme/Destination 선택은 중앙, Branch 선택은 하단에 배치된다. Toolbar 항목은 추가·제거·재정렬할 수 있다.

| 편집 모드 | 목적 |
|---|---|
| Canvas | Preview / Playground 결과 |
| Assistant Editor | 연관 콘텐츠 |
| Source Control | 변경 사항 검토 |

## 🎨 Themes

Settings의 Appearance에서 텍스트 및 배경 강도를 조절하고 색상 팔레트를 변경한다. 팔레트에서 개별 색상이 자동 생성되며 직접 지정한 색상은 고정된다. 기본 글꼴은 code, prose, console 용도로 설정한다. 테마는 workspace별 지정이 가능하고 글꼴 설정은 별도로 유지된다. 발표의 예시는 Neon Noir다.

### 활용 관점

- 서로 다른 앱이나 실험용 프로젝트는 다른 테마를 지정해 시각적으로 구별한다.
- 가독성을 유지하면서 장시간 편집에 맞는 배경 강도와 글꼴을 선택한다.
- 팔레트 조정 후 직접 지정했던 syntax color가 여전히 의도한 색인지 확인한다.

## 🚦 Inline Issues

편집 중 예측된 진단은 낮은 시각적 강도로 표시되고, 빌드에서 확인된 오류 및 경고와 구별된다. 빌드 후 예측은 실제 진단으로 전환되거나 사라진다.

실무에서는 편집 중 나타나는 진단과 빌드 결과를 혼동하지 않는 것이 중요하다. 예측 표시가 없다는 사실만으로 빌드 성공을 판단할 수 없으며, 일시적인 예측 진단만으로 확정 오류를 판단해서도 안 된다.

# 🧪 New Project Workflows

새 프로젝트는 이름이나 저장 위치를 먼저 결정하지 않고 실험할 수 있다. Untitled project를 저장하거나 폐기할 수 있고, 단독 Swift 파일에서도 Canvas의 Preview 및 Playground 결과를 볼 수 있다.

| 시작 형태 | 적합한 목적 |
|---|---|
| App | SwiftUI 앱 프로토타입 |
| Command Line Tool | UI 없는 macOS 실험 |
| Swift Package | 라이브러리 및 재사용 코드 |
| Playground | 간단한 독립 Swift 코드 |

## 활용 예시 (정리자가 구성한 워크플로)

기존 앱의 기능을 즉시 수정하기보다는 작은 실험 프로젝트에서 인터페이스나 알고리즘을 검증한 뒤 실제 코드베이스로 옮길 수 있다. 실험과 제품 변경을 분리하면 불필요한 프로젝트 변경과 의존성 추가를 줄이기 쉽다. 저장하지 않은 실험 결과가 필요한 경우에는 폐기하기 전에 보존할 파일을 선택한다.

---

# 🤖 Coding Agents in the Editor

Agent 대화가 일반 editor pane에 통합된다. `/plan`으로 변경 전 계획을 논의하고, 구현 중 diff·생성 파일·스크린샷 등 산출물을 검토한다. Sidebar에서는 병렬 대화의 미확인 메시지와 사용자 입력 필요 여부를 확인한다.

## 🔎 관련 세션 259: Xcode, agents, and you

출처: https://developer.apple.com/videos/play/wwdc2026/259/

259번은 Agent를 탐색, 계획, 구현, 검증, 시각적 개선에 걸쳐 활용하는 구체적 사례를 설명한다.

| 단계 | 기능 | 확인할 결과 |
|---|---|---|
| Explore | 프로젝트 문맥 및 Apple Documentation Search | 기존 구조와 적절한 API 파악 |
| Plan | `/plan`, 질문과 답변, 메시지 대기열 | 수정 전 설계 합의 |
| Review | Markdown 계획 검토 및 편집 | 요구사항 반영 여부 |
| Implement | 코드 변경과 신규 파일을 artifact로 노출 | 실제 diff |
| Validate | Build, Preview, Test 도구 | 컴파일 및 동작 검증 |
| Refine | 이미지·문서·코드 주석으로 의도 전달 | 목표에 맞는 결과 |

Agent는 빌드 오류를 전달받아 수정 후 재시도할 수 있고, 프로젝트의 기존 테스트에 새 테스트를 추가하여 실행할 수 있다. 심화 세션의 운동 기록 앱에서는 새 테스트 12개를 통과시키는 사례를 보여준다. 다만 이는 해당 데모 결과이며 다른 프로젝트의 정확성을 보장하는 수치가 아니다.

## 📋 Agent 협업 체크리스트 (정리자 제안)

- [ ] 작업 범위, 변경 제외 대상, 기대 동작을 먼저 명확히 한다.
- [ ] 코드 수정 전 계획을 검토하고 필요한 경우 수정한다.
- [ ] 병렬 작업의 변경 파일이 겹치지 않는지 확인한다.
- [ ] diff에서 기능 변경과 무관한 리팩터링이 섞이지 않았는지 살핀다.
- [ ] 컴파일 성공 여부뿐 아니라 요구사항을 검증하는 테스트인지 확인한다.
- [ ] 생성된 Preview 및 실제 기기 UI를 확인한다.
- [ ] 민감한 데이터가 포함된 파일이나 로그를 Agent에 제공하기 전 검토한다.

---

# 📱 Device Hub

Simulator와 연결된 물리 기기를 Mac에서 직접 조작하고 평가하는 통합 앱이다. Compact window에서 빠르게 조작하고, 확장된 창의 Inspector에서 접근성·외관 설정 등을 바꾼다. Resize Mode는 macOS 27의 크기 조절 가능한 iPhone Mirroring 환경을 검증하는 데 활용된다.

## 🔎 관련 세션 260: Get the most out of Device Hub

출처: https://developer.apple.com/videos/play/wwdc2026/260/

Device Hub는 Xcode와 함께 제공되지만 독립 실행 가능하다. 세 가지 영역을 제공한다.

| 영역 | 도구 |
|---|---|
| Control | 실시간 화면 조작, 기기별 버튼, 회전, 캡처, 확대, 키보드 입력 |
| Organize | Simulator 및 기기 목록, 필터·정렬·그룹, 탭 및 다중 창 |
| Configure | Inspector의 다섯 패널 |

### Inspector

| 패널 | 역할 |
|---|---|
| Settings | 외관, 글자 크기, 위치, 오디오 |
| Diagnostics | Crash, spin 등 진단 보고서 |
| Info | 모델, 저장 공간, 식별 정보 |
| Apps | 앱 설치·삭제, 데이터 컨테이너 다운로드 및 교체 |
| Profiles | Configuration / Provisioning Profile 관리 |

### 재현 환경을 일치시키는 방법

260번의 사례는 실제 기기에서 발견한 UI 잘림을 Simulator에서 재현한다. 동일 모델의 Simulator에 앱 데이터 컨테이너를 복원하고 화면 방향, 위치, 텍스트 크기를 맞추자 문제가 나타난다. 여러 조건이 결합된 버그의 재현에 특히 유용하다.

자동화에는 `devicectl`을 활용할 수 있다. 심화 세션에서는 기기 목록, 앱 설치, 진단 수집과 JSON 출력 기반 스크립트 연동을 설명한다. 구체적인 CLI 사용법은 설치된 Xcode의 도움말을 확인한다.

## 📋 기기 검증 매트릭스 (정리자 제안)

| 변화 조건 | 검증할 항목 |
|---|---|
| 작은 폭 ↔ 큰 폭 | Navigation, Grid, 텍스트 줄바꿈 |
| 세로 ↔ 가로 | 가용 공간 변화 및 화면 상태 보존 |
| 기본 글꼴 ↔ 접근성 글꼴 | 잘림, 스크롤, 조작 요소 접근 |
| Light ↔ Dark | 색상 대비와 이미지 가독성 |
| Increased Contrast | 상태 구별 및 시각적 계층 |
| Simulator ↔ 실제 기기 | 플랫폼 기능 차이 및 실제 사용자 환경 |
| 기존 데이터 ↔ 초기 데이터 | 마이그레이션 및 상태 복구 |

---

# 🌏 Localization

Agent가 사용자 노출 문자열을 찾아 현지화 가능한 형태로 바꾸고 String Catalog를 구성할 수 있다. 발표에서는 스페인어를 먼저 적용하고, 이후 중국어 간체를 추가해 Generate Translations를 실행한다. 결과는 직접 실행해 확인하고 TestFlight의 원어민 피드백으로 보완한다.

## 🔎 관련 세션 213: Translate your app using agents in Xcode

출처: https://developer.apple.com/videos/play/wwdc2026/213/

Agent 번역은 프로젝트의 문맥과 언어별 스타일 가이드에 기반한다. SwiftUI 외부의 사용자 표시 문자열은 `String(localized:)`, `LocalizedStringResource` 등의 API로 현지화 대상을 명확히 한다.

### 설명용 Swift 예제

아래 코드는 258번의 코드가 아니라 213번의 API 설명을 바탕으로 새로 구성한 짧은 예시다. 실제 SDK 컴파일은 수행하지 않았다.

```swift
import SwiftUI
import Foundation

struct FlightSummary: View {
    var body: some View {
        Text("Flight summary", comment: "Title of the flight statistics screen")
    }
}

let message = String(
    localized: "Flight completed",
    comment: "Status shown after a flight ends"
)
```

`comment`는 같은 단어라도 화면이나 사용 목적에 따라 다른 번역이 필요할 때 문맥을 전달한다.

### 번역의 일관성과 검증

- 기존 번역을 참조해 앱 내 용어를 일치시킨다.
- 긴 번역문, 높은 글자 영역을 사용하는 언어, RTL 레이아웃을 Preview에서 확인한다.
- `TRANSLATION.md`에 제품명, 용어집, 말투 등 지침을 관리하고 `AGENTS.md`에서 필요한 경우 읽도록 안내할 수 있다.
- XLIFF에서 `state-qualifier="leveraged-mt"`를 통해 Agent가 번역한 항목을 식별할 수 있다.
- 개발자가 유창하지 않은 언어는 TestFlight에서 원어민에게 검토받는다.

### 단계별 완료 조건 (정리자 제안)

| 단계 | 완료 조건 |
|---|---|
| 문자열 준비 | 사용자 노출 문자열을 Catalog에서 관리 |
| 초벌 번역 | 선택한 언어의 필요한 항목 처리 |
| 용어 검토 | 동일 개념의 번역 및 미번역 고유명사 확인 |
| UI QA | 길이, 복수형, 줄바꿈, 읽기 방향 확인 |
| 언어 QA | 원어민의 문맥·어조·자연스러움 검토 |
| 릴리스 | 현지화 회귀 테스트 및 후속 수정 |

---

# 📊 Organizer: 출시 이후 품질 개선

Overview가 Metrics와 Diagnostics를 한 화면에 배치하고 영향이 큰 이슈를 우선 제시한다. Storage 및 확장된 Hitches 지표와 Metric Goals, Generate Recommendations가 추가된다.

## Xcode updates에서 확인한 세부 사항

출처: https://developer.apple.com/documentation/updates/xcode

| 기능 | 확인할 내용 |
|---|---|
| Insights overview | 중요한 성능 회귀와 관련 진단 |
| Storage | 릴리스별 저장 공간 추이 |
| Hitches | 스크롤 이외의 전환·연속 애니메이션 |
| Metric Goals | 비슷한 앱 및 자체 과거 성능 기준의 목표 |
| Generate Recommendations | 진단 보고서 문맥으로 Agent 대화 시작 |

### Storage와 Hitches를 나눠 보는 이유

Storage는 앱의 바이너리뿐 아니라 문서·데이터에 대한 footprint도 파악하게 해준다. Hitches는 렌더링 품질과 사용자 경험을 평가한다. Paper Airplanes 사례에서는 이미지 압축으로 앱 크기를 개선하고, 이후 릴리스에서 발견한 애니메이션 문제를 Instruments에서 조사한다.

Metric Goals는 모든 앱에 동일한 절대 기준을 강제하는 방식이 아니다. 앱의 기능과 기술적 특성이 비슷한 비교군 및 자신의 과거 추이를 참고하는 목표다. 발표에서는 launch time 외에 hang rate, disk writes, battery, storage, hitches에 대한 목표를 설명한다.

### 지표를 발견한 뒤의 대응 (정리자 제안)

| 증상 | 우선 확인할 자료 |
|---|---|
| 특정 릴리스에서 용량 급증 | 리소스 변경, 문서·캐시 증가 여부 |
| 특정 동작의 프레임 끊김 | 재현 시나리오와 CPU/렌더링 trace |
| 출시 후 hang 증가 | 진단 보고서와 해당 코드 변경 |
| 배터리 지표 악화 | 반복 연산 및 불필요한 백그라운드 작업 |

Agent가 만든 권고는 문제 해결의 출발점으로 사용한다. 원인과 수정 효과는 별도의 재현 및 측정으로 확인해야 한다.

---

# ⏱️ Instruments & Top Functions

Paper Airplanes의 애니메이션 hitch 사례에서 Top Functions가 `paperPhysics`를 지목한다. 과도한 반복 횟수를 5로 줄인 후 Simulator와 새 Instruments recording으로 개선을 확인한다. 5라는 값은 해당 데모의 의도된 반복 횟수이며 일반적인 성능 설정값이 아니다.

## 🔎 관련 세션 268: Profile, fix, and verify

출처: https://developer.apple.com/videos/play/wwdc2026/268/

| 분석 방식 | 의미 |
|---|---|
| Call Tree | 호출 계층에 따른 샘플 비용 |
| Flame Graph | 호출 경로별 비용을 시각화 |
| Top Functions | 호출 경로에 분산된 동일 함수를 모아 self weight를 비교 |
| Run Comparisons | 기준 측정과 수정 후 측정의 차이를 분석 |

Top Functions는 호출 계층을 분리하고 함수 자체에서 실행한 비용을 집계한다. 여러 경로에서 빈번하게 호출되는 함수의 비용을 알아보기 좋다. 특정 함수의 비용을 찾은 뒤에는 호출 경로를 검토해 왜 반복 실행되는지도 확인한다.

Run Comparisons는 동일한 동작에 해당하는 시간 범위 등을 맞춰 비교하는 것이 중요하다. 심화 세션에서는 `os_signpost` 구간을 이용하여 기준 trace와 개선 trace를 동일한 범위로 제한한다. 개선·회귀가 함께 나타날 수 있으므로 전체 결과를 평가한다.

## 성능 개선 절차 (정리자 재구성)

```text
Organizer에서 회귀 확인
         ↓
동일 동작 재현 + baseline 기록
         ↓
Top Functions에서 비용이 큰 함수 확인
         ↓
호출 경로와 소스 코드 검토
         ↓
원인에 해당하는 코드 수정
         ↓
동일 조건에서 새 trace 기록
         ↓
기준 측정과 비교 + 회귀 테스트
```

데모에서 사용한 Quick Open 단축키는 `Command + Shift + O`다. 파일뿐 아니라 함수 등 코드 심볼을 찾는 데에도 쓸 수 있다.

### 측정의 주의점 (정리자 제안)

- 동일한 기기와 앱 데이터, 동작 구간, 빌드 설정을 가능한 한 유지한다.
- 단지 Top Functions 목록에서 함수가 사라졌다고 모든 문제가 해결된 것으로 간주하지 않는다.
- UI의 체감 개선과 trace의 정량적 개선을 함께 확인한다.
- 하나의 함수 최적화로 다른 기능의 정확성이 손상되지 않는지 테스트한다.

---

# ☁️ Xcode Cloud

Unit 및 UI Test를 main/feature branch의 변경에 따라 실행하도록 설정하는 데모를 보여준다. 프로젝트와 팀을 확인하고 원격 저장소를 연결한 뒤 Start First Build를 실행한다. TestFlight 및 App Store 배포와도 통합된다.

## 🔎 관련 세션 261: Build, deliver, and automate with Xcode Cloud

출처: https://developer.apple.com/videos/play/wwdc2026/261/

Xcode Cloud는 빌드·테스트·배포를 workflow로 관리한다. 261번에서는 여러 플랫폼의 제품을 등록하고, TestFlight 배포 설정과 webhook 및 추가 저장소 관리를 설명한다.

| 구성 요소 | 역할 |
|---|---|
| Product | 빌드·배포할 앱 |
| Workflow | 실행 조건 및 Build / Test / Archive 작업 |
| Repository | 소스 코드와 추가 의존성 제공 |
| Distribution | TestFlight 등 배포 |
| Webhook | 빌드 이벤트를 외부 서비스로 전달 |

Webhook은 빌드 생성·시작·완료 이벤트를 전달할 수 있다. 프레임워크를 다른 저장소로 분리했다면 Xcode Cloud에서 추가 저장소 접근 권한을 구성한다.

## CI 운영 구성 예시 (정리자 제안, 기본값이 아님)

| Workflow | 시작 조건 | 주요 검증 |
|---|---|---|
| Feature CI | 기능 브랜치 변경 | Build, 핵심 unit test |
| Main CI | main 변경 | Build, unit test, UI test |
| Beta | 배포 승인 또는 지정 조건 | Archive, TestFlight 배포 |

실제 workflow의 시작 조건과 실행 환경은 프로젝트마다 다르게 설정한다. 자동 배포를 켜기 전에 서명, 브랜치 정책, 테스트 실패 시 처리 방식을 확인한다.

---

# 🗓️ 발표 이후 추가 사항 — 공식 Xcode updates

다음은 258번 발표에 포함된 설명이 아니라, Apple의 **September 2026** 업데이트 항목에서 별도로 확인한 내용이다.

- 새로운 JSON 프로젝트 설정 파일 형식을 지원한다. 버전 관리, 사람이 읽는 작업, Coding Agent 편집을 고려한 형식이다.
- iPhone Duo를 Preview Canvas와 Device Hub에서 테스트할 수 있다.

출처: https://developer.apple.com/documentation/updates/xcode

해당 변경의 세부 마이그레이션 조건이나 특정 마이너 버전 번호는 이 문서의 범위에 포함하지 않는다.

---

# 📋 Xcode 27 도입 체크리스트

아래는 발표 및 관련 세션의 내용을 바탕으로 정리자가 구성한 실무 점검 목록이다.

### 개발 환경

- [ ] Toolbar에서 필요한 기능을 쉽게 접근할 수 있도록 구성한다.
- [ ] Workspace별 Theme 및 글꼴 가독성을 검토한다.
- [ ] 예측 Inline Issues와 실제 빌드 진단을 구별한다.
- [ ] 새 기능의 프로토타입을 기존 제품 코드와 분리해 검증한다.

### Coding Agents

- [ ] `/plan`으로 구현 전 요구사항과 범위를 검토한다.
- [ ] Agent가 만든 코드 diff 및 신규 파일을 확인한다.
- [ ] Build, Preview, Test 결과를 각각 검토한다.
- [ ] 병렬 작업의 수정 충돌과 작업 범위 이탈을 방지한다.

### Device Hub / Localization

- [ ] Simulator와 실제 기기를 연결해 테스트한다.
- [ ] Resize Mode에서 여러 종횡비를 검증한다.
- [ ] 접근성 글꼴, 대비, Dark Mode에서 앱을 확인한다.
- [ ] 버그 재현에 필요한 설정 및 데이터를 기록한다.
- [ ] String Catalog에 사용자 노출 문자열이 반영되는지 확인한다.
- [ ] Generate Translations 결과를 검토하고 원어민 QA를 진행한다.

### 운영 / 성능 / CI

- [ ] Organizer에서 새 Storage 및 Hitches 지표를 확인한다.
- [ ] Metric Goals와 릴리스별 추이를 성능 개선에 활용한다.
- [ ] 진단에 대한 Agent 제안은 실제 재현으로 검증한다.
- [ ] Instruments의 Top Functions와 Run Comparisons를 사용해 개선 전후를 측정한다.
- [ ] Unit/UI Test를 Xcode Cloud workflow에 연결한다.
- [ ] TestFlight 배포와 브랜치별 실행 조건을 점검한다.

# 🧠 핵심 메시지

Xcode 27의 변화는 편집기의 기능 추가를 넘어 개발 과정과 품질 검증 사이의 연결을 강화하는 데 있다. Agent가 구현을 지원하더라도 설계 검토, 기기 테스트, 번역 QA, 성능 측정, 회귀 테스트는 각각 확인해야 할 독립적인 단계다. 개발 속도 개선이 실제 제품 품질 개선으로 이어지려면 각 단계의 결과를 검증하는 과정이 필요하다.

---

# 🔗 함께 보면 좋은 공식 자료

- [WWDC26 258 — What’s new in Xcode 27](https://developer.apple.com/videos/play/wwdc2026/258/)
- [Xcode updates](https://developer.apple.com/documentation/updates/xcode)
- [WWDC26 259 — Xcode, agents, and you](https://developer.apple.com/videos/play/wwdc2026/259/)
- [WWDC26 260 — Get the most out of Device Hub](https://developer.apple.com/videos/play/wwdc2026/260/)
- [WWDC26 213 — Translate your app using agents in Xcode](https://developer.apple.com/videos/play/wwdc2026/213/)
- [WWDC26 268 — Profile, fix, and verify: Improve app responsiveness with Instruments](https://developer.apple.com/videos/play/wwdc2026/268/)
- [WWDC26 261 — Build, deliver, and automate with Xcode Cloud](https://developer.apple.com/videos/play/wwdc2026/261/)

> 검증 범위: 258번 공식 전체 transcript를 확인했으며, 관련 공식 세션 및 업데이트 문서의 보충 내용을 구분했다. 설명용 Swift 코드와 IDE 조작 절차는 실제 Xcode 27에서 실행하거나 컴파일하지 않았다. 발표의 화면 캡처 및 원문 transcript는 포함하지 않는다.
