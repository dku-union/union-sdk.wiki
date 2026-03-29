# API 레퍼런스

## Union.auth — 인증

### login()

OAuth 로그인을 실행합니다. 네이티브 동의 화면이 표시됩니다.

```typescript
const { code } = await Union.auth.login();
// code를 백엔드에 전달하여 Access Token 발급
```

**반환**: `Promise<{ code: string }>`

### getUserProfile()

현재 로그인된 사용자 프로필을 조회합니다.

```typescript
const profile = await Union.auth.getUserProfile();
// { userId, nickname, profileImage?, university?, email? }
```

**반환**: `Promise<UserProfile>`

| 필드 | 타입 | 권한 | 설명 |
|---|---|---|---|
| `userId` | `string` | 기본 | 사용자 고유 ID |
| `nickname` | `string` | 기본 | 닉네임 |
| `profileImage` | `string?` | 기본 | 프로필 이미지 URL |
| `university` | `string?` | `user.university` | 대학교명 |
| `email` | `string?` | `user.email` | 이메일 주소 |

### getAccessToken()

서버 간 통신에 사용할 Access Token을 조회합니다.

```typescript
const token = await Union.auth.getAccessToken();
```

**반환**: `Promise<string>`

### logout()

```typescript
await Union.auth.logout();
```

---

## Union.ui — 네이티브 UI

### showToast(options)

```typescript
Union.ui.showToast({ message: '저장되었습니다!' });
Union.ui.showToast({ message: '삭제 완료', duration: 'long' });
```

| 옵션 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `message` | `string` | 필수 | 표시할 메시지 |
| `duration` | `'short' \| 'long'` | `'short'` | 표시 시간 |

### showModal(options)

```typescript
const { confirmed } = await Union.ui.showModal({
  title: '삭제 확인',
  content: '이 항목을 삭제하시겠습니까?',
  confirmText: '삭제',
  cancelText: '취소',
});

if (confirmed) {
  // 삭제 실행
}
```

**반환**: `Promise<{ confirmed: boolean }>`

| 옵션 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `title` | `string` | 필수 | 모달 제목 |
| `content` | `string` | 필수 | 모달 내용 |
| `confirmText` | `string?` | `'확인'` | 확인 버튼 텍스트 |
| `cancelText` | `string?` | `'취소'` | 취소 버튼 텍스트 |

### showLoading(message?) / hideLoading()

```typescript
Union.ui.showLoading('처리 중...');
await someAsyncWork();
Union.ui.hideLoading();
```

### setNavigationBar(options)

```typescript
Union.ui.setNavigationBar({
  title: '상세 정보',
  backgroundColor: '#1A1A26',
  textColor: '#FFFFFF',
});
```

### close()

미니앱을 종료합니다.

```typescript
Union.ui.close();
```

---

## Union.navigation — 페이지 이동

> 상세 사용법은 [네비게이션](Navigation) 페이지를 참고하세요.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `push(url, options?)` | `Promise<{ success }>` | 새 네이티브 WebView 화면으로 이동 |
| `back()` | `void` | 이전 페이지로 돌아가기 |
| `replace(url)` | `void` | 현재 WebView URL 교체 |
| `prefetch(url)` | `void` | 대상 페이지 미리 로드 |

---

## Union.device — 디바이스

### getLocation()

```typescript
const { latitude, longitude, accuracy } = await Union.device.getLocation();
```

**권한 필요**: `device.location`

### scanQRCode()

```typescript
const { result } = await Union.device.scanQRCode();
```

**권한 필요**: `device.camera`

### getClipboard() / setClipboard(text)

```typescript
const text = await Union.device.getClipboard();
await Union.device.setClipboard('복사할 텍스트');
```

### vibrate(type?)

```typescript
Union.device.vibrate('light');   // 'light' | 'medium' | 'heavy'
```

---

## Union.storage — 저장소

미니앱별 격리된 Key-Value 저장소입니다. 다른 미니앱의 데이터에 접근할 수 없습니다.

```typescript
// 저장
await Union.storage.set('settings', { theme: 'dark', fontSize: 16 });

// 조회
const settings = await Union.storage.get<{ theme: string }>('settings');

// 삭제
await Union.storage.remove('settings');

// 전체 삭제
await Union.storage.clear();
```

---

## Union.analytics — 트래킹

```typescript
// 커스텀 이벤트
Union.analytics.trackEvent('button_click', { buttonId: 'signup', screen: 'home' });

// 페이지 뷰
Union.analytics.trackPageView('detail');
```

---

## Union.request(options) — HTTP 요청

mTLS 인증이 자동으로 적용되는 네이티브 HTTP 요청입니다.

```typescript
const result = await Union.request({
  url: 'https://api.example.com/data',
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: { name: 'test' },
  timeout: 10000,
});

console.log(result.statusCode);  // 200
console.log(result.data);        // 응답 데이터
console.log(result.headers);     // 응답 헤더
```

| 옵션 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `url` | `string` | 필수 | 요청 URL |
| `method` | `'GET' \| 'POST' \| 'PUT' \| 'DELETE'` | 필수 | HTTP 메서드 |
| `headers` | `Record<string, string>?` | - | 요청 헤더 |
| `body` | `unknown?` | - | 요청 바디 |
| `timeout` | `number?` | `30000` | 타임아웃 (ms) |

---

## Union.on(event, callback) / Union.off(event, callback)

네이티브 이벤트를 구독합니다.

```typescript
const handler = (data?: unknown) => {
  console.log('네트워크 복구', data);
};

Union.on('network:online', handler);
Union.off('network:online', handler);  // 구독 해제
```

| 이벤트 | 설명 |
|---|---|
| `app:pause` | 미니앱이 백그라운드로 전환 |
| `app:resume` | 미니앱이 포그라운드로 복귀 |
| `app:destroy` | 미니앱 종료 |
| `auth:expired` | 인증 토큰 만료 |
| `auth:revoked` | 인증이 취소됨 |
| `network:online` | 네트워크 연결 복구 |
| `network:offline` | 네트워크 연결 끊김 |
| `navigation:didPush` | 새 페이지가 push됨 |
| `navigation:didPop` | 페이지가 pop됨 |

---

## Union.version

SDK 버전을 반환합니다.

```typescript
console.log(Union.version); // '1.0.0'
```

## Union.platform

현재 실행 환경을 반환합니다.

```typescript
console.log(Union.platform); // 'ios' | 'android' | 'mock'
```
