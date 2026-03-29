# UI 가이드라인

미니앱은 네이티브 슈퍼앱 안에서 WebView로 실행됩니다. 네이티브 제스처, 네비게이션과의 조화를 위해 다음 가이드라인을 준수해 주세요.

## 제스처 충돌 방지

### 가로 스크롤 주의사항

미니앱은 `UINavigationController` 위에서 실행됩니다. **화면 왼쪽 가장자리에서 시작하는 오른쪽 스와이프**는 뒤로가기 (pop) 제스처로 인식됩니다.

가로 스크롤 영역이 화면 왼쪽 가장자리부터 시작하면 이 제스처와 충돌할 수 있습니다.

```css
/* 권장: 좌측 여백 확보 */
.horizontal-scroll {
  padding-left: 16px;
  overflow-x: auto;
}

/* 비권장: 좌측 가장자리부터 가로 스크롤 */
.horizontal-scroll {
  padding-left: 0;    /* 뒤로가기 제스처와 충돌 가능 */
  overflow-x: auto;
}
```

**권장 사항:**

- 가로 스크롤 영역에 좌측 패딩 16px 이상 추가
- 전체 화면 캐러셀은 가능하면 자제
- 불가피한 경우 좌측 약 20px 영역을 비워두기

### 세로 스크롤

세로 스크롤은 제스처 충돌이 없습니다. 자유롭게 사용하세요.

## 네비게이션 패턴

### 페이지 이동 vs 페이지 내 전환

| 패턴 | 방식 | 예시 |
|---|---|---|
| **페이지 이동** | `<a href="/path">` (기본 가로채기) | 목록→상세, 홈→생성 |
| **페이지 내 전환** | `<a data-union-nav="false">` 또는 `onClick` | 탭, 모달, 필터, 정렬 |
| **조건부 이동** | `Union.navigation.push('/path')` | 폼 제출 후, 로그인 후 |

### 탭 네비게이션

하단 탭은 같은 페이지 내 UI 전환이므로 가로채기를 제외합니다.

```tsx
function BottomTabs({ current }: { current: string }) {
  return (
    <nav className="tabs">
      <a href="/" data-union-nav="false"
         className={current === 'home' ? 'active' : ''}>
        홈
      </a>
      <a href="/search" data-union-nav="false"
         className={current === 'search' ? 'active' : ''}>
        검색
      </a>
      <a href="/my" data-union-nav="false"
         className={current === 'my' ? 'active' : ''}>
        마이
      </a>
    </nav>
  );
}
```

> 탭을 `data-union-nav="false"` 없이 사용하면, 탭을 탭할 때마다 새 WebView가 push되어 스택이 계속 쌓입니다.

### 모달 / 바텀시트

모달이나 바텀시트는 현재 페이지 위에 오버레이되는 UI입니다. 페이지 이동이 아닙니다.

```tsx
// 네이티브 모달 사용
const { confirmed } = await Union.ui.showModal({
  title: '삭제',
  content: '정말 삭제하시겠습니까?',
});

// 커스텀 모달 (웹 구현) — 페이지 이동 아님
<button onClick={() => setShowModal(true)}>필터</button>
```

## 레이아웃

### Safe Area

미니앱은 네이티브 네비게이션 바 아래에서 시작합니다. 상단 safe area는 네이티브가 처리하므로 미니앱에서 별도로 고려할 필요 없습니다.

하단은 `env(safe-area-inset-bottom)`을 활용하세요.

```css
.bottom-bar {
  position: fixed;
  bottom: 0;
  padding-bottom: env(safe-area-inset-bottom, 16px);
}
```

### 배경색

새 페이지가 push될 때, CSS가 로드되기 전까지 이전 페이지의 배경색이 표시됩니다. 페이지 간 시각적 일관성을 위해 **모든 페이지에 동일한 `background-color`를 사용**하는 것을 권장합니다.

```css
/* 모든 페이지에 일관된 배경색 */
body {
  background-color: #0A0A0F;
}
```

## 성능

### 번들 크기

- 최대 번들 크기: **2MB** (빌드 시 검증)
- 에셋 인라인 임계값: 4KB 이하 이미지는 자동 인라인

### 이미지

- 가능하면 WebP 형식 사용
- 적절한 크기로 리사이즈 (원본 그대로 사용 금지)
- `loading="lazy"` 속성 활용

### 초기 로드

- 첫 화면에 필요한 데이터만 로드
- 무거운 라이브러리는 동적 import 활용
- 스켈레톤 UI로 체감 속도 개선
