<div align="center">

# 🌙 뭉이 (Moongi)

### 목소리의 감정을 듣고, 빛으로 위로하는 AI 무드램프

**음성 감정 인식(SER) 기반 감정 힐링 & 수면 케어 스마트 무드램프**

[![KOICA Capstone](https://img.shields.io/badge/KOICA_×_상명대_×_MUST-캡스톤_전시-1E5AA8?style=for-the-badge)](https://www.pressian.com/pages/articles/2026091709371602690)
[![COSS 대상](https://img.shields.io/badge/🏆_COSS_스타트업_경진대회-대상-F2B705?style=for-the-badge)](https://github.com/hyun-sai/Moong-Care1)

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi_5-A22846?logo=raspberrypi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)

<br>

<img src="docs/images/team-lamp.jpg" height="380" alt="뭉이 무드램프 시연 부스" />
&nbsp;
<img src="docs/images/demo.jpg" height="380" alt="현장 시연" />

<sub>2026.09.11 몽골 울란바토르, KOICA 역량강화사업 종료보고회 캡스톤 전시</sub>

</div>

<br>

## 💬 왜 만들었나

> 지친 목소리로 "아… 괜찮아"라고 말해도, 텍스트만 읽는 AI에게 남는 건 "괜찮아" 세 글자뿐입니다.

지금의 음성 AI는 대부분 말을 글자로 바꾼 뒤(STT) 그 글자만 분석합니다. 그래서 한숨, 비꼬는 말투, 억누른 목소리처럼 **목소리에 담긴 감정**을 놓칩니다.

뭉이는 **목소리 자체의 감정(SER)** 과 **말의 내용(LLM)** 을 함께 읽고, 침대 옆 무드램프의 **빛과 목소리**로 반응합니다.

<br>

## ✨ 주요 기능

| | 기능 | 설명 |
|:-:|---|---|
| 🎙️ | **목소리 감정 인식** | emotion2vec으로 음성 감정을 분석하고, 14가지 세부 감정으로 정리 |
| 🧠 | **숨은 감정 구분** | 음성 감정과 LLM을 함께 써서 비꼬는 말투, 억누른 감정을 구분 |
| 💡 | **실시간 감정 조명** | 대화 중 감정에 맞춰 24구 NeoPixel LED 색이 바뀜 |
| 🌙 | **수면 케어 모드** | 대화가 끝나면 쌓인 감정에 맞는 수면 색 4가지 중 하나로 전환, 2분 30초 뒤 자동 종료 |
| 💌 | **뭉이의 마음 편지** | 대화 세션의 감정을 화면으로 정리하고 음성으로 들려줌 |
| 🗣️ | **먼저 말 걸기** | 뭉이가 먼저 질문해서 자연스럽게 이야기를 꺼내게 함 |

<br>

## 🔧 하드웨어

<table>
<tr>
<td width="55%">

3D 프린팅한 램프 안에 아래 부품을 넣었습니다.

- **Raspberry Pi 5**
- **ReSpeaker 2** 마이크
- 스피커
- 버튼 1개
- **24구 NeoPixel LED 링**

버튼 하나로 녹음부터 감정 응답, 수면 케어까지 동작합니다.

</td>
<td width="45%" align="center">
<img src="docs/images/team-poster.jpg" width="260" alt="팀원과 포스터" />
</td>
</tr>
</table>

<br>

## 🔄 동작 흐름

| 단계 | 동작 |
|:-:|---|
| 1️⃣ | **버튼 1번** 녹음 시작 → **버튼 2번** 녹음 끝, 서버로 전송 |
| 2️⃣ | **SenseVoice**로 텍스트 변환 · **emotion2vec**으로 음성 감정 분석 |
| 3️⃣ | 9가지 감정을 **14가지 세부 감정**으로 정리 |
| 4️⃣ | **LLM** 공감 응답 생성 → **TTS** 음성 합성 |
| 5️⃣ | 라즈베리파이 스피커로 재생 + **LED 감정 색** |
| 🌙 | **길게 누르기**: 쌓인 감정에 맞는 수면 색 → 2분 30초 뒤 자동 종료 |

<br>

## 📊 결과

| 항목 | 결과 |
|---|---|
| ⚡ 응답 속도 | 6단계 백엔드 파이프라인이 **1.5초 안에** 동작 |
| 🎭 숨은 감정 | 빈정거림·억누른 말투가 담긴 음성 20개로 내부 평가 (표준 데이터셋 벤치마크는 아님) |
| 💡 조명·수면 | 실시간 LED 색 변화, 수면 색 자동 전환, 자동 전원 종료 동작 확인 |
| 💌 화면 | 먼저 말 걸기와 "뭉이의 마음 편지" 화면 동작 확인 |

<details>
<summary><b>📄 포스터 크게 보기</b></summary>
<br>
<p align="center"><img src="docs/images/poster.jpg" width="700" alt="캡스톤 포스터" /></p>
</details>

<br>

## 🏆 전시와 수상

**🇲🇳 KOICA × 상명대 × 몽골과학기술대(MUST) 캡스톤 전시**
- 몽골과학기술대학교 정보통신대학 역량강화사업(KOICA, 2019~2026) 종료보고회
- 2026년 9월 11일, 몽골 울란바토르 코퍼레이트 호텔
- 한국 4개 팀, 몽골 5개 팀의 AI·IoT 캡스톤 작품 전시에서 뭉이를 실물로 시연

**📰 행사 보도**
- [프레시안: 상명대, 몽골 ICT 교육·연구 역량 강화…7년 사업 마무리 (2026.09.17)](https://www.pressian.com/pages/articles/2026091709371602690)
- [충남일보: 상명대, 6년간 이어온 몽골 ICT 교육·연구 역량강화 성과 한자리에 (2026.09.17)](https://www.chungnamilbo.co.kr/news/articleView.html?idxno=910341)

<sub>기사는 종료보고회 전체를 다루며, 캡스톤 작품 전시를 함께 소개합니다.</sub>

**🏆 제3회 COSS 스타트업 경진대회 대상**
- 뭉케어의 첫 버전(웹 프로토타입)으로 수상 → [Moong-Care1 저장소](https://github.com/hyun-sai/Moong-Care1)
- 이번 저장소는 그 아이디어를 **실제 하드웨어 무드램프**로 만든 버전입니다.

<br>

## 👥 팀

<table>
<tr>
<td align="center"><a href="https://github.com/leegoeun-art"><img src="https://github.com/leegoeun-art.png" width="90" /><br><b>이고은</b></a><br><sub>@leegoeun-art</sub></td>
<td align="center"><a href="https://github.com/somgam6373"><img src="https://github.com/somgam6373.png" width="90" /><br><b>이준혁</b></a><br><sub>@somgam6373</sub></td>
<td align="center"><a href="https://github.com/hyun-sai"><img src="https://github.com/hyun-sai.png" width="90" /><br><b>최현성</b></a><br><sub>@hyun-sai</sub></td>
</tr>
</table>

<sub>상명대학교 컴퓨터과학과</sub>

<br>

---

# 🛠 서버 개발 문서

아래는 MoongCare 서버(FastAPI)의 구조와 실행 방법입니다.

'뭉이' 캐릭터와 음성으로 대화하며 감정을 분석하고, 대화 종료 시 자동으로 일기를 생성해주는 FastAPI 백엔드. STT(SenseVoice) → SER(emotion2vec) → LLM 대화(OpenAI) → TTS(OpenAI gpt-4o-mini-tts) → 일기 생성(OpenAI) 파이프라인을 하나의 서버로 묶는다.

## 아키텍처 한 줄 요약

FastAPI 앱 하나, 모델(STT/SER)은 서버 시작 시(`lifespan`) 한 번만
GPU에 로드해서 싱글톤으로 재사용. TTS는 OpenAI API 호출이라 로컬
모델 로딩이 없다. 대화 상태(턴 기록 + 감정 누적)는
`session_id`별로 **프로세스 메모리**에만 들고 있다가, 일기 생성 시점에만
MySQL에 최종 저장한다. 라우터는 얇게 — 입력 검증하고 service 함수 하나
호출해서 pydantic 모델로 응답하는 게 전부.

```
클라이언트
  └─ POST /api/v1/voice/analyze (session_id, webm 오디오)
       webm→wav(ffmpeg) → [STT ‖ SER ‖ pitch 분석 병렬 실행] → 세션 메모리에 turn 추가
       응답: { transcript, emotions, pitch_mean, pitch_std }
  └─ POST /api/v1/chat/reply (session_id, transcript, emotions)
       세션 히스토리 로드 → OpenAI 호출(감정 반영 프롬프트) → assistant turn 기록
       응답: { reply_text }
  └─ POST /api/v1/tts (text, session_id, voice)
       세션 최근 user 감정 → 톤 instruction 매핑 → OpenAI gpt-4o-mini-tts 호출
       → wav 바이너리
  (위 3단계를 대화 턴 수만큼 반복)
  └─ POST /api/v1/session/end (session_id)
       누적 감정 평균 + dominant_emotion 계산 (세션은 안 지움)
       응답: { dominant_emotion, average_emotions }
  └─ POST /api/v1/diary/generate (session_id)
       세션 히스토리+평균감정으로 OpenAI가 1인칭 일기 + 한줄요약 생성
       → MySQL 저장 → 세션 메모리 정리(여기서만 세션이 삭제됨)
       응답: { diary_id, diary_text, summary, dominant_emotion }
```

---

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| STT | SenseVoice (`iic/SenseVoiceSmall`, funasr) |
| SER (감정분석) | emotion2vec (`iic/emotion2vec_plus_large`, funasr) |
| TTS | OpenAI `gpt-4o-mini-tts` (preset voice 선택 + 감정 기반 instructions) |
| LLM | OpenAI Chat Completions (대화 응답 + 일기/요약 생성) |
| DB | MySQL (로컬 인스턴스) |
| 웹 프레임워크 | FastAPI + uvicorn |
| 환경 | Python 3.10, Windows, GPU 8GB (torch cu121) |

---

## 왜 이렇게 만들었나 (설계 결정)

**GPU를 쓰는 이유**
실시간 대화 앱이라 한 턴마다 STT+SER를 돌려야 한다. CPU로 추론하면
합쳐서 여러 초 걸려 대화 UX로 못 쓴다. GPU면 1~2초대로 줄어든다.
GPU가 8GB 카드 한 장뿐이라 두 모델이 자원을 두고 충돌하지 않도록
`asyncio.Lock`(`stt_lock`/`ser_lock`)을 `app.state`에 두고 추론 구간을
직렬화한다. blocking 추론 호출은 `run_in_threadpool`로 감싸서 이벤트
루프가 막히지 않게 한다. TTS는 로컬 GPU 모델이 아니라 OpenAI API
호출이라 이 락에 안 걸린다 (아래 "TTS를 OpenAI API로 바꾼 이유" 참고).

**TTS를 OpenAI API로 바꾼 이유**
원래 TTS는 로컬 CosyVoice3(zero-shot voice clone, GPU 상주 모델)를
썼다. 커스텀 목소리 clone은 포기하고 OpenAI `gpt-4o-mini-tts` API
호출로 교체했다 — GPU 한 장에 세 모델(STT/SER/TTS)을 얹고 락으로
직렬화하는 부담을 덜고, `instructions` 파라미터로 세션의 최근 user
감정에 맞춰 톤(위로/차분함/밝음 등)을 자연어로 지시할 수 있어서다.
대신 목소리는 clone이 아니라 OpenAI preset 중 클라이언트가 고른 것을
쓴다 (`config.py`의 `TTS_ALLOWED_VOICES`). 관련 결정은
`docs/superpowers/specs/2026-07-20-openai-tts-emotion-design.md` 참고.

**STT 결과를 후처리(태그 제거)하는 이유**
SenseVoice raw 출력은 `<|ko|><|NEUTRAL|><|Speech|><|woitn|>오늘 발표가
잘 됐어요` 처럼 언어/감정/이벤트/ITN 태그가 문장 앞에 그대로 붙어서
나온다. 이걸 그대로 GPT 프롬프트에 넣으면 응답 품질이 떨어지고, API
응답이나 일기에도 지저분하게 노출된다. `utils/text_parser.py`의
`strip_sensevoice_tags`(정규식 `<\|.*?\|>`)로 순수 텍스트만 남긴다.
(funasr가 제공하는 `rich_transcription_postprocess`는 태그를 이모지로
바꿔치기하는 함수라 우리 목적과 안 맞아서 안 씀 — 우리는 이모지 없이
그냥 태그만 지우면 됨.)

**SER 결과를 후처리하는 이유**
emotion2vec raw 출력은 `labels: ["生气/angry", "开心/happy", ...]`,
`scores: [0.05, 0.65, ...]` 형태의 병렬 배열이고 라벨에 중국어가 섞여
있다. 이걸 그대로 못 쓰는 이유:
- API 응답 스펙이 `{"angry": 0.05, ...}` 형태의 dict를 요구함
- `services/emotion_session.py`가 턴마다 감정을 누적 합산하는데
  (`emotion_sums[cls] += ...`), 이게 되려면 클래스 이름이 매 턴 동일한
  영어 키로 고정돼 있어야 함

그래서 `services/ser_service.py`의 `parse_emotion2vec_output`이
`"生气/angry"`에서 영어 부분만 뽑아 고정된 영어 키 dict로 변환한다.

**피치(pitch) 분석을 추가한 이유**
emotion2vec 감정 점수만으로는 "이 판단을 얼마나 믿을 수 있나"를 알기 어렵다.
`voice/analyze` 응답에 `pitch_mean`/`pitch_std`(발화 구간 F0 평균/표준편차,
Hz 단위)를 추가해서 사람이 참고할 수 있는 보조 지표로 노출한다 — 서버 판단
로직(감정 선택, 챗 응답, 일기 생성)에는 관여하지 않는 순수 부가 정보다.
`pitch_std`는 정식 jitter/shimmer 지표가 아니라 발화 전체의 억양 기복을
"떨림" 근사치로 쓰는 것뿐이다. 계산은 `pyworld` 패키지로 한다.
`services/pitch_service.py`
가 담당하고, GPU를 안 쓰는 순수 CPU 연산이라 STT/SER와 함께
`asyncio.gather`로 병렬 실행된다. (실측 사례: transcript가 `"."`처럼
STT가 못 알아들은 경우에도 `pitch_mean`이 정상 범위로 나오면 "소리는
났는데 인식만 실패한 것"과 "진짜 무음"을 구분하는 데 도움이 된다.)

**세션을 DB가 아니라 메모리에 두는 이유**
데모/발표용 로컬 단일 프로세스 환경이라 서버 재시작 시 세션이 날아가도
문제없다는 전제. 매 턴마다 DB를 왕복하는 대신 메모리에 두고, 대화가
끝나서 일기로 확정될 때만 MySQL에 쓴다. `session/end`는 세션을 지우지
않고(재조회 가능해야 하니까), `diary/generate`가 끝나야 비로소
`SESSIONS.pop(session_id)`로 정리한다.

**무음/의미없는 발화 가드**
STT가 침묵이나 잡음을 두고 `"I."`, `"."` 같은 의미 없는 텍스트를
만들어내는(hallucination) 경우가 실제로 있었다. 이런 짧은 transcript로
LLM을 부르면 토큰 낭비고, LLM이 근거 없이 "힘들었구나" 식으로 넘겨짚는
이상한 응답을 만든다. `services/chat_service.py`에 가드를 추가해서
(구두점 제거 후 길이 2 미만이면) OpenAI 호출 자체를 스킵하고
`"음... 잘 못 들었어. 다시 한 번 말해줄래?"` 고정 응답을 반환한다.

**CORS를 열어둔 이유**
`scripts/manual_test.html` 같은 로컬 테스트 페이지에서 브라우저 fetch로
직접 API를 호출할 수 있어야 해서 `main.py`에 `CORSMiddleware`를 넣어
모든 origin을 허용해뒀다. 로컬 개발/데모용 설정이고, 배포 환경에서는
좁혀야 한다.

**LLM 프로바이더는 OpenAI**
한 번 Claude API로 바꿔봤다가 크레딧 문제로 다시 OpenAI로 되돌렸다.
`services/openai_client.py`가 OpenAI SDK를 감싸고,
`chat_service`/`diary_service`/`summary_service` 세 곳에서 이걸 통해
`client.chat.completions.create(...)`를 호출한다. 프로바이더를 바꾸고
싶으면 이 네 파일만 건드리면 된다 (`config.py`의 `OPENAI_API_KEY`/
`OPENAI_MODEL`도 함께).

---

## 프로젝트 구조

```
moongcare-server/
├── main.py                    # FastAPI 앱, lifespan에서 모델 로딩, 라우터 등록, CORS
├── config.py                  # pydantic-settings, .env 값 읽기
├── routers/                   # 엔드포인트 5개 (voice/chat/tts/session/diary)
├── services/
│   ├── stt_service.py         # SenseVoice 추론 + 태그 제거
│   ├── ser_service.py         # emotion2vec 추론 + dict 변환
│   ├── voice_service.py       # STT/SER/pitch 병렬 실행 (asyncio.gather)
│   ├── pitch_service.py       # pyworld로 피치(F0) 평균/표준편차 계산
│   ├── tts_service.py         # OpenAI gpt-4o-mini-tts 호출 + 감정→instruction 매핑
│   ├── openai_client.py       # OpenAI 클라이언트 싱글톤
│   ├── chat_service.py        # 대화 응답 생성 (+ 무음 가드)
│   ├── diary_service.py       # 1인칭 일기 생성
│   ├── summary_service.py     # 일기 한줄요약
│   └── emotion_session.py     # 세션 메모리 CRUD, 감정 누적/평균
├── models/                    # pydantic 요청/응답 스키마
├── database/                  # SQLAlchemy 연결 + Diary 테이블
├── utils/
│   ├── audio_converter.py     # ffmpeg로 webm→wav 변환
│   └── text_parser.py         # SenseVoice 태그 제거
├── tests/                     # pytest, 각 모듈 단위 테스트
├── scripts/
│   ├── manual_e2e_check.md    # curl로 전체 플로우 수동 확인하는 체크리스트
│   └── manual_test.html       # 브라우저에서 직접 녹음→대화→TTS 테스트하는 페이지
└── CosyVoice/                 # TTS를 OpenAI로 옮기며 더는 안 씀 (gitignore됨, 안 받아도 됨)
```

---

## 시작하기 (포크 후 셋업)

### 0. 사전 준비물

- Python 3.10
- NVIDIA GPU + CUDA (torch cu121 기준, 8GB VRAM 이상 권장) — STT/SER용.
  GPU 없으면 `main.py`의 `device="cuda:0"`를 `"cpu"`로 바꿔야 하는데
  그러면 위에 적은 것처럼 응답이 매우 느려짐. (TTS는 OpenAI API 호출이라
  GPU 불필요)
- ffmpeg (PATH에 등록돼 있어야 함 — 없으면 서버가 기동 시점에 fail-fast)
- 로컬 MySQL 인스턴스
- OpenAI API 키 (LLM 대화/일기 생성 + TTS 전부 이걸로 호출)

### 1. 가상환경 & 의존성

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```

torch/torchaudio는 cu121 빌드가 필요하면 별도로:
```powershell
.venv\Scripts\pip install torch==2.3.1 torchaudio==2.3.1 --index-url https://download.pytorch.org/whl/cu121
```

`requirements.txt`에는 STT/SER(funasr) 구동에 쓰는 torch 계열 패키지가
포함돼 있다. TTS는 이제 OpenAI API 호출이라 별도 모델/서브모듈 설치가
필요 없다 — CosyVoice 코드를 따로 클론하는 단계는 더 이상 없음.

### 2. `.env` 설정

`.env.example`을 `.env`로 복사하고 값 채우기:
```
OPENAI_API_KEY=sk-...        # 본인 키 (LLM 대화/일기 생성 + TTS 전부 이걸로 호출)
OPENAI_MODEL=gpt-4o-mini
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=...           # 본인 로컬 MySQL 비번
MYSQL_DB=moongcare
STT_MODEL_DIR=iic/SenseVoiceSmall
SER_MODEL_DIR=iic/emotion2vec_plus_large
```

STT/SER는 이 ID 그대로 두면 funasr가 첫 실행 때 ModelScope에서 자동
다운로드한다 — 별도 작업 불필요. TTS는 로컬 가중치 자체가 없음
(`config.py`의 `TTS_DEFAULT_VOICE`/`TTS_ALLOWED_VOICES`는 기본값이
있어서 `.env`에 안 적어도 됨, 필요할 때만 오버라이드).

> **디스크 공간 팁**: STT/SER 가중치 캐시 경로가 기본
> `C:\Users\<user>\.cache\modelscope`라 C드라이브가 작으면 꽉 찰 수
> 있음. 환경변수 `MODELSCOPE_CACHE`를 다른 드라이브 경로로 설정해두면
> 그쪽으로 받는다. (이미 열려있는 터미널은 이 환경변수를 못 받으니
> 설정 후 새 터미널에서 실행할 것.)

### 3. MySQL 준비

`.env`에 적은 `MYSQL_DB` 이름으로 데이터베이스만 미리 만들어두면 됨
(테이블은 서버가 시작할 때 `init_db()`가 자동 생성):
```sql
CREATE DATABASE moongcare;
```

### 4. 서버 실행

```powershell
.venv\Scripts\uvicorn main:app --host 0.0.0.0 --port 8000
```
또는 IDE에서 `main.py` 재생 버튼으로도 실행 가능 (`if __name__ ==
"__main__"` 진입점 있음).

첫 실행은 STT/SER 모델 다운로드 때문에 오래 걸림(TTS는 API 호출이라
다운로드 없음). 로그 마지막에 `Application startup complete.` /
`Uvicorn running on http://0.0.0.0:8000` 뜨면 정상.

`http://localhost:8000/health` 호출해서 `{"status":"ok"}` 뜨면 확인
끝.

### 5. 테스트

```powershell
.venv\Scripts\pytest tests/
```
전부 통과해야 정상 (모델 로딩 없이 fake로 돌아가서 빠름).

브라우저에서 실제 플로우 눈으로 확인하려면 `scripts/manual_test.html`을
로컬 웹서버로 띄워서 열면 됨 (마이크 권한은 `localhost`/`file://`처럼
secure context에서만 뜬다):
```powershell
cd scripts
python -m http.server 8081
```
→ `http://localhost:8081/manual_test.html`

curl 기반 체크리스트는 `scripts/manual_e2e_check.md` 참고.

---

## 이 프로젝트를 만든 방식 (Claude Code / Superpowers)

이 서버는 Claude Code + `superpowers` 플러그인 스킬 세트로 개발했다.
과정을 그대로 남겨두면 나중에 비슷한 작업 할 때 참고가 될 것 같아 정리함.

### 1단계 — 설계 (별도 세션)

코드를 짜기 전에 **superpowers:brainstorming** → **superpowers:writing-plans**
스킬로 먼저 설계부터 했다. 결과물이 저장소에 그대로 남아있음:

- `docs/superpowers/specs/2026-07-18-moongcare-server-design.md`
  — 요구사항을 정리한 설계 스펙 (API 응답 형태, 세션 상태 관리 방식,
  동시성 처리, 에러 처리 원칙 등을 코드 짜기 전에 문서로 먼저 확정)
- `docs/superpowers/plans/2026-07-18-moongcare-server-implementation.md`
  — 위 스펙을 20개 태스크로 쪼갠 구현 계획. 태스크마다 "실패하는 테스트
  작성 → 구현 → 테스트 통과 확인 → 커밋" 순서가 미리 못박혀 있음(TDD).

이렇게 설계를 먼저 문서로 굳혀두면, 실제 구현 단계에서 "이걸 왜
이렇게 만들었더라"를 다시 고민할 필요 없이 계획대로 순서대로 짜면 됨.

### 2단계 — 구현 (이 세션)

Task 9부터 이어서 진행하면서 **superpowers:executing-plans**와
**superpowers:subagent-driven-development** 스킬을 로드해서 검토했다.
다만 subagent-driven-development는 태스크마다 별도 서브에이전트를
띄워 병렬로 구현시키는 방식인데, 이 프로젝트는 태스크끼리 서로
import하는 구조라(예: `routers/*.py`가 `services/*.py`를, 그게 다시
`emotion_session.py`를 참조) 병렬로 나눠서 시키기엔 결합도가 너무
높다고 판단해서 — 서브에이전트 없이 계획서에 적힌 순서 그대로 한
태스크씩 직접 TDD로 구현했다 (테스트 작성 → 실행해서 실패 확인 →
구현 → 통과 확인 → 그 태스크만 커밋, 다음 태스크로).

각 태스크가 끝날 때마다 커밋을 나눴기 때문에 git 로그를 보면
Task 1~20이 거의 그대로 커밋 단위로 남아있다 (`feat: add SenseVoice
STT wrapper`, `feat: add voice/analyze router` 등).

### 3단계 — 기능 추가 (피치 분석, 같은 세션 안에서 풀 사이클로 진행)

Task 1~20이 끝난 뒤 "감정 신뢰도 보조지표로 피치/떨림 수치를 추가하고
싶다"는 요청이 들어왔을 때는, 태스크 이어서 하기가 아니라 **완전히
새로운 기능이라 브레인스토밍부터 다시 시작**했다:

1. **superpowers:brainstorming** — 한 번에 하나씩 질문하며 범위를 좁힘
   ("떨림 수치를 API에 그냥 노출만 할 건지, 서버 판단 로직에 반영할
   건지" 등). 합의된 설계를 `docs/superpowers/specs/2026-07-19-pitch-analysis-design.md`에 문서화.
2. **superpowers:writing-plans** — 위 스펙을 5개 태스크(TDD 단계 포함)로
   쪼갠 계획을 `docs/superpowers/plans/2026-07-19-pitch-analysis-implementation.md`에 작성. 이때 계획에 적을 기대값(사인파 220Hz 입력 시 피치 평균이
   실제로 얼마나 나오는지)을 미리 스크립트로 돌려서 검증한 뒤 계획에
   반영함 — 계획 문서에 근거 없는 숫자를 적지 않기 위함.
3. **superpowers:executing-plans** — 계획대로 태스크 5개를 순서대로
   TDD로 구현.

이 사이클(브레인스토밍 → 계획 → 실행)이 새 기능을 추가할 때의 기본
패턴이고, Task 1~20처럼 "이미 계획이 있는 작업 이어하기"와는 시작점이
다르다는 걸 구분해두면 됨.

### 그 외 사용한 스킬

- **claude-api**: OpenAI → Claude API로 LLM 프로바이더를 바꿔볼 때
  로드함. 최신 모델 ID(`claude-opus-4-8` 등), Anthropic SDK 사용법
  (`client.messages.create` — OpenAI의 `chat.completions.create`와
  달리 system 프롬프트가 별도 파라미터로 빠짐), 마이그레이션 체크리스트를
  참고해서 `services/chat_service.py` 등을 고쳤다. (이후 크레딧 문제로
  다시 OpenAI로 되돌림 — 위 "LLM 프로바이더는 OpenAI" 항목 참고.)
- **artifact-design**: 마이크로 음성을 녹음해서 다운로드하는 테스트
  페이지를 Claude Artifact로 처음 만들 때 로드함. 다만 Artifact가
  샌드박스 iframe이라 마이크 권한이 막혀서, 실제로는 로컬 `python -m
  http.server`로 띄우는 `scripts/manual_test.html` 쪽으로 옮겨감 —
  Artifact 버전은 디자인 참고용으로만 남음.

### 왜 이렇게 기록해두나

Claude한테 다시 이 프로젝트를 맡기거나 팀원이 비슷한 방식으로 다른
기능을 추가하고 싶을 때, "설계 문서 먼저 → 태스크 쪼개기 → 태스크당
TDD로 커밋" 이 순서를 그대로 재사용할 수 있게 하려고 남겨둠. 실제
설계 스펙/계획 문서가 `docs/superpowers/` 밑에 그대로 있으니 필요하면
열어보면 됨.

---

## 알려진 제한사항

- **TTS 목소리**: '뭉이' 전용 커스텀 목소리(clone)가 아니라 OpenAI
  preset 목소리(`TTS_ALLOWED_VOICES`) 중 클라이언트가 고른 것을 씀 —
  캐릭터 전용 목소리가 필요하면 별도 TTS 프로바이더/파인튜닝 검토 필요.
- **STT 정확도**: 짧은 발화에서 SenseVoice가 가끔 다르게 알아듣는
  경우가 있음 — 모델 자체 한계.
- **세션 휘발성**: 서버 재시작하면 진행 중이던 세션(대화 기록)은 전부
  날아감. 데모 환경 전제라 의도된 동작.
