# 아키텍처

## 전체 구조

```
┌─────────────────────────────────────────────────┐
│  Union 슈퍼앱 (iOS / SwiftUI + TCA)            │
│                                                   │
│  ┌─── UINavigationController ──────────────────┐ │
│  │                                               │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │ │
│  │  │ WebView  │ │ WebView  │ │ WebView  │    │ │
│  │  │ 홈 (/)   │ │ 상세     │ │ 생성     │    │ │
│  │  │          │ │ (/detail)│ │ (/create)│    │ │
│  │  └──────────┘ └──────────┘ └──────────┘    │ │
│  │  ← pop          push →                      │ │
│  └──────────────────────────────────────────────┘ │
│                                                   │
│  ┌── WebView Pool ──┐                            │
│  │ Warm #1  Warm #2 │  ← 사전 생성              │
│  └──────────────────┘                            │
│                                                   │
│  ┌── Prefetch Cache ─┐                           │
│  │ /detail → loaded  │  ← 뷰포트 프리페치       │
│  │ /create → loaded  │     (TTL 30초)            │
│  └───────────────────┘                           │
└─────────────────────────────────────────────────┘
```

## 브릿지 통신

```
미니앱 (JavaScript)                    네이티브 (Swift)
─────────────────                    ──────────────────
Union.auth.login()
  → BridgeCore.invoke()
    → IOSAdapter.send()
      → window.webkit.messageHandlers
        .union.postMessage(request)
                                       → WKScriptMessageHandler
                                         → BridgeHandler.routeToModule()
                                           → AuthBridgeModule.handle()
                                       ← sendResponse()
      ← CustomEvent
        'union-bridge-response'
    ← Promise resolve
  ← { code: '...' }
```

### 메시지 프로토콜

**요청 (SDK → Native)**:
```json
{
  "id": "uuid-v4",
  "module": "auth",
  "action": "login",
  "params": {},
  "sdkVersion": "1.0.0",
  "timestamp": 1711789200000
}
```

**응답 (Native → SDK)**:
```json
{
  "id": "uuid-v4",
  "success": true,
  "data": { "code": "auth_code_xxx" }
}
```

**이벤트 (Native → SDK, 단방향)**:
```json
{
  "type": "event",
  "event": "app:resume",
  "data": null
}
```

## 네비게이션 아키텍처

### WeChat 미니프로그램 방식 채택

기존 SPA 방식 (단일 WebView + pushState)의 한계를 해결하기 위해, WeChat 미니프로그램 아키텍처를 참고하여 **페이지별 별도 WebView** 방식을 도입했습니다.

| | 기존 (단일 WebView) | 현재 (멀티 WebView) |
|---|---|---|
| 페이지 이동 | pushState (SPA) | 네이티브 push (UINavigationController) |
| 뒤로가기 | history.back() | 네이티브 pop (interactive gesture) |
| 스와이프 | 제스처 충돌 | iOS 기본 동작 |
| 이전 페이지 상태 | 유지 | 유지 (별도 WebView) |
| 전환 애니메이션 | 없음 (or 커스텀) | 네이티브 push/pop |

### WebView Pool

WKWebView 생성 비용(~50-100ms)을 상쇄하기 위해 풀 방식을 사용합니다.

- **Warm Up**: 미니앱 진입 시 WebView 2개 사전 생성
- **Acquire**: push 시 풀에서 꺼내 사용 (생성 비용 0)
- **Release**: pop 시 WebView를 리셋(`about:blank`)하고 풀에 반환
- **Max Size**: 3개 (메모리 관리)

### 커스텀 URL 스킴

`file://` URL의 pushState 제한(iOS 16+ SecurityError)을 해결하기 위해 `union-app://` 커스텀 스킴을 사용합니다.

```
union-app://{appId}/index.html?__route=/detail/123
           ─────── ──────────  ────────────────────
           host     path       라우트 파라미터
```

`WKURLSchemeHandler`가 로컬 캐시 디렉토리에서 파일을 서빙합니다. CORS 문제 없이 동일 origin으로 동작합니다.

### SDK 자동 가로채기

SDK 초기화 시 `installNavigationInterceptor`가 자동 설치됩니다.

```
Document
  ├── click event (capture phase) → <a> 태그 감지 → navigation.push()
  ├── IntersectionObserver → 뷰포트 내 <a> → navigation.prefetch()
  └── MutationObserver → 동적 <a> 추가 감지 → observe 등록
```

## 모듈 구조

### SDK (TypeScript)

```
@union-miniapp/sdk
├── core/
│   ├── bridge.ts       # BridgeCore — 메시지 패싱 엔진
│   ├── adapter.ts      # IOSAdapter, AndroidAdapter
│   └── mock.ts         # MockAdapter (브라우저 개발용)
├── modules/
│   ├── auth.ts         # 인증
│   ├── ui.ts           # 네이티브 UI
│   ├── device.ts       # 디바이스 기능
│   ├── storage.ts      # Key-Value 저장소
│   ├── analytics.ts    # 트래킹
│   ├── network.ts      # HTTP 요청
│   ├── navigation.ts   # 네이티브 페이지 스택
│   └── navigation-interceptor.ts  # <a> 자동 가로채기
├── types/
│   ├── bridge.ts       # 프로토콜 타입
│   └── modules.ts      # 모듈별 타입
└── index.ts            # 초기화 + Union 객체 export
```

### iOS 네이티브 (Swift)

```
Features/MiniApp/
├── MiniAppWebView.swift              # SwiftUI 뷰 (진입점)
├── MiniAppNavigationController.swift # 페이지 스택 관리
├── MiniAppPageViewController.swift   # 단일 WebView 래핑 VC
├── MiniAppWebViewPool.swift          # WebView 풀
├── MiniAppSchemeHandler.swift        # union-app:// 스킴 핸들러
├── MiniAppLoader.swift               # .unionapp 다운로드/압축해제
└── Bridge/
    ├── BridgeHandler.swift           # 메시지 라우팅
    ├── UIBridgeModule.swift          # UI 모듈
    ├── AuthBridgeModule.swift        # 인증 모듈
    ├── DeviceBridgeModule.swift      # 디바이스 모듈
    ├── StorageBridgeModule.swift     # 저장소 모듈
    ├── AnalyticsBridgeModule.swift   # 트래킹 모듈
    └── NetworkBridgeModule.swift     # 네트워크 모듈
```
