<p align="center">
  <a href="https://glucobridge-seeun.streamlit.app/"><img src="assets/glucobridge_banner.png" alt="GlucoBridge — 나의 혈당 기록, 더 쉽게 이해하기." width="100%"></a>
</p>

<p align="center">
  <a href="https://glucobridge-seeun.streamlit.app/"><img src="https://static.streamlit.io/badges/streamlit_badge_black_white.svg" alt="Open in Streamlit"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Streamlit-1.66-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit 1.66">
  <img src="https://img.shields.io/badge/Gemini-API-5a6cee?logo=googlegemini&logoColor=white" alt="Gemini API">
  <img src="https://img.shields.io/badge/UI-한국어%20%7C%20English-3cc8a0" alt="Korean and English UI">
</p>

<p align="center">
  <a href="https://glucobridge-seeun.streamlit.app/"><b>▶ 앱 바로 실행하기</b></a>
  &nbsp;·&nbsp;
  <a href="#화면-미리보기">화면 미리보기</a>
  &nbsp;·&nbsp;
  <a href="#주요-기능">주요 기능</a>
  &nbsp;·&nbsp;
  <a href="#로컬-실행">로컬 실행</a>
  &nbsp;·&nbsp;
  <a href="#데이터와-개인정보">데이터와 개인정보</a>
</p>

---

# GlucoBridge · 혈당 & 생활습관 기록

혈당·HbA1c를 기록하고, 측정 조건별 통계와 차트로 정리하고, 진료 때 가져갈 리포트까지 만들어 주는 한·영 이중 언어 Streamlit 앱입니다.
계산된 통계는 사용자가 동의할 때만 Gemini에 보내 쉬운 말로 설명받을 수 있습니다.

> **교육·포트폴리오용 프로토타입입니다.** 의료기기가 아니며 진단이나 약·인슐린 용량을 안내하지 않습니다. 실제 환자 데이터를 저장·처리하는 용도로 쓰지 마세요.

**▶ 바로 실행하기: https://glucobridge-seeun.streamlit.app/**

> 무료 호스팅이라 한동안 접속이 없으면 앱이 잠들 수 있습니다. "Zzzz" 화면이 보이면 **Yes, get this app back up!** 을 누르고 30초 정도 기다려 주세요.
> 처음이라면 첫 화면의 **가상 데이터 불러오기**로 29건의 가상 기록을 넣고 모든 기능을 둘러볼 수 있어요.

![GlucoBridge 첫 화면 — 가상 데이터 29건을 불러온 상태](assets/screenshots/home.png)

## 화면 미리보기

| 혈당 데이터 분석 | AI 기록 설명 |
| --- | --- |
| ![측정 조건별 산점도, 기록 비중, 주간 평균 차트](assets/screenshots/analysis.png) | ![분석 근거 표와 Gemini 전송 동의 체크박스](assets/screenshots/ai_insights.png) |
| 입력한 측정값만 점으로 찍고, 측정하지 않은 구간은 이어 그리지 않아요. | 계산된 통계와 질문만, 동의한 경우에만 Gemini로 보내요. |

| 혈당 기록 | 진료 준비 리포트 |
| --- | --- |
| ![날짜·시간·측정 조건·방법을 함께 남기는 기록 폼](assets/screenshots/record.png) | ![기간·언어·단위를 골라 만드는 진료 준비 리포트](assets/screenshots/report.png) |
| 측정 시각, 공복·식후 조건, 측정 방법을 함께 기록해요. | 한국어·영어 리포트를 HTML로 받아 브라우저에서 PDF로 저장할 수 있어요. |

<table>
  <tr>
    <td width="300"><img src="assets/screenshots/mobile.png" alt="GlucoBridge 모바일 화면" width="280"></td>
    <td>
      <b>건강 습관 커뮤니티 (시연용)</b><br><br>
      <img src="assets/screenshots/community.png" alt="식단·운동·생활습관 게시글과 글쓰기 폼" width="100%"><br><br>
      식단·운동·생활습관 글과 좋아요·댓글은 <b>현재 세션 안에서만</b> 동작하는 데모예요. 휴대폰 화면에서도 같은 기능을 쓸 수 있어요.
    </td>
  </tr>
</table>

> 위 화면의 수치는 모두 앱에 들어 있는 **가상 데이터**입니다. 실제 측정값이 아닙니다.

## 주요 기능

| 메뉴 | 할 수 있는 일 |
| --- | --- |
| 🩸 **기록** | 혈당·HbA1c를 날짜·시각, 측정 조건(공복·식전·식후·취침 전), 측정 방법(손끝 채혈·CGM·검사실), 메모와 함께 저장 |
| 📊 **분석** | 입력한 측정값만 그린 산점도, 조건·방법별 통계(건수·평균·중앙값·최소·최대), 기록 비중, 주간 평균 · mg/dL ⇄ mmol/L 전환 |
| ✨ **AI 설명** | 계산된 통계를 Gemini가 쉬운 말로 설명하고 진료 때 물어볼 질문 제안 · 전송 동의 체크 필수 · API 키가 없으면 자동 통계 요약으로 대체 |
| 📑 **진료 리포트** | 기간·언어·단위를 골라 한·영 리포트(HTML) 생성 → 브라우저 인쇄로 PDF 저장 · AI 설명은 원할 때만 따로 표시해 포함 |
| 💬 **커뮤니티** | 식단·운동·생활습관 글, 좋아요, 댓글 (세션 한정 시연) |
| 📦 **데이터** | 전체 기록 CSV 백업·불러오기, 예시 CSV 다운로드 · 이전 VITALOG 프로토타입 CSV와 호환 |

화면 위쪽에서 **당뇨 관리 / 건강 관리** 모드, **한국어 / English**, **mg/dL / mmol/L** 단위를 바로 바꿀 수 있습니다.

## 배포 주소

| 구분 | 주소 |
| --- | --- |
| 앱 (Streamlit Community Cloud) | https://glucobridge-seeun.streamlit.app/ |
| 소스 코드 | https://github.com/seeun-jang/streamlit-lab |

## 프로젝트 구조

```text
streamlit-lab/
├── app.py                   # 화면, 한·영 UI, 통계·차트, CSV, 리포트, AI 설명, 커뮤니티 데모
├── requirements.txt
├── assets/
│   ├── mascot.png           # 하트를 안은 혈액 방울 마스코트
│   ├── glucobridge_banner.png
│   └── screenshots/         # README용 화면 캡처
├── .streamlit/
│   └── config.toml          # 테마 설정
└── .devcontainer/           # GitHub Codespaces 실행 환경
```

## 로컬 실행

Python 3.11 이상을 권장합니다.

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

### Gemini AI 설명 켜기 (선택)

`.streamlit/secrets.toml`을 만들고 키를 넣습니다. 이 파일은 **절대 커밋하지 마세요.**

```toml
GEMINI_API_KEY = "YOUR_REAL_KEY"
GEMINI_MODEL = "gemini-3.8-flash"   # 생략하면 이 모델을 사용
```

Streamlit Community Cloud에서는 앱의 **Settings → Secrets**에 같은 내용을 넣습니다.
키가 없어도 기록·차트·리포트·CSV·커뮤니티 데모는 모두 동작하고, AI 설명 메뉴는 자동 통계 요약을 보여 줍니다.

### 빠른 점검

```bash
python -m py_compile app.py
```

## 데이터와 개인정보

- 기록은 `st.session_state`에만 있어 새로고침·재접속 시 사라질 수 있습니다. 떠나기 전에 **데이터** 메뉴에서 CSV로 백업하세요.
- 영구 데이터베이스에 저장하지 않습니다. 개인을 알아볼 수 있는 정보는 입력하지 마세요.
- AI 설명은 사용자가 동의했을 때만 **계산된 통계와 질문**을 Gemini로 보냅니다. 메모와 개별 측정값은 자동으로 포함되지 않습니다.
- 커뮤니티는 시연용이라 실제 게시글 관리(모더레이션) 기능이 없습니다.
- 시간은 한국 표준시(KST, UTC+09:00) 기준으로 저장하고, 리포트에도 시간대를 표시합니다.

## 일부러 넣지 않은 것

- 실제 계정·로그인, 영구 저장소, 공유되는 온라인 커뮤니티
- 병원 자동 전송, 의료진 확인, EMR 연동
- FHIR R5 내보내기, CGM 기기 연동 (향후 단계 후보)
- 실제 의료 경보, 진단, 약·인슐린 권고

---

<details>
<summary><b>English summary</b></summary>

GlucoBridge is a bilingual (Korean / English) Streamlit prototype for a blood-glucose and lifestyle journal: manual glucose and HbA1c logging, grouped statistics and charts of entered readings only, optional Gemini explanations of computed metrics (consent required), print-ready visit reports, CSV backup, and a session-only healthy-habits community demo.

**Live app:** https://glucobridge-seeun.streamlit.app/

It is an educational / portfolio prototype, not a medical device. It doesn't diagnose or give dosing advice and is not meant for real patient data.

</details>
