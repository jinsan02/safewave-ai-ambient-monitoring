# SafeWave-AI

WiFi CSI와 마이크 음향을 Raspberry Pi 5 한 대에서 함께 판단해 독거인 위험 상황을 보호자에게 알리는 엣지 시스템입니다. 의료기기가 아니라 시스템 프로토타입이며, 실거주 환경의 낙상 감지율은 검증하지 않았습니다.

[검증 현황](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/docs/validation_status.md) · [팀 기여 기록](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/CONTRIBUTIONS.md) · [develop 상세 README](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/develop/README.md)

## 1. 팀 소개

SafeWave 캡스톤 팀(4명)

| [노진산](https://github.com/jinsan02) | [김태연](https://github.com/composedly13) | [소민섭](https://github.com/sominseob) | [이대경](https://github.com/Ldg48) |
|---|---|---|---|
| 시스템 통합·M5 판단·경보 흐름 | M1 낙상(N_pose 보드 추론)·M2 | M3 환경음 | M4 한국어 음성 인식 |

노진산이 맡은 범위는 Compose 스택, Redis·MQTT·API 연동, M1~M5 오케스트레이션, Qwen 백엔드와 규칙 게이트, 경보(Phase 2) 흐름, RPi5 스레드 조정, 테스트와 검증 기록입니다. 센싱 모델(M1·M3·M4)의 학습과 정확도는 각 담당 팀원의 결과이며, 이 저장소는 그 모델을 받아 연결한 부분입니다. 범위는 [CONTRIBUTIONS.md](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/CONTRIBUTIONS.md)를 따릅니다.

## 2. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 문제 | 혼자 사는 사람이 넘어지거나 도움을 청해도 바로 알 사람이 없습니다. 카메라는 사생활 부담이 큽니다 |
| 접근 | 카메라 대신 WiFi CSI(낙상)와 마이크(환경음·음성)를 쓰고, 센서별 모델 결과를 한곳에 모아 경보를 냅니다 |
| 제약 | Raspberry Pi 5(8GB) 한 대에서 모든 모델을 돌리고, 운영 데이터는 디스크에 남기지 않습니다(Redis 메모리, 최대 1시간) |
| 목표 | 센서마다 주기가 다른 결과를 함께 판단하고, 보호자 휴대폰까지 경보를 보내는 경로를 RPi5에서 측정합니다 |

## 3. 기술 스택

| 영역 | 기술 | 쓰임 |
|---|---|---|
| 하드웨어 | ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi_5_8GB-A22846?style=flat-square&logo=raspberrypi&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white) | 허브 1대, CSI 보드 최대 5대 |
| 메시지 | ![Redis](https://img.shields.io/badge/Redis_Streams-DC382D?style=flat-square&logo=redis&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT_Mosquitto-660066?style=flat-square&logo=mqtt&logoColor=white) | 서비스 간 데이터는 Redis, Home Assistant 연동만 MQTT |
| 추론 | ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![llama.cpp](https://img.shields.io/badge/llama.cpp_GGUF-555555?style=flat-square) | M1~M4는 ONNX Runtime, M5(Qwen2.5-1.5B)는 llama.cpp |
| 서비스 | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white) | 센싱·추론·API·브로커 등 9개 컨테이너, 서로 import하지 않음 |
| 알림 | ![Firebase](https://img.shields.io/badge/FCM-FFCA28?style=flat-square&logo=firebase&logoColor=black) ![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white) | 보호자 휴대폰 푸시, 선택 대시보드 |

## 4. WBS

develop 기준 커밋 112개(2026-05~11)입니다. 버전별 변경은 [develop README 변경 이력](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/develop/README.md#변경-이력)에 있습니다.

| 기간 | 단계 | 주요 작업 | 산출물 |
|---|---|---|---|
| 05 | 스택 구성 | Compose 스택, Redis 스트림 3개, M1~M5 연결, MQTT·오디오 수집(v0.0.1~0.0.3) | [docker-compose.yml](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/docker-compose.yml) |
| 06~08 | 판단·경보 | 규칙 게이트 분리, AI 서비스를 전문가 모델과 M5로 분리, 보호자 음성 확인 흐름(v0.1.x), M5를 Qwen2.5-1.5B GGUF로 전환(v0.2.0) | [ai/logic/emergency_score.py](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/ai/logic/emergency_score.py) · [api/main.py](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/api/main.py) |
| 09 | 팀 모델 병합 | M3·M4 팀 모델을 하나씩 병합하며 RPi5 측정(v0.3.0), M5 판정표 하한 도입 | [ai/logic/risk_policy.py](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/ai/logic/risk_policy.py) |
| 10 | 보드 추론·검증 | N_pose 보드 추론 연동, 3환경 검증, 긴급 음성 경보 지연 수정, 같은 입력 재생 비교(v0.4.0) | [docs/validation_status.md](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/docs/validation_status.md) |
| 11 | 정리 | M3 INT8 기본 모델 전환, 입력 기록·재생 도구 | [scripts/](https://github.com/jinsan02/safewave-ai-ambient-monitoring/tree/e3750cd/scripts) |

## 5. 요구사항 명세

| ID | 요구사항 | 구현 | 확인 범위 |
|---|---|---|---|
| R1 | 운영 데이터는 디스크에 쓰지 않고 1시간만 보관 | 모든 Redis 키에 TTL ≤ 3600초 또는 스트림 길이 제한, AOF·RDB 끔 | 설정·코드 |
| R2 | 센서마다 다른 주기의 결과를 한 판단에 모음 | 전문가별 최신값 키 + 오디오 결과 캐시를 CSI 루프에서 병합 | 주입·재생 시험 |
| R3 | 확실한 위험은 LLM을 기다리지 않음 | 낙상 확정·긴급 음성은 규칙 경보로 바로 critical | 경계값 시험 18/18 |
| R4 | LLM이 위험을 낮춰 판정하지 않음 | 판정표 하한: 게이트 0.6 이상이면 최소 warning | 합성 30건 과소 판정 0건 |
| R5 | 경보는 음성 확인보다 먼저 보호자에게 전달 | critical이면 FCM을 먼저 보내고 음성 확인은 그 뒤 | RPi5 기기 1대 |
| R6 | 재시작해도 경보를 잃거나 두 번 보내지 않음 | 최근 30초 경보 다시 읽기 + 기기별 중복 방지 키 | 코드·단위 테스트 |

[#5 모델 브랜치 develop 통합 이력 정리 및 M3 INT8 RPi5 검증](https://github.com/jinsan02/safewave-ai-ambient-monitoring/issues/5)

## 6. 데이터 구조

센서 데이터는 UDP로 받아 Redis에 넣습니다. 서비스는 서로를 직접 부르지 않고 Redis 키만 읽고 씁니다. MQTT는 판단 결과를 Home Assistant로 내보내고 피드백을 받는 데만 씁니다.

| 키 | 형태 | 쓰는 곳 → 읽는 곳 | 보관 |
|---|---|---|---|
| `csi:raw` | Stream | sensing → ai-experts | 최근 36,000건 |
| `m1:score` | Stream | sensing(보드 추론 결과) → ai-experts | 18,000건, 1시간 |
| `audio:events` → `audio:result` | Stream | audio-sensing → 오디오 워커(M4→M3) → CSI 루프 | 120건 / 600건 |
| `ai:mN:latest` | String(JSON) | 전문가별 최신 결과 | 1시간 |
| `ai:result` | Stream | ai-experts → ai-qwen·API·대시보드 | 18,000건 |
| `agg:minute:*` | Hash | 분 단위 집계 → M5 프롬프트의 1시간 추세 | 1시간 |
| `ai:emergency` | Stream | 규칙 경보·M5 → API 경보 워커 | 3,600건 |
| `notify:sent:*`, `alert:ack:*` | String | 기기별 중복 방지, 보호자 확인 | 1시간 |

## 7. 주요 프로시저

<p align="center"><img src="https://raw.githubusercontent.com/jinsan02/safewave-ai-ambient-monitoring/e3750cd/docs/img/architecture.svg" alt="ESP32-S3·마이크 → sensing → Redis Streams → ai-experts(M1~M4)·ai-qwen(M5) → API 경보 워커 → FCM·TTS, MQTT → Home Assistant" width="100%"></p>

**M5 판단.** 규칙 게이트가 M1·M3·M4 점수를 50:25:25로 합쳐 0.6 이상일 때만 Qwen2.5-1.5B(GGUF Q5_K_M)를 부릅니다. 프롬프트에는 현재 상태 한 줄과 `agg:minute`에서 만든 1시간 추세 요약이 들어갑니다. 모델이 낸 JSON 등급은 판정표 하한보다 낮으면 하한으로 올립니다. 1.5B 모델이 판정표를 일관되게 지키지 못해, LLM이 경보를 낮추지 못하게 하는 쪽을 택했습니다.

<p align="center"><img src="https://raw.githubusercontent.com/jinsan02/safewave-ai-ambient-monitoring/e3750cd/docs/img/m5_flow.svg" alt="게이트 0.6 이상 → 프롬프트 → Qwen2.5-1.5B Q5_K_M → 판정표 하한 → ai:emergency, 확정 규칙 경보는 M5 없이 critical" width="100%"></p>

**경보 흐름.** `ai:emergency`에 critical이 들어오면 API가 같은 노드의 중복 경보를 90초 동안 막고 FCM을 먼저 보냅니다. 음성 확인을 켜면 TTS로 "괜찮으세요?"를 묻고 15초 동안 M4 응답을 기다려, 괜찮다는 답이면 별도 후속 알림을 보냅니다. 보호자가 앱에서 확인하면 다른 기기에도 확인 푸시가 갑니다.

<p align="center"><img src="https://raw.githubusercontent.com/jinsan02/safewave-ai-ambient-monitoring/e3750cd/docs/img/alert_flow.svg" alt="ai:emergency critical → 90초 락 → FCM 즉시 발송 → 음성 확인 → 응답 15초 대기 → 후속 알림" width="100%"></p>

## 8. 수행 결과

모두 RPi5에서 잰 값이지만 원시 로그는 저장소 밖에 있고 요약만 [검증 현황](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/e3750cd/docs/validation_status.md)에 있습니다. 노트북 GPU 수치는 넣지 않았습니다.

| 항목 | 결과 | 조건 |
|---|---|---|
| M5 판정 (10-05) | 합성 30건 중 정확 일치 16건, 위험 과소 0건, 추론 p50 10.8초 | 합성 사례·판정표 라벨. 과소 0건은 판정표 하한 규칙 때문이며 모델 정확도가 아닙니다 |
| 긴급 음성 → FCM 발송 시도 (10-05) | 16.9초 → 5.5초 | 기기 1대·문장 1개 주입. 발송 시각은 중복 방지 키 기록 시각이고 휴대폰 도착 시각이 아닙니다 |
| 경계값 시험 | 18/18 | 규칙 로직만 |
| 같은 입력 재생 (10-13) | 소리 이벤트 54%만 처리, 이벤트→결과 p50 62.3초, 긴급 문장 4건 중 1건 | 노트북에서 녹화한 4분 47초 입력을 RPi5에 재생. CPU 평균 77%, 메모리 최고 7.3GB/7.9GB |

10-05의 5.5초는 문장 하나를 넣었을 때이고, 소리가 계속 들어오는 재생에서는 RPi5가 오디오 처리를 따라가지 못했습니다. RPi5에서의 실시간 운용은 아직 입증되지 않았습니다. 재생 구간에서는 M1 보드 투표(5대 중 3대)가 성립하지 않아 낙상 감지도 확인하지 못했습니다.

<p align="center"><img src="https://raw.githubusercontent.com/jinsan02/safewave-ai-ambient-monitoring/e3750cd/docs/img/m5_profiles.svg" alt="M5 프롬프트 프로필 비교: 노트북 평가에서 판정표 준수율과 지연" width="100%"></p>

위 그림은 노트북에서 잰 프롬프트 프로필 비교이며 RPi5 결과가 아닙니다. 짧은 rpi5 프로필(약 740토큰)을 기본으로 둔 이유를 보여 줍니다.

**검증하지 않은 것** 실거주 환경의 낙상 감지율·오경보율, 실제 방의 음성 인식 오류율, RPi5에서의 휴대폰 도착·음성 확인, 장시간 안정성. M2(생체신호)는 팀 결정으로 폐기해 기본 꺼짐입니다.

## 9. 회고

센서 모델들은 서로 다른 시점에 결과를 내서, 처음에는 한 판단에 무엇이 들어갔는지 추적하기 어려웠습니다.  
그래서 확실한 위험은 규칙으로 바로 경보하고, 애매한 구간만 LLM에 맡기되 LLM이 등급을 낮추지 못하게 했습니다.  
문장 하나로 잰 5.5초가 연속 입력에서는 62초가 된 것을 보고, 단발 측정과 연속 부하 측정을 따로 기록하게 됐습니다.

---

<details>
<summary><b>브랜치 · 실행</b></summary>

최신 코드는 `develop` 브랜치에 있습니다. 실행 방법(`.env`, 모델 준비, 더미 데이터 주입)은 [develop README의 실행 절](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/develop/README.md#실행)을 따릅니다. 모델 파일(`volumes/models/`)은 저장소에 포함되지 않습니다.

연구 성과: 「WiFi CSI와 음향 데이터의 다중 모달 융합을 통한 독거노인 낙상 감지 시스템 설계 방향 고찰」, 2026 한국디지털콘텐츠학회 하계종합학술대회 대학생 논문경진대회 동상(2026-07-03, 팀 연구 성과). 모델 정확도나 임상 안전성 검증을 뜻하지 않습니다.
</details>
