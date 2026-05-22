# Romo
서비스 개요

<br/>

## 기획 배경
### 기획 의도 및 기대효과
+ **배경**
  + ~~~
+ **목표**
  + ~~~
<br/>



## 🔎 Romo 기능 살펴보기

### 홈화면 진입 | 로그인 | 튜토리얼
![](파일경로.gif)
<br/>

### 정산하기
![](파일경로.gif)

<br/>

### 등등
![](파일경로.gif)
<br/>

### 등등
![](파일경로.gif)
<br/>


## 🏗 통합 서비스 아키텍처
Romo는 **계층형 서비스 아키텍처**를 기반으로 AI 음성 처리와 서비스 운영·배포 환경을 통합합니다.
![](../assets/Architecture.png)

## 📄 ERD


## 📂 파일 구성 가이드

각 레포지토리는 독립적인 기술 스택을 가지며, 역할에 따라 최적화되어 있습니다.

**아래는 예시로 각 팀별로 해당 내용 변경 부탁드립니다.**

| 모듈명 | 주요 기술 스택 | 핵심 역할 |
| :--- | :--- | :--- |
| **[Backend](https://github.com/zero-memo/romo/backend/tree/main/backend)** | 기술스택 | **서비스 코어**: ~~ |
| **[Frontend](https://github.com/BarmiSpeechLab/frontend)** | React, Vite, Axios | **인터랙티브 UI**: 오디오 전처리(WAV 변환), 실시간 화상 UI, 발음 시각화 |
| **[AI Gateway](https://github.com/BarmiSpeechLab/ai-gateway)** | Python, FastAPI, RabbitMQ | **AI 오케스트레이터**: 분석 파이프라인 제어, LLM 기반 데이터 합성 및 결과 취합, 결과 퍼블리싱 |
| **[AI Model](https://github.com/BarmiSpeechLab/ai)** | PyTorch, HuggingFace | **파인튜닝 모델**: Wav2Vec2 기반 음소 단위(Phoneme) 발음 오류 검사 모델 |
| **[Docs](https://github.com/BarmiSpeechLab/docs)** | Markdown, Notion | **문서화 허브**: 시스템 설계서, API 명세서, 팀 컨벤션 관리 |
| **[Infra](https://github.com/BarmiSpeechLab/infra)** | Docker, Nginx, RabbitMQ | **인프라 자동화**: 서비스 컨테이너화 및 리버스 프록시 설정, 작업 큐 관리 |

<br/>
<br/>
<br/>

## 🚀 서비스 핵심 가치


<br/>
<br/>
<br/>

## 📑 기술개발문서
- [문서]()


### Git 협업

## 💁‍♂️ 프로젝트 팀원
| **Frontend** | **Backend** | **Backend** | **AI** | **AI** | **Infra** |
|:---:|:---:|:---:|:---:|:---:|:---:|
| ![](https://github.com/Ayeong-99.png?width=120&height=120) | ![](https://github.com/bohuiKang.png??width=120&height=120) | ![](https://github.com/S2eok.png??width=120&height=120) | ![](https://github.com/dy2kim.png??width=120&height=120) | ![](https://github.com/iamp00r.png??width=120&height=120) | ![](https://github.com/Thedduro.png??width=120&height=120) |
| [변아영](https://github.com/Ayeong-99) | [강보희](https://github.com/bohuiKang) | [석주연](https://github.com/S2eok) | [김도연](https://github.com/dy2kim) | [하지연](https://github.com/iamp00r) | [임선우](https://github.com/Thedduro) |
