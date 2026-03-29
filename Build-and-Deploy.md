# 빌드 및 배포

## 빌드

```bash
npx union build
```

빌드 과정:

1. **Vite 빌드** — `src/` → `dist/` (프로덕션 번들)
2. **에셋 처리** — `assets/` 디렉토리 복사
3. **매니페스트 생성** — `dist/manifest.json` (앱 정보 + 파일 목록)
4. **패키징** — `dist/` → `.unionapp` (ZIP 형식)

빌드 결과:

```
dist/
├── index.html
├── manifest.json
└── assets/
    ├── index-xxxxx.js
    └── index-xxxxx.css

com.union.my-app-1.0.0.unionapp   ← 배포용 패키지
```

## 검증

```bash
npx union validate
```

검증 항목:

- 필수 파일 존재 여부 (`index.html`, `manifest.json`)
- `union.config.json` 필수 필드 확인
- `appId` 형식 검증
- 번들 크기 제한 (기본 2MB)
- 보안 스캔 (민감한 패턴 탐지)

## 배포

현재 `.unionapp` 파일은 **퍼블리셔 대시보드**에서 업로드합니다.

```
로컬: npx union build → .unionapp 파일 생성
        ↓
대시보드: 로그인 → 내 앱 → 버전 업로드 → .unionapp 파일 선택
        ↓
백엔드: 파일 검증 → GCS 업로드 → CDN URL 생성 → DB 저장
```

> `npx union upload`는 현재 준비 중입니다. 추후 API Key 기반 CLI 업로드가 지원될 예정입니다.

## .unionapp 파일 구조

`.unionapp`은 ZIP 형식입니다.

```
com.union.my-app-1.0.0.unionapp
├── signature           ← 무결성 검증용
├── manifest.json       ← 앱 메타데이터
├── index.html          ← 진입 HTML
└── assets/
    ├── index-xxxxx.js  ← 번들 JS
    └── index-xxxxx.css ← 번들 CSS
```

## 권한 (Permissions)

`union.config.json`의 `permissions` 배열에 필요한 권한을 선언합니다. 선언하지 않은 권한의 API를 호출하면 에러가 발생합니다.

| 권한 | 설명 | 관련 API |
|---|---|---|
| `user.profile` | 사용자 프로필 | `auth.getUserProfile()` |
| `user.email` | 이메일 주소 | `auth.getUserProfile()` (email 필드) |
| `user.university` | 대학교 정보 | `auth.getUserProfile()` (university 필드) |
| `device.location` | 위치 정보 | `device.getLocation()` |
| `device.camera` | 카메라 | `device.scanQRCode()` |
| `device.storage` | 디바이스 저장소 | - |

## 버전 관리

`union.config.json`의 `version` 필드는 [Semantic Versioning](https://semver.org/lang/ko/)을 따릅니다.

```
MAJOR.MINOR.PATCH
  1.0.0  → 최초 배포
  1.1.0  → 기능 추가
  1.1.1  → 버그 수정
  2.0.0  → 호환성 깨지는 변경
```

업로드 시 이전 버전보다 높은 버전이어야 합니다.
