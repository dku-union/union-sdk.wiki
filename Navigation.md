# 네비게이션

미니앱의 페이지 이동은 **네이티브 페이지 스택**으로 관리됩니다. 각 페이지는 별도의 WebView로 실행되며, iOS의 기본 push/pop 애니메이션과 스와이프 뒤로가기 제스처가 자동으로 제공됩니다.

## 동작 원리

```
미니앱 HTML 내 <a href="/detail/123">
  ↓ SDK가 클릭 가로채기 (capture phase)
  ↓ Union.navigation.push('/detail/123')
  ↓ Bridge 메시지 → 네이티브
  ↓ WebView Pool에서 warm WebView 획득
  ↓ union-app://appId/index.html?__route=/detail/123 로드
  ↓ UINavigationController.pushViewController (animated)
  ↓ 네이티브 push 애니메이션 + interactive pop 제스처 자동 제공
```

## 자동 가로채기 (기본 동작)

SDK는 `<a>` 태그 클릭을 **자동으로 가로채서** 네이티브 페이지 이동으로 변환합니다. 추가 코드가 필요 없습니다.

```html
<!-- 클릭 시 네이티브 push 애니메이션으로 새 페이지가 열림 -->
<a href="/detail/123">상세보기</a>

<!-- 뷰포트에 보이는 링크는 자동으로 프리페치됨 -->
<a href="/profile">프로필</a>
```

### 자동 가로채기 대상

| href 형태 | 가로채기 | 설명 |
|---|---|---|
| `/detail/123` | O | 내부 경로 → 네이티브 push |
| `/create` | O | 내부 경로 → 네이티브 push |
| `https://example.com` | X | 외부 URL → Safari로 열림 |
| `http://example.com` | X | 외부 URL → Safari로 열림 |
| `#section` | X | 앵커 → 페이지 내 스크롤 |
| `mailto:...` | X | 메일 앱으로 열림 |
| `tel:...` | X | 전화 앱으로 열림 |

## 가로채기 제외 (data-union-nav)

탭 전환, 모달, 필터 등 **같은 페이지 안에서의 UI 전환**은 네이티브 push가 아닙니다. `data-union-nav="false"` 속성을 추가하면 SDK가 가로채지 않습니다.

```html
<!-- 탭 전환 — 같은 페이지 내 UI 변경 -->
<a href="/" data-union-nav="false">홈 탭</a>
<a href="/settings" data-union-nav="false">설정 탭</a>

<!-- 모달/바텀시트 트리거 -->
<a href="#" data-union-nav="false" onclick="openModal()">필터</a>
```

### 판단 기준

| 상황 | 가로채기 | data-union-nav |
|---|---|---|
| 목록 → 상세 페이지 | O (기본) | 불필요 |
| 홈 → 생성 페이지 | O (기본) | 불필요 |
| 탭 전환 | X | `="false"` 필요 |
| 모달/바텀시트 열기 | X | `="false"` 필요 |
| 아코디언/토글 | X | `="false"` 필요 |
| 필터/정렬 변경 | X | `="false"` 필요 |

> **핵심 원칙**: "뒤로가기로 돌아갈 수 있는 별도 화면"이면 네이티브 push (기본), "같은 화면 내 상태 변경"이면 `data-union-nav="false"`.

## 명시적 네비게이션 API

`<a>` 태그로 표현할 수 없는 경우 API를 직접 호출합니다.

### Union.navigation.push(url, options?)

새 페이지를 네이티브 스택에 push합니다.

```typescript
// 폼 제출 후 결과 페이지로 이동
const handleSubmit = async () => {
  const result = await submitForm();
  if (result.ok) {
    Union.navigation.push('/success');
  }
};
```

| 옵션 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `title` | `string?` | - | 네이티브 네비게이션 바 제목 |
| `animated` | `boolean?` | `true` | push 애니메이션 사용 여부 |

### Union.navigation.back()

이전 페이지로 돌아갑니다. 스택에 페이지가 1개뿐이면 종료 확인 얼럿이 표시됩니다.

```typescript
Union.navigation.back();
```

### Union.navigation.replace(url)

현재 WebView의 URL을 교체합니다. 스택에 새 페이지를 추가하지 않습니다.

```typescript
// 로그인 후 홈으로 교체 (뒤로가기 시 로그인 화면으로 돌아가지 않음)
Union.navigation.replace('/home');
```

### Union.navigation.prefetch(url)

대상 페이지를 WebView Pool에 미리 로드합니다. 실제 push 시 즉시 표시됩니다.

```typescript
// 사용자가 곧 이동할 것으로 예상되는 페이지를 미리 로드
Union.navigation.prefetch('/detail/123');
```

> SDK가 뷰포트 내 `<a>` 태그를 자동으로 프리페치하므로, 대부분의 경우 명시적 호출은 불필요합니다.

## 프리페치 동작 방식

1. `<a>` 태그가 뷰포트에 진입하면 `IntersectionObserver`가 감지
2. SDK가 `Union.navigation.prefetch(href)` 자동 호출
3. 네이티브가 WebView Pool에서 warm WebView를 꺼내 해당 URL 로드
4. 사용자가 실제로 탭하면 이미 로드된 WebView를 push (지연 최소화)
5. 프리페치 캐시는 30초 후 자동 만료 (메모리 관리)

## 생명주기 이벤트

페이지 전환 시 다음 이벤트가 발생합니다:

```typescript
Union.on('app:pause', () => {
  // 다른 페이지가 push되어 현재 페이지가 가려짐
  // 타이머 일시정지 등
});

Union.on('app:resume', () => {
  // pop되어 현재 페이지가 다시 보임
  // 데이터 갱신 등
});
```
