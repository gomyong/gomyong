# Hi, I'm Gomyong 👋

### **Brand & Growth Marketer × Product & AI Automation Builder**
> *Brand Marketing & GTM | Brand Launches & Subscription Growth | Built & Launched an App*

마케팅 전략(GTM · 브랜드 론칭 · 구독 성장)을 기획하는 데 그치지 않고, **직접 웹/모바일 프로덕트와 AI 에이전트 · 크리에이티브 양산 파이프라인 · Slack 운영 봇을 설계하고 배포**해 팀의 실행 속도와 실험 밀도를 끌어올립니다.

---

## 🎯 What I Build

1. **Web Products & Mobile Apps** — 미디어 플랫폼(`Next.js` + GitHub-based MDX CMS), 3D 인터랙티브 교육 PWA(`Three.js`), OCR 기반 크로스플랫폼 앱(`Capacitor`)까지 직접 기획·개발·출시합니다.
2. **AI Creative & Content Ops** — 디자인 병목 없이 대량의 광고 소재와 에디토리얼 카드뉴스를 생산하고 Figma·SNS 발행까지 자동화합니다.
3. **Growth, BI & Marketing Ops Bots** — Meta 광고 데이터, OneDrive 엑셀 리포트, 경쟁사 뉴스레터, 사칭 계정 모니터링과 기획서 작성을 무인/Slack 워크플로우로 자동화합니다.

---

## 📱 1. Web Products, Media & Mobile Apps (Built & Shipped)

| Project | What It Does | Links & Status | Key Tech |
| :--- | :--- | :--- | :--- |
| **UNDERLINE (`BLOGSITE`)** | 파일 기반 MDX + `/studio` 내장 CMS(발행 시 GitHub 커밋→Vercel 자동 재배포)로 호스팅·DB 비용 $0를 구현한 테크·브랜드 인사이트 1인 미디어 플랫폼 | [Live Site](https://blogsite-woad-sigma.vercel.app) · `Private Repo` | `Next.js 15` `TypeScript` `MDX` `Tailwind` |
| **Robotics Quest Lab (`robot-simulator`)** | 직류 전기·ESP32 펌웨어·PID·ROS 2·SLAM까지 45일 풀스택 로보틱스 커리큘럼을 하드웨어 SVG 벤치와 `Three.js` 3D 뷰포트로 학습하는 PWA | [GitHub](https://github.com/gomyong/robot-simulator) · [Live App](https://robot-simulator-pi.vercel.app) | `TypeScript` `Three.js / R3F` `SVG` `PWA` |
| **Quote (`QuoteApp`)** | OCR(Apple Vision / ML Kit / Tesseract.js)로 책의 한 줄을 빠르게 기록하는 오프라인 우선 크로스플랫폼 독서 노트 앱 (iOS / Android / PWA) | [GitHub](https://github.com/gomyong/QuoteApp) | `React` `TypeScript` `Capacitor` `Supabase` `IndexedDB` |

---

## 🤖 2. AI Creative & Marketing Ops Systems (`Private` Archives)

> 현업 브랜드·그로스 오퍼레이션 병목을 해결하기 위해 구축·운영한 시스템들입니다. *(보안 및 비식별화 아카이브 목적으로 Private 보관 중이며, 요청 시 아키텍처 및 데모 공유 가능)*

### Creative & Content Pipelines
| System | What It Does | Status | Key Tech |
| :--- | :--- | :---: | :--- |
| **`ad-creative-matrix-engine`** | Google Sheets 브리프로 3-Track(UI·AI실사·타이포) 50종 Meta 광고 소재를 자동 생성하고 6종 파일럿 검수 후 Figma까지 동기화 | `Private` | `Python` `HTML/CSS` `Chromium` `Gemini` `Figma` |
| **`editorial-cardnews-auto`** | 기사 PDF에서 핵심 야마·이미지를 추출해 `1080×1350` 카드뉴스 생성, 1:1 원문 팩트체크 및 Playwright RPA 자동 발행 | `Private` | `Python` `PyMuPDF` `Gemini` `Playwright` |

### Growth, BI & Brand Security Bots
| System | What It Does | Status | Key Tech |
| :--- | :--- | :---: | :--- |
| **`brand-impersonation-radar`** | 외부 패키지 의존성 없이 Google CSE + Meta Graph API로 브랜드 사칭 계정·광고를 탐지하고 SQLite 중복 제거 후 Slack 보고 | `Private` | `Python (Zero-Dep)` `SQLite` `Slack` `Meta API` |
| **`ad-report-slackbot-kit`** | 클라우드 엑셀 리포트 자동 파싱 + Gemini 기반 소재별 ON/OFF 진단 리포트를 GitHub Actions로 평일 정시 Slack 발송 | `Private` | `Python` `Pandas` `Gemini` `GitHub Actions` |
| **`meta-weekly-sheet-sync`** | Meta Marketing API 연간 누적 데이터를 주간 Google Sheets로 서식·수식 보존 동기화 및 신규 캠페인 탭 자동 생성 | `Private` | `Python` `Meta API` `Google Sheets` `cron-job.org` |
| **`weekly-trend-digest-bot`** | 경쟁사 뉴스레터 IMAP 필터링 + Gemini Search Grounding으로 프로모션·트렌드를 분석해 매주 월요일 Slack 브리핑 | `Private` | `Python` `IMAP` `Gemini Grounding` `GitHub Actions` |
| **`slack-promo-doc-bot`** | Slack `/기획안` 모달 입력만으로 Google Drive 폴더 생성 + WBS·손익 수식·AI 카피가 완비된 7대 표준 기획 시트 자동 생성 | `Private` | `Python` `Slack Bolt` `Google Drive/Sheets` `Gemini` |

---

## 🧠 3. Domain AI Agents & Tools (`Public`)

| Repository | What It Does | Links | Key Tech |
| :--- | :--- | :--- | :--- |
| **`finding-Ten-Bagger`** | 최신 공시(10-Q/DART) 실시간 리서치와 4-Gate 스크리닝, 사전 부검(Pre-Mortem), 요구 CAGR 역산을 수행하는 투자 분석 에이전트 | [GitHub](https://github.com/gomyong/finding-Ten-Bagger) | `AI Agent` `Prompt Pipeline` `Financial Analysis` |
| **`my-home-finder`** | 스트레스 DSR·LTV 시뮬레이터와 국토부 실거래가·청약홈 Open API를 결합한 대화형 부동산 코치 CLI (`--demo` 지원) | [GitHub](https://github.com/gomyong/my-home-finder) | `Python` `Public Open API` `Agent Skill` |
| **`Technical-GEO-And-SEO-Diagnostic-Architect`** | `robots.txt` AI 봇 분리·WAF 프로브·Raw vs Playwright DOM·`JSON-LD`·RAG 청킹(40~60단어)을 실측 진단하고, 경영진 요약·유관 부서 요청서·즉시 적용 코드 3부 보고서를 생성하는 GEO/AEO/SEO 에이전트 파이프라인 | [GitHub](https://github.com/gomyong/Technical-GEO-And-SEO-Diagnostic-Architect) | `Python` `httpx` `Playwright` `JSON-LD` `GEO/AEO` |

---

## 🛠️ Tech & Automation Stack

* **Frontend & Apps:** `Next.js 15` · `React` · `TypeScript` · `Tailwind CSS` · `Three.js` · `Capacitor` · `Supabase`
* **Backend & Automation:** `Python 3.11+` · `Node.js` · `Playwright / Headless Chromium` · `GitHub Actions` · `Slack Bolt & Block Kit`
* **AI & Data:** `Google Gemini API (Search Grounding / Image)` · `Structured Prompt Pipelines` · `Pandas` · `SQLite`
* **Marketing & Workspace APIs:** `Meta Marketing / Graph API` · `Google Sheets & Drive API` · `Figma` · `Vercel`

---

## 📫 Connect
* **GitHub:** [github.com/gomyong](https://github.com/gomyong)
* **Focus:** Brand Marketing · GTM · Subscription Growth · Product & AI Ops Automation
