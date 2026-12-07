# WWDC26 — What’s new in WebKit for Safari 27

- **Session:** 204
- **Speaker:** Jen Simmons
- **Source:** https://developer.apple.com/videos/play/wwdc2026/204/
- **작성 기준:** Apple 공식 전체 transcript. 구현 예제는 관련 공식 세션 및 WebKit 릴리스 문서를 참고하여 별도로 재구성했다.
- **발표 시점:** Safari 27 첫 베타
- **후속 변경 확인:** 2026-12-07, Safari 27.0 및 27.2 공식 릴리스 문서 기준
- **검증 범위:** 문서 및 API 명칭 대조. 실제 Safari 렌더링과 기기별 실행 테스트는 수행하지 않았다.

---

## 🎯 한 줄 요약

Safari 27의 핵심은 웹 표준의 신기능뿐 아니라 **기존 WebKit 기능의 품질과 상호 운용성 개선**이다.

## 🧭 세션 구성

| 시간 | 주제 |
|---|---|
| 0:00 | Introduction |
| 1:07 | A year of quality improvements |
| 9:06 | CSS Grid Lanes |
| 10:06 | Customizable Select |
| 11:24 | HTML Model element |
| 12:51 | Immersive Website Environments |
| 13:38 | Web Extensions |
| 15:18 | MapKit JS |
| 15:40 | Next steps |

---

## 🛠️ 공식 세션 핵심 요약

### 품질 개선의 다섯 축

| 영역 | 발표 사례 |
|---|---|
| Compatibility | 16비트를 넘는 emoji code point를 기존 JavaScript가 잘라내는 문제를 텍스트 전달로 우회 |
| Foundations | 20년 이상 된 block-in-inline layout 구현 재작성 |
| Deep improvements | SVG Working Group 재활성화, SVG 2의 radial gradient `fx`/`fy` 명확화, 75건 이상 SVG 개선 |
| Standards alignment | CSS `random()`의 이름 범위를 요소별에서 전역 기본값으로 변경, Anchor Positioning과 View Transitions 개선 |
| Integration | `<img sizes>`에서 `min()`/`max()`/`clamp()` 지원 누락 해결 |

지난가을 이후 1,100건 이상의 개선·수정이 이루어졌다. Media, Scrolling, SVG, Accessibility, WebRTC, HTML tables도 집중 개선 대상이다. Safari뿐 아니라 WebKit·JavaScriptCore를 사용하는 앱에도 중요하다.

### 주요 기능

- **CSS Grid Lanes:** Safari 26.4에서 출시. JavaScript 없이 masonry 레이아웃을 만들고 Web Inspector의 Order Numbers와 `flow-tolerance`로 탐색 흐름을 조정한다.
- **Customizable Select:** `appearance: base-select`, `::picker`, `::checkmark`, `::picker-icon`으로 네이티브 폼 컨트롤을 꾸민다.
- **HTML Model:** visionOS에 이어 iOS·iPadOS·macOS로 확장. 3D 모델, 조명, 인터랙션 및 AR Quick Look을 지원한다.
- **Immersive Environments:** visionOS 27에서 웹 모델을 몰입형 환경으로 전환한다. Fullscreen API와 유사한 설계다.
- **Web Extensions:** 공통 코드·manifest와 Safari Web Extension Packager를 활용한다. Mac/Xcode 없이 브라우저의 App Store Connect에서 패키징·배포할 수 있다.
- **MapKit JS:** 브라우저·운영체제에 관계없이 개인정보 보호를 고려한 대화형 지도를 제공한다.

> 이하 내용은 공식 관련 세션과 WebKit 릴리스 문서를 활용한 보충 설명이다. 204번 세션 페이지에는 별도 Code 탭이 없으므로, 예제를 204번의 원본 코드라고 표시하지 않는다.

---

## 🔍 품질 개선 — 릴리스별 기술 상세

### Unicode 입력 호환성

발표의 문제를 이해하기 위한 JavaScript 예제다. 브라우저의 실제 keyboard event 구현을 재현한 코드는 아니다.

```javascript
const codePoint = 0x1F979;

console.log(String.fromCharCode(codePoint)); // UTF-16 code unit으로 변환
console.log(String.fromCodePoint(codePoint)); // Unicode code point로 변환
```

JavaScript에서 문자열을 입력받을 때는 Unicode code point와 UTF-16 code unit을 구분해야 한다. 새 애플리케이션에서는 입력 텍스트 자체를 처리하고, 숫자 코드에서 문자를 직접 복원하는 레거시 로직은 검토하는 편이 좋다. IME·조합 문자·붙여넣기를 포함한 입력 테스트도 필요하다. 이 권장사항은 예제에서 도출한 구현 체크포인트다.

### Block-in-inline layout 및 SVG

Safari 26.5의 공식 변경 목록에는 다음과 같은 실제 수정 사례가 있다.

- 다단 레이아웃 내부의 `span`에서 `getClientRects()`가 0 크기 사각형을 반환하던 문제.
- inline 내부의 block과 rendering layer가 결합할 때 잘못 그려지던 문제.
- block-in-inline 내부의 absolute positioning 요소가 인접 콘텐츠와 잘못 겹치던 문제.

SVG의 경우 기존 gradient를 시각적으로 회귀 테스트할 필요가 있다. 아래는 기본 focal point와 명시적인 focal point를 비교하기 위한 독립 예제다.

```html
<svg viewBox="0 0 240 100" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <radialGradient id="default-focus" cx="40%" cy="40%" r="60%">
      <stop offset="0%" stop-color="white" />
      <stop offset="100%" stop-color="teal" />
    </radialGradient>
    <radialGradient id="custom-focus" cx="40%" cy="40%" r="60%"
                    fx="65%" fy="65%">
      <stop offset="0%" stop-color="white" />
      <stop offset="100%" stop-color="teal" />
    </radialGradient>
  </defs>
  <rect width="100" height="100" fill="url(#default-focus)" />
  <rect x="120" width="100" height="100" fill="url(#custom-focus)" />
</svg>
```

검증 시 SVG 자체를 브라우저에서 여는 경우와 HTML 내부에 삽입한 경우를 나누고, focal point를 생략한 자산과 명시한 자산을 함께 비교한다.

### CSS `random()` — 캐시 이름의 의미 변화

Safari 26.2에서 도입되었으며, Safari 26.5부터 이름이 있는 random value는 기본적으로 전역에서 공유된다. 요소별로 독립된 값을 원하면 `element-scoped`를 명시한다. [Safari 26.5 공식 문서](https://webkit.org/blog/17938/webkit-features-for-safari-26-5/)

```css
/* 모든 카드가 동일한 무작위 크기 */
.shared-card {
  width: random(--card-size, 8rem, 12rem);
  height: random(--card-size, 8rem, 12rem);
}

/* 카드별 크기는 다르지만 각 카드는 정사각형 */
.individual-card {
  width: random(--card-size element-scoped, 8rem, 12rem);
  height: random(--card-size element-scoped, 8rem, 12rem);
}
```

| 스타일 | 이름 공유 범위 | 예상 결과 |
|---|---|---|
| `random(8rem, 12rem)` | 명시적 이름 없음 | 독립적인 값 |
| `random(--size, 8rem, 12rem)` | 전역 기본값 | 같은 이름을 공유하는 요소들의 값이 일치 |
| `random(--size element-scoped, 8rem, 12rem)` | 요소별 | 같은 요소 내부에서는 일치하지만 요소 사이에서는 독립 |

기존 26.2 기준 코드가 요소별 random 값을 전제했다면 26.5 이상에서 의도하지 않게 카드가 같은 크기가 되는지 확인한다.

### Responsive images와 CSS math functions

Safari 26.4부터 `sizes` 안에서 `min()`·`max()`·`clamp()`를 사용할 수 있다. `srcset`의 width descriptor와 결합하면 예상되는 이미지 표시 폭을 선언할 수 있다. [Safari 26.4 공식 문서](https://webkit.org/blog/17862/webkit-features-for-safari-26-4/)

```html
<img src="gallery-640.jpg"
     srcset="gallery-320.jpg 320w,
             gallery-640.jpg 640w,
             gallery-1280.jpg 1280w"
     sizes="min(90vw, 960px)"
     width="1280" height="800"
     alt="Gallery landscape">
```

`srcset`은 후보 파일을 제공하고 `sizes`는 후보 선택에 필요한 예상 표시 폭을 전달한다. 실제 레이아웃과 이미지의 표시 크기는 CSS로도 맞추어야 한다.

---

## 🧱 CSS Grid Lanes

**보충 출처:** [Learn CSS Grid Lanes — WWDC26 314](https://developer.apple.com/videos/play/wwdc2026/314/), [Safari 26.4](https://webkit.org/blog/17862/webkit-features-for-safari-26-4/)

일반적인 CSS Grid가 행·열을 함께 정렬하는 데 유용하다면 Grid Lanes는 한 축에 track을 정의하고 다른 축의 항목을 자연스럽게 채우는 구성에 적합하다. 서로 높이가 다른 이미지나 카드가 있을 때 별도 masonry 스크립트에 의존하지 않는 구현을 구성할 수 있다.

```css
/* fallback: 일반 Grid */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(12rem, 1fr));
  gap: 0.75rem;
}

@supports (display: grid-lanes) {
  .gallery {
    display: grid-lanes;
    flow-tolerance: 2rem; /* WWDC26 및 이전 Safari */
    fit-tolerance: 2rem;  /* Safari 27.2 이후 명칭 */
  }
  .gallery .featured {
    grid-column: span 2;
  }
}
```

```html
<div class="gallery">
  <article>Short card</article>
  <article class="featured">Featured content</article>
  <article>Longer card with more content</article>
</div>
```

- `grid-template-columns`: 세로 방향으로 채우는 lane의 폭 구성.
- `grid-template-rows`: 반대 방향의 lane 구성에 활용.
- `repeat(auto-fill, minmax(...))`: 사용 가능한 폭에 맞춘 track 개수.
- `grid-column: span 2`: 강조 항목이 두 track을 차지하도록 구성. 좁은 viewport에서 트랙 수와 span을 함께 검증한다.
- `subgrid`: 부모 track과 내부 구성의 정렬을 공유하는 경우 고려.

### ⚠️ 발표 이후 API 이름 변경: `flow-tolerance` → `fit-tolerance`

**후속 출처:** [WebKit Features for Safari 27.2](https://webkit.org/blog/18515/webkit-features-for-safari-27-2/)

| Safari | 속성 |
|---|---|
| 26.4 및 WWDC26 발표 시점 | `flow-tolerance` |
| 27.2 | `fit-tolerance` |
| 27.2에서 이전 이름 | deprecated alias로 일시 지원 |

기본 tolerance는 `1em`이다. 수치가 커질수록 끝 위치가 조금 다른 lane을 동등하게 취급하여 항목들이 가까운 lane에 연속 배치되기 쉬워진다. 키보드 focus가 화면 좌우를 과도하게 오가는 문제를 줄이는 데 도움이 된다. 다만 시각적 배치와 DOM 순서가 완전히 같아진다는 보장은 없다.

### Web Inspector 확인 절차

1. Elements에서 Grid Lanes container를 찾는다.
2. Grid Inspector를 활성화하여 track과 item 사이 간격을 확인한다.
3. Order Numbers를 켜고 실제 카드의 배치 순서를 비교한다.
4. Tab 및 Shift+Tab으로 focus 경로를 검사한다.
5. tolerance, track 폭, 콘텐츠 길이를 바꿔 반복한다.

**구현 원칙:** DOM 순서는 의미 있는 읽기 순서로 유지하고, 배치 밀도를 위해 접근성을 희생하지 않는다.

---

## 🎛️ Customizable Select

**보충 출처:** [Rediscover the HTML select element — WWDC26 315](https://developer.apple.com/videos/play/wwdc2026/315/), [Safari 27 beta](https://webkit.org/blog/17967/news-from-wwdc26-webkit-in-safari-27-beta/)

기존 `<select>` 요소의 폼 제출, 키보드 탐색, 선택 상태 관리 및 접근성 기반을 유지한 채 디자인을 맞출 수 있다. 별도 `div` 기반 위젯을 직접 만드는 것보다 기본 HTML semantics를 보존하기 쉽다.

| API | 역할 |
|---|---|
| `appearance: base-select` | 커스터마이즈 가능한 기본 스타일 채택 |
| `::picker(select)` | 옵션을 표시하는 팝업 스타일 |
| `::picker-icon` | 열기/닫기 아이콘 |
| `::checkmark` | 현재 선택 표시 |
| `:open` | 선택 메뉴가 열린 상태 |
| `:checked` | 선택된 option |
| `<selectedcontent>` | 현재 선택된 option의 콘텐츠를 버튼에 표시 |

```html
<label for="delivery">Delivery</label>
<select id="delivery" name="delivery">
  <button><selectedcontent></selectedcontent></button>
  <option value="standard">Standard</option>
  <option value="express">Express</option>
</select>
```

```css
@supports (appearance: base-select) {
  #delivery, #delivery::picker(select) {
    appearance: base-select;
  }
  #delivery {
    padding: .65rem .9rem;
    border: 1px solid currentColor;
    border-radius: .5rem;
  }
  #delivery::picker(select) {
    padding: .25rem;
    border: 1px solid #aaa;
    border-radius: .5rem;
  }
  #delivery:open::picker-icon {
    rotate: 180deg;
  }
  #delivery option:checked {
    font-weight: 700;
  }
  #delivery option::checkmark {
    color: teal;
  }
}
```

### Rich-content options와 점진적 향상

옵션에 보조 문구, 이미지, SVG 등을 추가할 수 있다. Grid/Flexbox로 메뉴를 구성할 수 있으며, 의미를 중복하는 장식 아이콘에는 빈 alt를 사용한다. 미지원 브라우저에서도 옵션 텍스트와 값이 의미를 유지하도록 한다.

### Safari 27.0/27.2 후속 변경

Safari 27.0 정식 출시 때 기본 UA 스타일이 베타와 달라졌으며, 27.2에서 `<selectedcontent>`를 쓰지 않아도 선택 텍스트를 꾸밀 수 있는 `::field-content`가 도입됐다. 27.2는 picker의 viewport 내 배치와 아이콘 표시도 다듬었다.

```css
/* Safari 27.2의 추가 기능: 미지원 브라우저는 무시 */
#delivery::field-content {
  font-weight: 600;
}
```

출처: [Safari 27.0](https://webkit.org/blog/18325/webkit-features-for-safari-27-0/), [Safari 27.2](https://webkit.org/blog/18515/webkit-features-for-safari-27-2/).

---

## 🧊 HTML Model element

**보충 출처:** [Get started with the HTML Model Element — WWDC26 215](https://developer.apple.com/videos/play/wwdc2026/215/)

3D 자산을 HTML 미디어처럼 제공한다. 이전 visionOS 지원에 더해 Safari 27의 iOS, iPadOS, macOS에서 이용할 수 있다. 사진 중심의 상품 상세 화면에 3D 미리보기를 넣거나 AR로 실제 공간에서 확인하는 흐름을 구성할 수 있다.

```html
<model id="product" stagemode="orbit" environmentmap="studio.hdr">
  <source src="chair.usdz" type="model/vnd.usdz+zip">
  <img src="chair.jpg" alt="Oak chair with a woven seat">
</model>
```

| 기능 | 의미 |
|---|---|
| `src` / `<source>` | 모델 리소스 지정 |
| `environmentmap` | 모델에 적용할 환경 조명 |
| `stagemode="orbit"` | 사용자 회전 인터랙션 |
| `entityTransform` | JavaScript에서 `DOMMatrix`로 모델 변환 |
| fallback `<img>` | 미지원 환경에서 시각적 대체 콘텐츠 |

`entityTransform`으로 직접 회전을 제어할 때는 orbit mode와 충돌하지 않도록 stage mode를 제거하거나 `none`으로 설정한다. 모델은 독립된 렌더링 공간에서 표시되므로 주변 페이지 스타일과 모델 자체의 배경·조명은 따로 검토한다.

### AR Quick Look

```html
<a rel="ar" href="chair.usdz">
  <model src="chair.usdz">
    <img src="chair.jpg" alt="Preview chair in your space">
  </model>
</a>
```

iOS/iPadOS에서 사용자가 실제 공간에 모델을 배치해 볼 수 있는 진입점을 제공한다. 모델 파일 경로와 MIME type, 실제 크기 및 로딩 실패 시 UI를 검증한다. AR 동작은 대상 기기에서 직접 테스트해야 한다.

---

## 🌌 Immersive Website Environments

**보충 출처:** [Explore immersive website environments in visionOS — WWDC26 320](https://developer.apple.com/videos/play/wwdc2026/320/)

인라인 3D 모델과 immersive experience를 한 웹사이트에서 연결할 수 있다. Fullscreen이 기존 화면을 대체하는 것과 달리 immersive 환경은 페이지 주변 공간을 활용한다.

```html
<model id="venue" src="venue.usdz"></model>
<button id="enter" hidden>Enter immersive preview</button>
<p id="status" role="status"></p>

<script>
  const venue = document.querySelector('#venue');
  const enter = document.querySelector('#enter');
  const status = document.querySelector('#status');

  if (document.immersiveEnabled &&
      typeof venue.requestImmersive === 'function') {
    enter.hidden = false;
    enter.addEventListener('click', async () => {
      try {
        await venue.requestImmersive();
      } catch (error) {
        status.textContent = 'Immersive preview unavailable.';
      }
    });
    venue.addEventListener('immersivechange', () => {
      document.body.classList.toggle(
        'immersive', document.immersiveElement === venue
      );
    });
  }
</script>
```

| API | 역할 |
|---|---|
| `document.immersiveEnabled` | 기능 사용 가능 여부 |
| `requestImmersive()` | 모델의 immersive 전환 요청 |
| `document.immersiveElement` | 현재 immersive 상태의 요소 |
| `immersivechange` | 상태 전환 감지 |
| `:immersive` | CSS에서 immersive 상태의 요소 선택 |

공연장 좌석 시점 미리보기, 게임이나 여행지 체험 등에서 사용할 수 있다. 인라인 좌표계와 몰입형 좌표계의 차이를 고려하여 모델 변환을 갱신해야 한다. 파일 크기와 전환 지연을 측정하고, 실패하거나 사용자가 취소하는 경우에도 페이지가 정상적으로 유지되게 한다.

---

## 🧩 Safari Web Extensions

**보충 출처:** [Create web extensions for Safari — WWDC26 216](https://developer.apple.com/videos/play/wwdc2026/216/), [Packaging and distributing Safari Web Extensions with App Store Connect](https://developer.apple.com/documentation/SafariServices/packaging-and-distributing-safari-web-extensions-with-app-store-connect)

Web Extension의 공통 웹 기술 코드와 브라우저별 배포 과정은 분리해서 관리할 수 있다. 브라우저마다 지원하는 API와 권한은 검토해야 한다.

### Mac 없이 App Store Connect에서 패키징

```text
Web Extension resources + manifest
        ↓
App Store Connect: app record
        ↓
Safari Web Extension Packager (Xcode Cloud 탭)
        ↓
Build / TestFlight
        ↓
Distribution metadata / App Review
        ↓
App Store
```

공통 extension resources를 업로드하고, 생성된 빌드를 TestFlight에서 검증한 후 App Review에 제출한다. 개발자가 Mac을 사용하지 않아도 된다는 의미이지, App Store 등록 및 심사 절차 자체가 생략되는 것은 아니다.

### 네이티브 기능이 필요한 경우

네이티브 메시징 등의 Apple 플랫폼 기능이 필요하면 Xcode 프로젝트를 만드는 경로를 사용한다.

```bash
xcrun safari-web-extension-packager --copy-resources /path/to/extension
```

```text
Extension JavaScript
      ↕ native messaging
SafariWebExtensionHandler / App Extension
      ↕
Native app
```

예를 들어 플랫폼 인증 기능과 연결할 때 단순 웹 extension 배포와 네이티브 앱 연동의 요구사항을 분리해야 한다. 불필요한 host permission이나 native messaging permission을 요청하지 않는 것도 권장되는 점검 항목이다.

---

## 🗺️ MapKit JS

세션에서는 MapKit JS를 짧게 소개하고 상세 구현은 [Apple MapKit JS 문서](https://developer.apple.com/documentation/mapkitjs/)로 안내한다. 204번 발표는 새로운 인증 API나 구체적 변경 명세를 제공하지 않으므로 임의 API 예제를 추가하지 않았다.

웹에서 지도를 구현할 때는 대상 브라우저에서 지도 표시와 확대·축소, annotation 및 검색 관련 사용 흐름을 실제로 점검한다. 개인정보 처리와 인증 방식은 별도 공식 문서를 확인한다.

---

## 📅 발표 이후 확인한 WebKit 업데이트

다음은 204번 발표의 내용을 대체하는 것이 아니라 릴리스 시점 차이를 구분하기 위한 보충 표다.

| 릴리스 | 관련 변경 |
|---|---|
| Safari 26.2 | CSS `random()` 최초 도입 |
| Safari 26.4 | Grid Lanes, `sizes` 내 CSS math functions |
| Safari 26.5 | named random 기본 범위 전역으로 변경, `element-scoped`, `:open` |
| Safari 27 beta | Customizable Select, `img sizes=auto`, box sizing `stretch` 등 |
| Safari 27.0 | Customizable Select 기본 스타일 조정, HTML Model 및 spatial web 확장 |
| Safari 27.2 | `fit-tolerance`, `::field-content`, select picker 배치 개선 |

### `sizes="auto"` 및 `stretch` 참고

다음은 WebKit의 Safari 27 릴리스 설명을 기반으로 작성한 독립 예제다.

```html
<img src="photo-800.jpg"
     srcset="photo-400.jpg 400w, photo-800.jpg 800w"
     sizes="auto, 100vw"
     loading="lazy" width="800" height="500"
     alt="Landscape">
```

```css
.card {
  width: 100%;
  box-sizing: border-box;
}
@supports (width: stretch) {
  .card {
    width: stretch;
    margin-inline: 1rem;
  }
}
```

`stretch`는 여백을 포함하여 가용 공간에 맞추려는 sizing에 활용할 수 있다. 기존 `-webkit-fill-available` 사용처를 검토하되, 실제 부모 레이아웃 조건과 overflow 여부를 확인한다.

---

## 📋 개발 및 회귀 테스트 체크리스트

아래 항목은 발표와 공식 관련 자료를 바탕으로 작성한 실무용 검증 계획이며, Apple 발표의 원문 체크리스트는 아니다.

### 호환성 / 품질

- [ ] Emoji, IME 조합, 한글 입력, 붙여넣기 처리 확인
- [ ] 레거시 `String.fromCharCode()` 호출이 Unicode 전체 범위를 처리한다고 가정하는지 검토
- [ ] inline 내부 block 요소, 다단 레이아웃, clipping 및 positioning 회귀 테스트
- [ ] SVG radial gradient 및 명시적/암시적 focal point 비교
- [ ] `random()` 이름 공유 범위 변경에 따른 레이아웃 확인
- [ ] responsive image 후보 선택과 불필요한 대용량 이미지 다운로드 확인
- [ ] Safari뿐 아니라 앱에서 제공하는 실제 WKWebView 콘텐츠도 테스트

### Layout / Form controls

- [ ] Grid Lanes 지원 여부를 CSS feature query로 확인
- [ ] 구형 Safari 및 타 브라우저를 위한 Grid fallback 유지
- [ ] `flow-tolerance` / `fit-tolerance` 이행 전략 적용
- [ ] Order Numbers와 Tab/Shift+Tab 탐색 순서 비교
- [ ] 좁은 화면, 확대, 가변 콘텐츠 길이, track span 검증
- [ ] Customizable Select의 기본 option value, name, label, form validation 확인
- [ ] 키보드와 VoiceOver로 선택 및 변경 테스트
- [ ] light/dark mode와 대비, 긴 옵션명, 메뉴 위치 검증
- [ ] 미지원 브라우저에서 native select 동작 유지

### 3D / Spatial web

- [ ] `<model>`을 지원하지 않는 환경에서 대체 이미지 확인
- [ ] 모델 파일 크기, 조명, asset 경로, 로딩 실패 테스트
- [ ] Orbit 및 custom transform 간 충돌 방지
- [ ] iOS/iPadOS의 AR Quick Look 실제 기기 확인
- [ ] visionOS의 immersive 전환은 사용 가능 여부 확인 후 제공
- [ ] 실패·취소 시 오류 처리와 기존 웹페이지 복귀 확인

### Extension 배포

- [ ] 공통 manifest와 browser-specific API 차이 확인
- [ ] App Store Connect에서 패키징할 수 있는 리소스 구조 확인
- [ ] TestFlight 및 App Review 제출 준비
- [ ] 네이티브 메시징 필요 여부를 별도로 평가
- [ ] 최소 권한으로 extension 동작 검증

### 테스트 및 버그 리포트

- [ ] 지원 대상 Safari 정식 버전과 Safari Technology Preview에서 재현
- [ ] Web Inspector의 레이아웃 및 네트워크 도구 활용
- [ ] 문제가 발생하면 재현 가능한 축소 HTML/CSS/JS 예제 작성
- [ ] 기대 결과, 실제 결과, Safari/OS 버전, 재현 순서 기록
- [ ] [WebKit Bugzilla](https://bugs.webkit.org/) 또는 [Feedback Assistant](https://feedbackassistant.apple.com/)에 제출

---

## 💡 핵심 메시지

새로운 API의 채택 여부는 실제 사용자 환경, fallback, 접근성 및 회귀 테스트 결과를 함께 고려해 결정한다. Safari 27의 기능을 도입할 때는 발표 당시 API뿐 아니라 이후 릴리스의 표준 변경도 확인해야 한다. 특히 Grid Lanes의 tolerance 명칭 변경은 WWDC 발표 자료를 현재 코드에 적용할 때 주의할 부분이다.

## 🔗 관련 공식 자료

### 중심 세션

- [WWDC26 204 — What’s new in WebKit for Safari 27](https://developer.apple.com/videos/play/wwdc2026/204/)

### 관련 세션

- [WWDC26 314 — Learn CSS Grid Lanes](https://developer.apple.com/videos/play/wwdc2026/314/)
- [WWDC26 315 — Rediscover the HTML select element](https://developer.apple.com/videos/play/wwdc2026/315/)
- [WWDC26 215 — Get started with the HTML Model Element](https://developer.apple.com/videos/play/wwdc2026/215/)
- [WWDC26 320 — Explore immersive website environments in visionOS](https://developer.apple.com/videos/play/wwdc2026/320/)
- [WWDC26 216 — Create web extensions for Safari](https://developer.apple.com/videos/play/wwdc2026/216/)

### WebKit 릴리스 자료

- [Safari 26.4](https://webkit.org/blog/17862/webkit-features-for-safari-26-4/)
- [Safari 26.5](https://webkit.org/blog/17938/webkit-features-for-safari-26-5/)
- [WWDC26 — Safari 27 beta](https://webkit.org/blog/17967/news-from-wwdc26-webkit-in-safari-27-beta/)
- [Safari 27.0](https://webkit.org/blog/18325/webkit-features-for-safari-27-0/)
- [Safari 27.2](https://webkit.org/blog/18515/webkit-features-for-safari-27-2/)
- [CSS Grid Lanes Field Guide](https://gridlanes.webkit.org/)
- [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/)

> 문서의 코드는 설명용으로 재구성한 예제다. 실제 브라우저 및 기기에서의 실행을 검증하지 않았으며, Safari 27.2 이후 변경 전체를 조사한 릴리스 노트가 아니다.
