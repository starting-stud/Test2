# 하루 그림일기 🌸

> 시니어를 위한 AI 그림일기 웹앱 (PWA)

## 📁 파일 구조

```
haru-diary/
│
├── index.html          ← 메인 앱 (haru_journal_v3.html 을 rename)
├── manifest.json       ← PWA 설정
├── service-worker.js   ← 오프라인 캐시 & 알림
│
└── icons/              ← 앱 아이콘 (직접 제작 필요)
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-192.png
    ├── icon-384.png
    └── icon-512.png
```

## 🚀 GitHub Pages 배포 방법

### 1단계 — 저장소 만들기
1. GitHub 접속 → **New Repository**
2. 이름: `haru-diary` (또는 원하는 이름)
3. **Public** 선택 → **Create repository**

### 2단계 — 파일 올리기
```bash
git clone https://github.com/본인아이디/haru-diary.git
cd haru-diary

# 파일 복사
# haru_journal_v3.html → index.html 로 이름 변경 후 복사
# manifest.json 복사
# service-worker.js 복사
# icons/ 폴더 생성 후 아이콘 이미지 추가

git add .
git commit -m "하루 그림일기 첫 배포"
git push origin main
```

### 3단계 — GitHub Pages 활성화
1. 저장소 → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **/ (root)**
4. **Save** 클릭
5. 잠시 후 `https://본인아이디.github.io/haru-diary/` 접속 가능

---

## 🎨 앱 아이콘 만들기 (무료)

[Favicon.io](https://favicon.io/) 또는 [PWA Builder](https://www.pwabuilder.com/imageGenerator) 에서 이미지 하나 업로드하면 모든 크기 자동 생성돼요.

---

## 📱 모바일에서 앱으로 설치하기

### Android (Chrome)
1. 브라우저로 사이트 접속
2. 주소창 오른쪽 **⋮** → **홈 화면에 추가**
3. 앱처럼 설치 완료!

### iPhone (Safari)
1. Safari로 사이트 접속
2. 하단 **공유 버튼** (□↑) 탭
3. **홈 화면에 추가** 탭
4. 앱처럼 설치 완료!

---

## ⚙️ 기능

| 기능 | 설명 |
|------|------|
| 🎨 그림 그리기 | 자유 드로잉, 색상 선택, 지우개 |
| 🔲 윤곽선 툴 | 꽃/집/나무 등 13가지 점선 가이드 |
| 🎤 음성 인식 | 말하면 윤곽선 자동 선택, 일기 받아쓰기 |
| 💬 AI 대화 | 그림 저장 후 하루(AI)가 그림 해석 & 대화 |
| 📖 지난 일기 | 저장한 일기 월별 목록 |
| 📴 오프라인 | 인터넷 없어도 앱 실행 가능 |

---

## 🔧 기술 스택

- **HTML / CSS / JavaScript** (프레임워크 없음)
- **Canvas API** — 그림 그리기
- **Web Speech API** — 음성 인식
- **Claude API** (Anthropic) — AI 대화 & 그림 해석
- **PWA** — 오프라인 지원, 홈 화면 설치
- **localStorage** — 일기 저장

---

## 📝 참고사항

- AI 대화 기능은 Claude API 연동 상태에서 작동합니다
- 일기 데이터는 기기 로컬에 저장됩니다 (서버 없음)
- 음성 인식은 Chrome/Safari 브라우저 권장
