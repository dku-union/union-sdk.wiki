# 시작하기

## 설치

```bash
# 미니앱 프로젝트 생성
npx union create my-miniapp
cd my-miniapp
npm install

# 개발 서버 (브라우저 Mock 환경)
npm run dev

# 빌드
npx union build
```

## 프로젝트 구조

```
my-miniapp/
├── src/
│   ├── main.tsx          # 진입점 (__route 파라미터 처리)
│   ├── App.tsx           # 메인 컴포넌트
│   └── App.css
├── assets/               # 아이콘 등 정적 에셋
├── index.html
├── union.config.json     # 미니앱 설정
├── vite.config.ts        # Vite 설정 (base: './' 필수)
├── tsconfig.json
└── package.json
```

## 기본 사용법

```typescript
import Union from '@union-miniapp/sdk';

// SDK를 import하면 자동으로 초기화됩니다.
// 별도 설정 코드는 필요하지 않습니다.

// 인증
const { code } = await Union.auth.login();
const profile = await Union.auth.getUserProfile();

// 네이티브 UI
Union.ui.showToast({ message: '안녕하세요!' });
const { confirmed } = await Union.ui.showModal({
  title: '확인',
  content: '삭제하시겠습니까?',
});

// HTTP 요청 (mTLS 자동 적용)
const result = await Union.request({
  url: 'https://api.example.com/data',
  method: 'GET',
});
```

## 라우트 초기화

네이티브에서 새 WebView를 열 때, URL에 `?__route=/target/path` 파라미터가 추가됩니다. 진입점에서 이 값을 읽어 초기 화면을 결정해야 합니다.

```tsx
// main.tsx
const route = new URLSearchParams(location.search).get('__route') || '/';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <App initialRoute={route} />
);
```

```tsx
// App.tsx — 간단한 라우트 매칭
function App({ initialRoute }: { initialRoute: string }) {
  if (initialRoute.startsWith('/detail/')) return <DetailPage />;
  if (initialRoute === '/create') return <CreatePage />;
  return <HomePage />;
}
```

> **참고**: 네이티브 네비게이션을 사용할 경우 React Router는 불필요합니다. 각 페이지가 별도 WebView에서 실행되므로, 간단한 라우트 매칭으로 충분합니다.

## union.config.json

```json
{
  "appId": "com.union.my-app",
  "name": "내 미니앱",
  "version": "1.0.0",
  "description": "앱 설명",
  "category": "lifestyle",
  "permissions": ["user.profile", "device.location"],
  "minSdkVersion": "1.0.0",
  "build": {
    "entry": "src/main.tsx",
    "outDir": "dist",
    "maxBundleSize": "2MB"
  }
}
```

### appId 규칙

- 역도메인 형식: `com.union.my-app`
- 소문자, 숫자, 하이픈만 사용
- 정규식: `/^[a-z][a-z0-9]*(\.[a-z][a-z0-9-]*)+$/`

## Vite 설정

```typescript
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  base: './',  // 필수: 상대 경로로 빌드
  build: {
    outDir: 'dist',
    assetsInlineLimit: 4096,
  },
});
```

> **`base: './'`는 필수입니다.** 기본값(`'/'`)으로 빌드하면 네이티브 WebView에서 에셋 경로가 올바르게 해석되지 않습니다.

## 개발 환경 (Mock 모드)

`npm run dev`로 브라우저에서 개발할 때, SDK는 자동으로 Mock 모드로 동작합니다.

| API | Mock 동작 |
|---|---|
| `Union.auth.login()` | Mock 인증 코드 반환 |
| `Union.ui.showModal()` | `window.confirm()` 사용 |
| `Union.navigation.push()` | `history.pushState()` 사용 |
| `Union.device.getLocation()` | 단국대 죽전캠퍼스 좌표 반환 |
| `Union.storage` | `localStorage` 사용 |

Mock 모드에서는 네이티브 기능의 정확한 동작을 보장하지 않습니다. **최종 테스트는 반드시 실제 기기에서 수행하세요.**
