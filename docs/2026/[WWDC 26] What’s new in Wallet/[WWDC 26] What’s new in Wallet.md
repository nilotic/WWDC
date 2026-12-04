# WWDC26 — What’s new in Wallet

- **Session:** 209
- **Presenter:** Shaun
- **Source:** https://developer.apple.com/videos/play/wwdc2026/209/
- **작성 기준:** Apple 공식 전체 transcript 및 Code 섹션. Pass Designer 소개 페이지, Pass.Barcodes 문서, Apple Pass Builder 공개 저장소 README를 보충 자료로 구분하여 사용.
- **주제:** Wallet Passes, Poster Generic, Barcodes, Featured Actions, Pass Designer, Pass Builder, Swift on Server

---

## 🎯 한 줄 요약

Wallet 패스의 표현력과 상호작용을 확장하고, 시각적 템플릿 설계에서 서버 개인화·서명까지 이어지는 발급 파이프라인을 단순화한다.

## 🧭 세션 구성

| 시간 | Chapter |
|---|---|
| 0:01 | Introduction |
| 0:40 | Poster Generic |
| 2:36 | Barcodes |
| 4:27 | Featured actions |
| 5:46 | Developer tools |
| 5:47 | Pass Designer |
| 10:40 | Pass Builder |
| 13:50 | Personalizing a pass template |
| 15:01 | Next steps |

## 🖼️ Poster Generic

`posterGeneric`은 iOS 27부터 지원하는 이미지 중심 패스 스타일이다. 멤버십·포인트 카드 등에 적합하며, 배경 이미지, primary logo, header fields, primary fields, footer, barcode로 구성된다. Footer는 첫 항목만 표시된다. iOS 26 이하를 위해 `generic`을 함께 정의한다.

### JSON 구조 예시 (설명용 재구성)

```json
{
  "posterGeneric": {
    "headerFields": [{"key": "member", "label": "Member", "value": "A102"}],
    "primaryFields": [{"key": "name", "value": "Milo"}],
    "footerFields": [{"key": "plan", "value": "Annual membership"}]
  },
  "generic": {
    "headerFields": [{"key": "member", "label": "Member", "value": "A102"}],
    "primaryFields": [{"key": "name", "label": "Name", "value": "Milo"}],
    "footerFields": [{"key": "plan", "value": "Annual membership"}]
  }
}
```

위 코드는 스타일 부분만 표현한 발췌형 JSON으로, 완전한 `pass.json`은 아니다. 실제 패스에는 발급자 식별 정보와 필요한 리소스 및 서명이 추가되어야 한다.

### 설계 검토 포인트 (구현 체크)

- 두 스타일에서 동일한 멤버십 정보를 유지하되 각 레이아웃에 맞게 필드를 배치한다.
- 이미지가 어둡거나 밝은 경우에도 필드 텍스트를 읽을 수 있는지 확인한다.
- 이미지 비율 및 개인별 사진의 crop 결과를 검토한다.
- 중요한 식별 정보가 장식용 이미지나 footer에만 들어가지 않도록 한다.
- 두 스타일을 지원하는 기기에서 실제 발급 결과를 각각 확인한다.

## 🏷️ Barcode — 신규 포맷과 하위 호환성

세션에서 발표한 추가 포맷: EAN-13, Code 39, Codabar, ITF(Interleaved 2 of 5). `barcodes` 배열은 우선순위대로 제공한다. 신규 포맷만 넣으면 이전 OS에서 바코드가 표시되지 않을 수 있으므로 수기 입력 경로도 준비한다.

### 공식 Pass.Barcodes 문서 보충

출처: https://developer.apple.com/documentation/walletpasses/pass/barcodes-data.dictionary

| 분류 | 지원 포맷 |
|---|---|
| 기존 | QR, PDF417, Aztec, Code 128 |
| iOS 27 추가 | EAN-13, Code 39, Codabar, ITF |

Apple 문서는 EAN-13을 먼저 넣고 QR을 뒤에 넣은 배열에서 최신 OS는 EAN-13, 이전 OS는 QR을 표시하는 예시를 설명한다. 따라서 배열의 순서는 시각적 선호도만이 아니라 판독 환경과 OS 호환성을 결정하는 설정이다.

### 예시: Codabar 우선, QR fallback

```json
{
  "barcodes": [
    {
      "format": "PKBarcodeFormatCodabar",
      "message": "A123456A",
      "messageEncoding": "iso-8859-1"
    },
    {
      "format": "PKBarcodeFormatQR",
      "message": "A123456A",
      "messageEncoding": "iso-8859-1"
    }
  ]
}
```

설명용 데이터이며 실제 스캐너의 Codabar 시작/종료 문자 규칙과 백엔드 식별자 정규화는 별도로 검증해야 한다. 세션의 Code 섹션은 Codabar와 QR을 동일한 메시지로 제공하는 배열 예제를 보여준다. 일부 원문 JSON에는 쉼표가 생략되어 있으므로 위 예제에서는 유효한 JSON 구문으로 재구성했다.

### 운영 테스트 매트릭스 (추가 검토 제안)

| OS/장비 조건 | 기대하는 검증 결과 |
|---|---|
| iOS 27 + 신규 포맷 판독기 | 첫 번째 포맷 정상 인식 |
| 이전 iOS + QR 판독기 | fallback 표시 및 인식 |
| iOS 27 + QR 전용 판독기 | 첫 포맷과 현장 장비가 맞지 않는 문제 확인 |
| 카메라/스캐너 장애 | 표시된 회원 번호로 업무 지속 |
| 다양한 화면 밝기 | 실제 판독 성공 여부 확인 |

**중요:** OS가 지원하는 포맷과 현장의 스캐너가 읽을 수 있는 포맷은 별개의 조건이다. 배열 제공만으로 모든 물리적 판독기의 호환성이 해결된다고 가정하지 않는다.

## ⚡ Featured Actions

iOS 27에서는 모든 패스 스타일에 `featuredActions`를 적용할 수 있다. 각 action은 고유 identifier, type, 값(URL 등)을 가진다. 시스템이 아이콘과 현지화된 액션을 패스 아래에 표현하며 최대 두 개를 우선순위대로 제공한다.

```json
{
  "featuredActions": [
    {
      "identifier": "benefits-link",
      "type": "membershipBenefits",
      "url": "https://example.org/members/benefits"
    }
  ]
}
```

세션 예제를 바탕으로 URL 및 식별자를 변경한 설명용 JSON이다. `membershipBenefits`는 발표에서 혜택 조회에 사용한 타입이다. `viewMembership`은 서버 데모의 타입 문자열로 등장한다. 모든 타입과 필수 값의 목록을 세션에서 열거하지는 않는다.

### 활용 시 검토할 점 (구현 제안)

- 패스 자체가 보여주는 정보와 링크로 이동한 뒤 할 일을 구분한다.
- 자주 필요한 기능부터 action 배열에 배치한다.
- 만료된 링크, 인증이 필요한 URL, 접속 실패 시 동작을 확인한다.
- 구형 OS에서는 featured action에 의존하지 않고도 핵심 업무를 완료할 수 있도록 한다.
- URL에 비밀 인증정보나 불필요한 개인 식별 정보를 직접 넣지 않는다.

---

## 🎨 Pass Designer — 템플릿 설계

세션의 반려견 데이케어 시연은 사진·회원번호·이름·좋아하는 장난감·PDF417·로고·footer를 구성하고 `.pkpasstemplate`로 저장한다. Poster Generic의 첫 primary field에서 label을 생략하면 값이 큰 제목으로 나타난다.

### 공식 소개 페이지 보충

출처: https://developer.apple.com/pass-designer

Pass Designer는 **macOS 27 이상**에서 실행하는 Mac 앱이다. Apple 제공 템플릿 또는 기존 디자인으로 시작하여 기기에서 실제 사용하는 렌더링 기반의 iPhone 및 Apple Watch 미리보기를 실시간 확인할 수 있다.

| 편집 영역 | 확인할 수 있는 내용 |
|---|---|
| Identity & Signing | 패스 식별 및 서명 설정 |
| Style | 스타일, 배경색, 전경색, label 색상 |
| Images | 로고, 배경, strip 등 이미지 |
| Fields | 표시 정보의 키·라벨·값 |
| Barcode & NFC | 판독에 필요한 데이터 및 포맷 |
| Semantics | 지원하는 패스의 구조화된 데이터 |
| Validation | 필수 값 누락과 예상하지 못한 정의 |

이벤트 티켓·탑승권 등의 semantic tags는 날짜, 장소, 항공편 같은 구조화된 정보를 제공한다. 시스템의 Siri Suggestions, Calendar, Maps 기능과 연결될 수 있다. Designer에서 semantic 및 non-semantic 레이아웃을 비교하고 이전 OS에 대응하는 구조를 생성할 수 있다.

### 템플릿과 발급 산출물의 차이

| 파일 | 역할 |
|---|---|
| `.pkpasstemplate` | 디자인·필드·리소스를 재사용하기 위한 입력 템플릿 |
| 개인화된 pass package | 특정 회원 또는 티켓에 맞게 값을 반영한 중간 산출물 |
| `.pkpass` | 서명하여 Wallet에 배포하는 최종 파일 |

템플릿과 최종 발급 파일을 구분한다. 디자인 변경을 위해 모든 사용자별 파일을 수동 편집할 필요가 없는 구조다.

### 시연의 필드 매핑 정리

| 화면의 값 | 서버 개인화 입력 |
|---|---|
| Member ID | 회원 식별자 |
| Dog name | 이름 |
| Loves | 좋아하는 장난감 |
| Background | 개인별 사진 URL |
| PDF417 | 회원 식별자 |
| Featured action | 멤버십 조회 URL |

**원문 불일치:** 발표 중 header field 키를 `DOG_ID`로 설정한다고 설명하지만 서버 코드에서는 `MEMBER_ID`를 사용한다. `setValue(_:forKey:)`를 사용할 때 실제 템플릿과 서버의 키를 동일하게 관리해야 한다.

---

## 🛠️ Pass Builder — Swift on Server

세션은 `PassPackage`, `PassImage`, `Pass.Barcode`, `Pass.Action`, `PassCertificate`, `PassSigner`를 통해 템플릿을 로드하고 개인화·서명하는 흐름을 소개한다. 서명 과정은 manifest 생성, detached signature 생성, 압축 및 `.pkpass` 산출을 포함한다.

### 공개 저장소 보충: 설치 및 요구사항

출처: https://github.com/apple/pass-builder

Apple의 공개 README에서 확인한 내용:

- Swift 6.3 이상
- macOS 14 이상 또는 Linux
- 현재 README는 early preview 상태로 설명하며 API 안정성을 보장하지 않는다.
- Swift library와 `buildpass` CLI를 제공한다.
- 프로그램으로 패스를 직접 만들거나 Pass Designer 템플릿을 가져올 수 있다.

README에서 사용한 dependency 버전은 `0.1.0`이다. 최신 릴리스 버전이라는 의미는 아니다.

```swift
// Package.swift 내 dependencies에 추가하는 설명용 부분 코드
.package(url: "https://github.com/apple/pass-builder.git", from: "0.1.0")

// 서버 target의 dependencies에 추가
.product(name: "PassBuilder", package: "PassBuilder")
```

세션의 `Package.swift` 예제는 로컬 패키지 경로를 사용하는 반면 위 코드는 원격 저장소를 사용하는 구성이다.

### 템플릿 개인화: 세션 API와 데이터 흐름

```text
Member record
   ├─ ID, name, favorite toy
   ├─ photo URL
   └─ membership URL
          ↓
.pkpasstemplate → PassPackage
          ↓
field values / background / barcode / actions
          ↓
validation → signing → .pkpass
```

다음은 세션에서 확인한 개인화 API를 이용한 설명용 부분 코드이다. 타입의 실제 initializer와 property는 사용하는 패키지 버전과 대조해야 한다.

```swift
// member, package는 준비되어 있다고 가정
package.pass.fields.setValue(member.name, forKey: "DOG_NAME")
package.pass.fields.setValue(member.id, forKey: "DOG_ID")
package.pass.fields.setValue(member.favoriteToy, forKey: "LOVES")
package.background = PassImage(url: member.photoURL)
package.pass.barcodes = [
    Pass.Barcode(message: member.id, format: .pdf417)
]
```

`DOG_ID`는 발표의 템플릿 설정에 맞춘 키로 통일한 것이다. 세션의 `featuredActions` 예제에서는 `Pass.Action`으로 멤버십 조회 링크를 추가한다. 해당 부분은 API 버전을 확인한 뒤 작성한다.

### 공개 README 기준 로드·검증·서명

다음은 README의 API 형태를 참고하여 변수명과 경로를 바꾼 설명용 코드이다. 세션 슬라이드의 코드와 하나의 컴파일 가능한 프로젝트로 검증한 것은 아니다.

```swift
import Foundation
import PassBuilder

let template = URL(filePath: "/srv/templates/membership.pkpasstemplate")
let pass = try PassPackage(url: template)
pass.pass.serialNumber = "membership-A102"

let validation = PassValidator().validate(pass)
for problem in validation.issues {
    print(problem)
}

let certificate = try PassCertificate(
    url: URL(filePath: "/run/secrets/pass.p12"),
    password: certificatePassword // 안전한 경로로 주입한 값
)
let intermediate = try PassCertificate(
    url: URL(filePath: "/run/secrets/wwdr.cer")
)
let signer = PassSigner(
    passCertificate: certificate,
    wwdrCertificate: intermediate
)
try await signer.signPass(
    pass,
    destination: URL(filePath: "/srv/passes/A102.pkpass")
)
```

`certificatePassword`는 호출자가 공급하는 변수다. 실제 서비스에서는 validation 결과에 따라 발급 중단 정책을 추가한다. 위 코드는 validation issue를 출력하는 예시이며 모든 issue를 허용하라는 의미가 아니다.

### 세션 코드와 공개 README의 차이

| 항목 | 세션 Code 섹션 | 공개 README |
|---|---|---|
| 템플릿 초기화 | `PassPackage(url: "...")` | `try PassPackage(url: URL)` |
| WWDR 인자 | `wwdrCertifiate:` (원문의 철자) | `wwdrCertificate:` |
| 서명 | `try signer.signPass(..., writingTo: ...)` | `try await signer.signPass(..., destination: ...)` |
| 출력 경로 | `URL(string:)` 예시 | `URL(filePath:)` |
| 검증 | 세션은 서명 흐름 중심 | `PassValidator().validate(...)` |

두 코드 버전의 차이를 임의로 동일 API라고 간주하지 않는다. 위 README 기준 예시는 실제 패키지 빌드 또는 인증서를 이용한 서명 테스트를 수행하지 않았다.

### 인증서 구성

README에서는 발급할 패스의 `passTypeIdentifier`에 대응하는 Pass Type ID 인증서(.p12)와 WWDR intermediate certificate를 요구한다. 패스 유형과 인증서가 일치해야 한다.

발급 서비스 구현 시 검토할 추가 사항:

- 개인 키와 인증서 암호를 저장소·로그에 노출하지 않는다.
- 템플릿의 식별자와 발급 인증서의 관계를 배포 시점에 검증한다.
- 실패한 서명 파일이 배포 경로로 공개되지 않도록 한다.
- 파일 생성 성공만 아니라 Wallet에 실제로 추가되는지 테스트한다.

## 🌐 비 Swift 서버와의 통합

세션은 Java에서는 swift-java 바인딩을, 다른 언어에서는 공개 protobuf 정의와 `buildpass` 실행 파일을 이용하는 경로를 제시한다.

### CLI — 공개 README의 명령 구조

아래 예시는 README를 바탕으로 입력 및 출력 경로를 변경했다.

```bash
buildpass personalize ./membership.pkpasstemplate \
  --protobuf ./member.pb \
  --output ./member.pass

buildpass validate ./member.pass

buildpass sign ./member.pass \
  --pass-certificate /run/secrets/pass.p12 \
  --wwdr-certificate /run/secrets/wwdr.cer
```

README의 인증서 암호 환경변수는 `BUILDPASS_PASS_CERTIFICATE_PASSWORD`이다. 값이 없으면 대화형 입력을 요청한다. CI나 서버 환경에서는 안전한 비밀 관리 방식으로 공급한다.

### 아키텍처 비교 (설계 제안)

| 경로 | 장점 | 확인할 사항 |
|---|---|---|
| Swift API | 타입 기반으로 서버 데이터 모델과 결합 | 라이브러리 버전·빌드 환경 |
| swift-java | Java 서비스에서 Swift API 바인딩 활용 | 네이티브 바인딩 빌드 및 배포 |
| protobuf + CLI | 서버 언어와 패스 도구의 분리 | 스키마 버전, 프로세스 오류, 중간 파일 관리 |

어떤 통합 방식을 선택하든 템플릿 버전과 개인화 데이터 계약을 함께 관리하고, 발급 성공 여부를 최종 결과에서 확인하는 구조가 필요하다.

---

## 📋 구현 및 검증 체크리스트 (추가 설계 제안)

### 디자인 및 OS 호환성

- [ ] 최신 OS 전용 스타일이 필요한지 결정
- [ ] 이전 OS용 레이아웃 구성
- [ ] 필드 가독성과 이미지 crop 확인
- [ ] footer에 복수 필드를 넣었을 때 표시 결과 확인
- [ ] Designer에서 iPhone·Apple Watch preview 및 validation 확인
- [ ] 실기기에서 최종 렌더링 검증

### 판독 환경

- [ ] 현장 스캐너별 지원 포맷 조사
- [ ] OS별 barcode 선택 결과 검증
- [ ] 바코드 데이터의 문자 집합과 길이 검증
- [ ] 수기 입력 시 동일한 회원을 식별하는지 확인
- [ ] 판독 실패 및 현장 대응 절차 마련

### 사용자 액션

- [ ] 고객이 실제로 필요로 하는 URL과 액션 유형 확인
- [ ] 두 개 이하로 설정하고 우선순위 결정
- [ ] 인증·만료·오류 상황에서 링크 테스트

### 서버 발급

- [ ] 실제 템플릿 키와 서버 키의 일치 확인
- [ ] 템플릿과 데이터 계약 버전 관리
- [ ] 개인별 사진·식별자·링크의 매핑 검증
- [ ] 개인화 산출물에 validation 적용
- [ ] 인증서와 패스 유형의 일치 확인
- [ ] 비밀정보를 코드에서 분리
- [ ] 서명 실패 시 미완성 파일 배포 방지
- [ ] 실제 Wallet 추가 및 현장 판독 통합 테스트
- [ ] 사용 중인 Pass Builder 버전에서 API 컴파일 확인

## 🧠 핵심 메시지

디자인 템플릿, 사용자별 데이터, 발급 과정의 책임을 분리하는 구조가 이번 업데이트의 중심이다. 하위 OS와 실제 판독 환경을 함께 고려해 디자인과 발급 파이프라인을 검증해야 한다.

## 🔗 공식 참고 자료

- [WWDC26 209 — What's new in Wallet](https://developer.apple.com/videos/play/wwdc2026/209/) — 공식 transcript 및 Code 섹션
- [Pass Designer](https://developer.apple.com/pass-designer) — 도구 소개 및 다운로드
- [Pass Builder — Apple GitHub](https://github.com/apple/pass-builder) — 공개 README, 요구사항, API, CLI
- [Pass.Barcodes](https://developer.apple.com/documentation/walletpasses/pass/barcodes-data.dictionary) — 포맷 및 OS별 fallback
- [Creating a pass with Pass Designer](https://developer.apple.com/documentation/walletpasses/creating-a-pass-with-pass-designer) — 추가 참고 링크; 이번 작성에서 문서 본문은 확인하지 못함

관련 세션: WWDC25 What's new in Wallet, Explore Swift and Java interoperability, WWDC24 What's new in Wallet and Apple Pay.

**검증 범위:** 공식 세션의 전체 transcript 및 Code 섹션을 확인했다. 보충 정보는 위의 공개 문서·README를 근거로 구분했다. 코드와 테스트 매트릭스는 설명용 재구성 및 구현 제안이며 실제 SDK 컴파일, 패스 서명, 실기기/스캐너 테스트는 수행하지 않았다.
