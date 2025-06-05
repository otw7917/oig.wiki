# Tailwindcss @layer components

## 목적

* **Glassmorphism** 스타일의 카드/컨테이너를 재사용 가능한 유틸리티 클래스로 묶어 일관성 확보
* TailwindCSS의 `@apply`를 활용해 선언적이고 간결한 코드 유지
* **라이트/다크 모드**에서 투명도만 다른 배경색을 변수로 관리하여 테마 전환 대응

> OKLCH 색 공간은 현대 브라우저(Chromium 111+, Firefox 113+, Safari 17+)에서 지원됩니다. 구형 브라우저를 고려한다면 RGB fallback을 추가하세요.

### 색상 변수 정의

```css
:root {
  /* Light mode */
  --glass-card-bg-color-2xs: oklch(1 0 0 / 0.10);
  --glass-card-bg-color-md:  oklch(1 0 0 / 0.20);
  --glass-card-bg-color-2xl: oklch(1 0 0 / 0.30);
}

.dark {
  /* Dark mode */
  --glass-card-bg-color-2xs: oklch(0.145 0 0 / 0.40);
  --glass-card-bg-color-md:  oklch(0.145 0 0 / 0.50);
  --glass-card-bg-color-2xl: oklch(0.145 0 0 / 0.60);
}
```

### `@layer components` 구현

```css
@layer components {
  .glass-card-2xs {
    @apply relative backdrop-blur-xs border border-white/20 shadow-xs;
    background-color: var(--glass-card-bg-color-2xs);
  }

  .glass-card-md {
    @apply relative backdrop-blur-md border border-white/20 shadow-md;
    background-color: var(--glass-card-bg-color-md);
  }

  .glass-card-2xl {
    @apply relative backdrop-blur-2xl border border-white/20 shadow-2xl;
    background-color: var(--glass-card-bg-color-2xl);
  }
}
```


### 한계 & 고려 사항

1. **자동완성 부재** : `@layer` 내 사용자 정의 클래스는 Tailwind IntelliSense에서 자동완성 제안 X
2. **브라우저 지원** : OKLCH 미지원 브라우저에는 RGB fallback을 추가해 접근성을 유지합니다.
```css
:root {
  /* Fallback 먼저 정의 */
  --glass-card-bg-color-2xs: rgba(37, 37, 37, 0.4);
  --glass-card-bg-color-md: rgba(37, 37, 37, 0.5);
  --glass-card-bg-color-2xl: rgba(37, 37, 37, 0.6);

  /* OKLCH 지원 브라우저에서만 덮어씌우기 */
  @supports (color: oklch(0.5 0 0)) {
    --glass-card-bg-color-2xs: oklch(0.145 0 0 / 40%);
    --glass-card-bg-color-md: oklch(0.145 0 0 / 50%);
    --glass-card-bg-color-2xl: oklch(0.145 0 0 / 60%);
  }
}
```

---

# Next.js (App Router) API Route 정리

| 항목                | 내용                                                            |
| ----------------- | ------------------------------------------------------------- |
| **파일 구조**         | `app/api/<domain>/route.ts`                                   |
| **동작 방식**         | 각 파일이 **Serverless Function**으로 배포 (request‑based cold start) |
| **과금 구조**         | 요청 횟수 + 실행 시간 기준 (Vercel / AWS Lambda 등)                      |
| **콜드 스타트**        | 첫 호출 시 초기화 지연 → 의존성 최소화 & 번들 축소 필요                            |
| **Edge Function** | 글로벌 PoP에서 실행, 낮은 지연시간<br>Node API 제한 (예: `fs`)                |
| **권장 사용**         | MVP, 단순 CRUD, Webhook, 경량 인증 핸들러                              |
| **비권장 사용**        | CPU‑집약적 작업, 대용량 파일 I/O, 장시간 스트림                               |

## 베스트 프랙티스

1. **큰 연산 분리**: 데이터 변환·AI 추론 등은 별도 backend (서버·queue worker)로 위임.
2. **번들 최적화**: ESM 전용 패키지 사용, tree‑shaking이 불가한 대형 라이브러리 지양.
3. **환경 변수 관리**: `process.env` 참조 시 ‑‑ Edge Runtime 대상이면 `Next.js Runtime API` 사용.
4. **스택 결정**: 글로벌 저지연이 중요 → Edge,<br>파일 시스템·Socket 필요 → 기본 Serverless.

## 결론

* **API Route**는 **빠른 프로토타이핑**과 **MVP**에 이상적입니다.
* 실제 서비스로 확장할 때는 **콜드 스타트**와 **런타임 제약**을 고려해 **전용 서버** 또는 **Managed Backend**를 병행 구축하는 것이 좋습니다.

## npm run build 실패로 인한 Vercel 배포 중단 사례
### 개요
- Vercel에서 자동 배포 중 npm run build 실패 발생
- 원인: TypeScript strict 모드 + ESLint 에러
- 그 결과, Preview 배포가 중단됨

참고: GitHub remote 브랜치에 push하면 해당 브랜치를 기준으로 preview URL이 자동 배포됨

### 주요 문제
- catch (err)에서 암묵적 any 발생 → 빌드 실패
- ESLint 설정 상 any 허용 불가
- 해결 방법으로 unknown 타입 + instanceof Error 활용:
<img width="1141" alt="image" src="https://github.com/user-attachments/assets/12ef0ba3-c157-48c7-ae47-d0aa1635b322" />
