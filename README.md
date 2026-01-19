# 🎨 My Brand Design System

shadcn/ui 기반 커스텀 디자인 시스템 Registry

## 🚀 빠른 시작

### v0.dev에서 사용하기

1. [v0.dev](https://v0.dev) 접속
2. 프롬프트 입력 시 Registry URL 함께 전달:

```
이 Registry를 사용해서 로그인 페이지 만들어줘:
https://YOUR_USERNAME.github.io/my-brand-design-system/registry.json
```

### CLI로 컴포넌트 설치

```bash
npx shadcn@latest add https://YOUR_USERNAME.github.io/my-brand-design-system/r/button.json
```

---

## 📦 포함된 컴포넌트

| 컴포넌트 | 설명 |
|---------|------|
| `button` | 브랜드 스타일 버튼 (7가지 variants) |
| `card` | 브랜드 스타일 카드 |
| `input` | 브랜드 스타일 입력 필드 |

---

## 🎨 브랜드 색상

| 용도 | 색상 | HEX |
|------|------|-----|
| Primary | 🔵 | #3B82F6 |
| Secondary | 🟢 | #10B981 |
| Accent | 🟠 | #F59E0B |
| Destructive | 🔴 | #EF4444 |

---

## 🛠️ 커스터마이징

### 색상 변경

`styles/tokens.css` 파일에서 CSS 변수 수정:

```css
:root {
  --primary: 221 83% 53%;  /* HSL 형식 */
}
```

### 새 컴포넌트 추가

1. `components/ui/` 폴더에 컴포넌트 파일 추가
2. `registry.json`에 등록

---

## 📁 파일 구조

```
├── registry.json          # Registry 메인 설정
├── styles/
│   └── tokens.css         # 디자인 토큰 (색상, 폰트 등)
├── components/
│   └── ui/
│       ├── button.tsx     # 버튼 컴포넌트
│       ├── card.tsx       # 카드 컴포넌트
│       └── input.tsx      # 입력 필드 컴포넌트
├── SETUP_GUIDE.md         # Make.com 연동 가이드
└── make-scenario-blueprint.json  # Make 시나리오 템플릿
```

---

## 🔗 Make.com 연동

자동화 워크플로우 설정은 [SETUP_GUIDE.md](./SETUP_GUIDE.md) 참고

---

## 📝 라이선스

MIT License
