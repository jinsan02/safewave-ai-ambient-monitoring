# SafeWave-AI

WiFi CSI·음향 등 여러 신호를 모아 독거인 안전 경보로 연결하는 엣지 시스템입니다.

## 1. 팀 소개

SafeWave 캡스톤 팀

| [노진산](https://github.com/jinsan02) | [김태연](https://github.com/composedly13) | [소민섭](https://github.com/sominseob) | [이대경](https://github.com/Ldg48) |
|---|---|---|---|
| M5 판단·모델 통합 | M1·M2 센싱 모델 | M3 환경음 통합 | M4 음성 인식 |

## 2. 프로젝트 개요

센서별 모델은 서로 다른 주기로 결과를 냅니다.  
경보를 만들려면 전문가 모델의 결과를 한곳에서 읽을 수 있어야 합니다.  
팀은 센싱·추론·알림을 분리하고 메시지로 연결했습니다.

**목표** 각 전문가 결과를 함께 판단하고 경보를 전달하는 경로를 확인합니다.

## 3. 기술 스택

<img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Python-Dark.svg" height="28" alt=""> **Python** <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Redis-Dark.svg" height="28" alt=""> **Redis** <img src="https://cdn.simpleicons.org/mqtt" height="28" alt=""> **MQTT** <img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/Docker.svg" height="28" alt=""> **Docker**

## 4. WBS

| 작업 | 산출물 |
|---|---|
| 센싱·추론 통합 | [ai/main.py](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/93ba1c93bf9a2528a51bd1bb067fa6ce628a7d3a/ai/main.py) |
| 위험 신호 결합 | [ai/logic/emergency_score.py](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/93ba1c93bf9a2528a51bd1bb067fa6ce628a7d3a/ai/logic/emergency_score.py) |
| 알림 전달 | [api/notifier.py](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/93ba1c93bf9a2528a51bd1bb067fa6ce628a7d3a/api/notifier.py) |

## 5. 요구사항 명세

개인 M5 기여와 팀의 센싱·모델 결과를 구분하고 구현 기준 브랜치를 표시합니다.

[#5 모델 브랜치 develop 통합 이력 정리 및 M3 INT8 RPi5 검증](https://github.com/jinsan02/safewave-ai-ambient-monitoring/issues/5)

## 6. 데이터 구조

```mermaid
flowchart LR
    N0["전문가별 최신 결과"] --> N1["Redis 키와 스트림"] --> N2["판단·알림 소비자"]
```

[Wiki · 데이터 구조](https://github.com/jinsan02/safewave-ai-ambient-monitoring/wiki/Portfolio-Guide#데이터-구조)

## 7. 주요 프로시저

![시스템 구성](docs/img/architecture-readme.png)

[Wiki · 기능 하나의 데이터 흐름](https://github.com/jinsan02/safewave-ai-ambient-monitoring/wiki/Portfolio-Guide#데이터-흐름)

## 8. 수행 결과

팀이 개발한 센싱·추론·알림 프로토타입입니다. 최신 통합 코드와 검증표는 develop에서 확인합니다. 실거주 환경에서의 낙상 정확도는 확인하지 않았습니다.

![전문가 출력 이후 경보가 전달되는 위치를 보여 줍니다.](docs/img/alert_flow-readme.png)

전문가 출력 이후 경보가 전달되는 위치를 보여 줍니다.

[develop 검증표](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/develop/docs/validation_status.md) · [팀 기여 기록](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/develop/CONTRIBUTIONS.md) · [기존 상세 문서](https://github.com/jinsan02/safewave-ai-ambient-monitoring/blob/93ba1c93bf9a2528a51bd1bb067fa6ce628a7d3a/README.md)

## 9. 회고

팀의 센서 모델을 연결하면서 어려웠던 점은 WiFi와 음향 모델의 결과가 서로 다른 시점에 도착한다는 것이었습니다.  
제가 맡은 M5에서는 각 모델의 최신 결과를 읽는 단계와 위험도를 판단해 경보를 넘기는 단계를 나눴습니다.  
덕분에 테스트할 때도 어떤 신호가 들어왔는지와 그 신호로 어떤 경보를 냈는지를 따로 살필 수 있었습니다.
