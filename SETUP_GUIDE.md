# 🚀 Make.com + shadcn 자동화 워크플로우 설정 가이드

## 📋 전체 구조

```
[요청] → [Make.com] → [v0.dev] → [GitHub] → [Vercel] → [완성!]
   ↑                      ↑
   │                      │
Slack/Notion/Form    커스텀 Registry 참조
```

---

## 🔧 Step 1: GitHub에 Registry 올리기

### 1-1. GitHub Repository 생성
1. GitHub 접속 → "New Repository" 클릭
2. 이름: `my-brand-design-system`
3. Public 선택 (v0가 접근해야 함)
4. Create Repository

### 1-2. 파일 업로드
이 폴더의 파일들을 모두 업로드:
- `registry.json`
- `styles/tokens.css`
- `components/ui/button.tsx`
- `components/ui/card.tsx`
- `components/ui/input.tsx`

### 1-3. GitHub Pages 활성화 (Registry 호스팅)
1. Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: main / root
4. Save

Registry URL이 생성됨:
```
https://your-username.github.io/my-brand-design-system/registry.json
```

---

## 🔧 Step 2: Make.com 시나리오 만들기

### 시나리오 구조

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Webhook    │ →   │   HTTP      │ →   │   GitHub    │ →   │  Webhook    │
│  (요청받기)  │     │ (v0 API)    │     │  (코드저장)  │     │  (결과전달)  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

### 2-1. 새 시나리오 생성
1. Make.com 접속 → "Create a new scenario"
2. 빈 시나리오 선택

### 2-2. Webhook 모듈 추가 (트리거)
1. "+" 클릭 → "Webhooks" 검색 → "Custom webhook" 선택
2. "Add" → Webhook 이름 입력: "UI Request"
3. Webhook URL 복사해두기 (나중에 사용)

### 2-3. HTTP 모듈 추가 (v0.dev API 호출)
1. "+" 클릭 → "HTTP" 검색 → "Make a request" 선택
2. 설정:

```
URL: https://v0.dev/chat/api/open
Method: POST
Headers:
  - Content-Type: application/json

Body (JSON):
{
  "prompt": "{{1.body.prompt}}",
  "registry_url": "https://your-username.github.io/my-brand-design-system/registry.json"
}
```

### 2-4. GitHub 모듈 추가 (코드 저장)
1. "+" 클릭 → "GitHub" 검색 → "Create or Update a File" 선택
2. GitHub 계정 연결
3. 설정:
   - Repository: 결과물 저장할 repo 선택
   - File Path: `generated/{{1.body.page_name}}.tsx`
   - Content: `{{2.data.code}}`
   - Commit Message: `Add {{1.body.page_name}} page`

### 2-5. 결과 알림 (선택사항)
Slack, Email, Notion 등으로 결과 전달

---

## 🔧 Step 3: Vercel 자동 배포 연결

### 3-1. Vercel 프로젝트 생성
1. Vercel 접속 → "Add New Project"
2. GitHub repo 연결 (결과물 저장 repo)
3. Framework: Next.js 선택
4. Deploy

### 3-2. 자동 배포 확인
GitHub에 코드가 push되면 Vercel이 자동으로:
1. 코드 감지
2. 빌드
3. 배포
4. URL 생성

---

## 🎯 사용 방법

### Webhook으로 요청 보내기

```bash
curl -X POST https://hook.make.com/your-webhook-url \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "로그인 페이지 만들어줘. 소셜 로그인 버튼 포함",
    "page_name": "login-page"
  }'
```

### Slack에서 요청 (선택사항)
Make에 Slack 트리거 연결하면:
```
/ui 로그인 페이지 만들어줘
```

### Notion에서 요청 (선택사항)
Notion 데이터베이스에 새 항목 추가하면 자동 트리거

---

## 📁 Registry 커스터마이징

### 색상 변경
`styles/tokens.css` 파일에서:

```css
/* 메인 색상 변경 */
--primary: 221 83% 53%;  /* 이 값을 브랜드 색상으로! */

/* HSL 색상 변환 방법 */
/* 1. https://htmlcolors.com/hex-to-hsl 접속 */
/* 2. HEX 값 입력 (예: #FF5733) */
/* 3. HSL 값 복사 (예: 11 100% 60%) */
```

### 컴포넌트 추가
1. `components/ui/` 폴더에 새 파일 추가
2. `registry.json`의 items에 등록

```json
{
  "name": "new-component",
  "type": "registry:ui",
  "title": "New Component",
  "files": [
    {
      "path": "components/ui/new-component.tsx",
      "type": "registry:ui"
    }
  ]
}
```

---

## ⚠️ 주의사항

1. **GitHub repo는 Public**이어야 v0가 접근 가능
2. **v0.dev API**는 사용량 제한이 있을 수 있음
3. **Vercel 무료 플랜**은 월 100GB 대역폭 제한

---

## 🆘 문제 해결

### v0가 Registry를 못 찾아요
- GitHub Pages가 활성화되었는지 확인
- URL이 정확한지 확인 (끝에 `/registry.json` 포함)

### Make 시나리오가 실패해요
- Webhook URL이 정확한지 확인
- JSON 형식이 올바른지 확인

### Vercel 배포가 안 돼요
- GitHub 연결이 되어있는지 확인
- Build 에러 로그 확인

---

## 🎉 완성!

이제 이렇게 사용할 수 있어요:

1. **요청**: "대시보드 페이지 만들어줘"
2. **자동 처리**: Make → v0 → GitHub → Vercel
3. **결과**: 5분 후 라이브 URL 전달됨!

궁금한 점 있으면 언제든 물어보세요! 🙌
