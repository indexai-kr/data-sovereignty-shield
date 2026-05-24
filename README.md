# Data Sovereignty Shield

**웹 콘텐츠의 무단 AI 학습 수집을 탐지·기록·증거화하고, 데이터 사용 정책과 접근 경계를 명확히 하기 위한 방어형 오픈소스 도구입니다.**

Data Sovereignty Shield is an open-source defensive toolkit for detecting, logging, and governing AI crawler access to public web content. It helps creators, small businesses, and organizations express machine-learning usage policies, record crawler evidence, embed provenance markers, and enforce consent-based access boundaries.

---

## 왜 필요한가

- AI 크롤러가 웹사이트 콘텐츠를 무단 수집하여 모델 학습에 사용하고 있습니다
- robots.txt를 무시하는 크롤러가 증가하고 있습니다
- 콘텐츠 제작자, 중소기업, 기관은 자신의 데이터가 어디에 쓰이는지 알 수 없습니다
- 무단 수집이 발생해도 증거가 없어 법적 대응이 불가능합니다
- **데이터 주권은 기본 권리입니다**

## 핵심 원칙

```
AI가 데이터를 수집하는 것은 기술의 문제다.
데이터 소유자가 동의 없이 수집당하는 것은 권리의 문제다.

이 도구는 공격하지 않는다.
방어하고, 기록하고, 증거를 남긴다.
```

---

## 기존 도구와의 차이

기존 anti-scraping 도구: 봇을 탐지하고 막는다.

Data Sovereignty Shield: AI crawler 접근을 탐지하고, 데이터 사용 정책을 명시하며, 무단 접근 증거를 남기고, 카나리/출처 추적으로 사후 입증을 지원한다.

---

## 구조

```
data-sovereignty-shield/
├─ README.md
├─ LICENSE                        # Apache 2.0
├─ CONTRIBUTING.md                # 기여 가이드
│
├─ crawler_guard/                 # 크롤러 탐지 및 차단
│  ├─ user_agent_detector.py      # AI 크롤러 User-Agent 식별
│  ├─ ip_rate_limiter.py          # IP 기반 접근 빈도 제한
│  ├─ robots_policy_checker.py    # robots.txt / ai.txt 준수 여부 검사
│  └─ suspicious_crawler_score.py # 의심 크롤러 점수 산출
│
├─ consent_gateway/               # 데이터 사용 정책
│  ├─ ai_training_policy.py       # AI 학습 허용/거부 정책 생성
│  ├─ license_header_injector.py  # HTML/API 응답에 라이선스 헤더 삽입
│  └─ dataset_usage_terms.py      # 데이터셋 사용 조건 명시
│
├─ watermark/                     # 출처 추적
│  ├─ text_canary_marker.py       # 텍스트에 추적용 카나리 문구 삽입
│  ├─ provenance_stamp.py         # 콘텐츠 출처 스탬프
│  └─ output_trace_detector.py    # AI 출력에서 카나리 문구 탐지
│
├─ evidence/                      # 증거 기록
│  ├─ access_log_schema.json      # 접근 로그 스키마
│  ├─ crawler_event_logger.py     # 크롤러 이벤트 JSONL 기록
│  └─ evidence_exporter.py        # 법적 증거 패키지 내보내기
│
├─ honeypot/                      # 크롤러 트랩
│  ├─ crawler_trap_page.py        # 일반 사용자에게 보이지 않는 트랩 페이지
│  └─ canary_url_generator.py     # 고유 추적 URL 생성
│
├─ examples/                      # 적용 예시
│  ├─ nginx_config_example.conf
│  ├─ cloudflare_rules_example.md
│  └─ fastapi_middleware_example.py
│
└─ tests/
   ├─ test_user_agent_detector.py
   ├─ test_rate_limiter.py
   ├─ test_canary_marker.py
   ├─ test_crawler_score.py
   └─ test_evidence_exporter.py
```

---

## 빠른 시작

### 1. 크롤러 탐지

```python
from crawler_guard.user_agent_detector import detect_ai_crawler

request_ua = "Mozilla/5.0 (compatible; GPTBot/1.0; +https://openai.com/gptbot)"

result = detect_ai_crawler(request_ua)
# {
#   "is_ai_crawler": True,
#   "crawler_name": "GPTBot",
#   "organization": "OpenAI",
#   "action": "block",
#   "timestamp": "2026-05-24T06:00:00+0900"
# }
```

### 2. AI 학습 정책 생성

```python
from consent_gateway.ai_training_policy import generate_ai_txt

policy = generate_ai_txt(
    allow_search_indexing=True,
    allow_ai_training=False,
    allow_summarization=True,
    contact="admin@example.com"
)
# ai.txt 파일 생성 — robots.txt의 AI 버전
```

### 3. 카나리 문구 삽입

```python
from watermark.text_canary_marker import embed_canary

original = "요양원 운영 가이드라인 제3조..."
marked = embed_canary(original, owner_id="facility_001")
# 텍스트에 비가시적 카나리 삽입
# 나중에 AI 출력에서 이 카나리가 발견되면 → 무단 학습 증거
```

### 4. 증거 패키지 내보내기

```python
from evidence.evidence_exporter import export_evidence_package

package = export_evidence_package(
    log_path="logs/crawler_events.jsonl",
    output_path="evidence/report_2026_05.zip"
)
# 법적 대응용 증거 패키지: 로그 + 타임스탬프 + 스크린샷 해시
```

---

## 탐지 가능한 AI 크롤러

| 크롤러 | 운영사 | 용도 |
|--------|--------|------|
| GPTBot | OpenAI | GPT 학습 데이터 수집 |
| Google-Extended | Google | Gemini 학습 데이터 수집 |
| ClaudeBot | Anthropic | Claude 학습 데이터 수집 |
| CCBot | Common Crawl | 공개 데이터셋 수집 |
| Bytespider | ByteDance | TikTok/Doubao 학습 |
| FacebookBot | Meta | LLaMA 학습 데이터 수집 |
| Amazonbot | Amazon | Alexa/Titan 학습 |
| cohere-ai | Cohere | 모델 학습 |
| PerplexityBot | Perplexity | 검색 AI |
| (추가 가능) | 커뮤니티 기여 환영 | |

---

## 허용 / 비허용 범위

### ✅ 이 도구가 하는 것
- AI 크롤러 탐지 및 식별
- 접근 로그 기록 (타임스탬프 포함)
- 워터마크/카나리 문구 삽입
- robots.txt / ai.txt 정책 자동 생성
- 무단 수집 증거 패키지 생성
- 의심 크롤러 접근 제한 (rate limit)
- 합법적 차단 및 거부

### ❌ 이 도구가 하지 않는 것
- 모델을 망가뜨리기 위한 데이터 오염 (poisoning)
- 봇에게 악성/기만 데이터 제공
- 특정 서비스 장애 유발 (DDoS)
- 우회·침투·공격 자동화
- 개인정보 수집

---

## 관련 규제

| 규제 | 내용 | 연결 |
|------|------|------|
| EU AI Act (2026.8) | 학습 데이터 출처 공개 의무 | 증거 패키지 |
| 한국 AI 기본법 (2026.1) | 고영향 AI 데이터 관리 | 정책 생성 |
| GDPR | 개인정보 처리 동의 | 동의 게이트웨이 |
| 한국 저작권법 | 무단 복제/학습 금지 | 카나리/증거 |

---

## 기여하기

이 프로젝트는 누구나 참여할 수 있습니다.

1. Fork → Branch → PR
2. 새로운 크롤러 User-Agent 추가
3. 미들웨어 예제 추가 (Django, Express, Spring 등)
4. 증거 패키지 포맷 개선
5. 다국어 문서 번역
6. 테스트 추가

자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요.

---

## 라이선스

CC BY-NC 4.0 (Creative Commons Attribution-NonCommercial 4.0 International)

자유롭게 사용·수정·배포할 수 있으나 상업적 이용은 금지됩니다.
상업적 이용이 필요한 경우 founder@indexai.kr로 문의하세요.

---

## 만든 사람

**INDEX AI (주식회사 인덱스에이아이)**

데이터 주권은 기본 권리입니다.
AI가 데이터를 수집하는 것은 기술의 문제입니다.
동의 없이 수집당하는 것은 권리의 문제입니다.

> *"지배당하지 않을 권리 — A0"*

[indexai.kr](https://indexai.kr) | [reflearning.com](https://reflearning.com)
