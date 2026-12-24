# TurtleBot Fleet Ops

[![ROS 2 CI](https://github.com/spongebobDG/turtlebot-fleet-ops/actions/workflows/ros2-ci.yml/badge.svg)](https://github.com/spongebobDG/turtlebot-fleet-ops/actions/workflows/ros2-ci.yml)

TurtleBot3를 웹 화면에서 보고 움직이는 관제 시스템입니다. 지도 작성, 목적지 이동, 순찰, 비상정지, 로그 진단까지 실제 로봇에서 동작을 확인했습니다.

> A web-based operations system for a real TurtleBot3: mapping, navigation, patrol, fail-safe stop, and log diagnostics on ROS 2 Humble.

![지도에서 목적지를 지정하면 로봇이 이동하는 장면](screenshot/demo-goal.gif)

지도에서 목적지를 지정해 이동하는 장면이며 4배속입니다.

| 구분 | 내용 |
|---|---|
| 기간 | 2026.07.13–2026.07.24 |
| 구성 | 개인 프로젝트, 대구가톨릭대학교 인공지능 부트캠프 PBL |
| 수상 | 우수상 (2026.08.27) |
| 로봇 | TurtleBot3 Burger, Raspberry Pi 4, OpenCR, LDS-02 |
| 기술 | ROS 2 Humble, Nav2, SLAM Toolbox, C++, Python, FastAPI, Zenoh |

## 결과

| 항목 | 측정값 |
|---|---|
| 통신이 끊겼을 때 | **0.301–0.305초** 안에 정지, 자동으로 다시 움직이지 않음 |
| 연속 순찰 | **600초, 11바퀴**, 오류 0건 |
| 순찰 중 부하 | CPU 66.1–73.6%, 메모리 27.1–27.3% |

모든 수치는 실제 로봇 한 대(`tb1`)에서 측정했습니다.

## 직접 해결한 문제

### LiDAR 데이터가 들어오지 않음

`/scan` 토픽은 있는데 데이터가 없었습니다. ROS 설정을 바꾸는 대신 토픽, 프로세스, 포트, 원시 UART, 배선 순서로 9단계를 확인했고, 센서의 TX 선이 커넥터에서 빠진 것을 찾았습니다. Raspberry Pi의 GPIO15 핀으로 우회해 5초 동안 44,105바이트를 받아 복구했습니다. [전체 과정](docs/case-studies/lds02-scan-data-recovery.md)

### 화면의 앞과 로봇의 앞이 반대

지도와 센서의 일치 점수는 높은데 로봇이 화면과 반대로 움직였습니다. LiDAR의 0도 방향이 차체 앞과 180도 어긋난 것이 원인이었습니다. 주행용 데이터와 화면 표시에 같은 보정을 넣고, 전진 시험에서 지도 이동량 0.0349m와 바퀴 이동량 0.0422m의 방향이 같은 것을 확인했습니다. [개발 기록](docs/PROJECT_LOG.md)

### 비상정지를 풀자마자 다시 움직일 위험

정지를 해제해도 조종 입력이 한 번 0으로 돌아와야만 다시 움직이도록 했습니다. [설계 과정](docs/case-studies/safety-watchdog-neutral-rearm.md)

## 웹 관제 화면

![웹 관제 화면](<screenshot/웹관제 화면.png>)

- 지도에서 목적지, 순찰 경로, 가상 벽, 금지 구역, 충전 위치를 지정합니다.
- 금지 구역은 목적지, 순찰, 키보드 조종에 똑같이 적용되고 서버에서 한 번 더 확인합니다.
- 로그 이상은 규칙과 통계 모델이 판정합니다. 로컬 AI(Qwen3)는 원인 설명만 하고 로봇을 제어하지 않습니다.

## 시연 영상

| 순서 | 영상 | 길이 | 확인할 수 있는 내용 |
|---:|---|---:|---|
| 1 | [새 지도 그리기](screenshot/새맵그리기.mp4) | 1:37 | 웹 관제의 수동 조종과 실시간 SLAM 지도 생성 흐름 |
| 2 | [위치 초기화와 Goal 이동](screenshot/위치초기화goal이동.mp4) | 0:57 | 생성한 지도에서 초기 위치를 설정하고 목적지를 전송하는 흐름 |
| 3 | [비상정지](screenshot/비상정지.mp4) | 0:16 | 주행 중 웹 비상정지 조작과 로봇 정지 |
| 4 | [로컬 AI 로그 분석](screenshot/로컬ai로그분석.mp4) | 0:24 | ROS 2 사건을 선택해 로컬 AI의 근거 기반 진단 보고서를 확인하는 흐름 |

## 시스템 구조

```text
LDS-02 ── UART ──> Raspberry Pi ── ld08_driver ──> /scan
OpenCR ── USB ───> Raspberry Pi ── turtlebot3_node ──> /odom, /battery_state
                                      │
                                      └── ROS 2 DDS, domain 42
                                               │
                         robot_agent ──> /fleet/robot_status
                                               │
                                      TB1 Zenoh bridge
                                               │ TCP 7447
                                      WSL Zenoh bridge
                                               │ loopback DDS
                                      Fleet Gateway ──> Web Dashboard
                                               │ action + lease
                                      navigation_agent
                                               │
                     Nav2 ──> motion_arbiter ──> watchdog policy
                                                        │
                                              C++ watchdog guard ──> /cmd_vel

TB1 /rosout ── /fleet/rosout relay ── Zenoh ──> log collector ──> model registry
                                           │
                                           └── inference status ──> Gateway/Web
```

속도 명령(`/cmd_vel`)은 C++ 안전 노드 하나만 로봇에 보냅니다. 웹, 순찰, 자율주행 명령은 모두 이 노드를 거칩니다.

## 실행

관제 PC를 한 번 구성한 뒤 PowerShell에서 실행합니다.

```powershell
powershell -ExecutionPolicy Bypass -File `
  .\scripts\control-pc\open_tb1_web_control.ps1
```

처음 구성하는 방법은 [웹 조종·순찰·매핑 운영 절차](docs/setup/tb1-web-patrol-mapping.md), 로봇 준비는 [bringup 절차](docs/setup/tb1-bringup.md)에 있습니다.

## 한계

- 로봇 한 대로만 검증했습니다. 여러 대에 작업을 나누는 기능은 없습니다.
- 금지 구역은 웹 서버에서 막습니다. 로봇 쪽 Nav2에서도 막는 기능은 실제 로봇 확인이 남아 있습니다.
- LiDAR보다 낮은 장애물은 감지하지 못합니다.
- DYNAMIXEL은 OpenCR을 통해 사용했으며 SDK로 직접 제어하지는 않았습니다.

## 문서

- [개발 기록: 단계별 상태, 전체 검증 수치, 문서 목록](docs/PROJECT_LOG.md)
- [SLAM Toolbox 가변 스캔 문제](docs/case-studies/slam-toolbox-variable-scan-normalization.md)
- [Zenoh 서비스 시간 초과 문제](docs/case-studies/zenoh-service-timeout-rmw-mismatch.md)
- [지도 공간 정책 설계](docs/design/semantic-map-zones.md)
- [프로젝트 결과 보고서 (PDF)](output/pdf/turtlebot_fleet_ops_project_report_ko.pdf)

---

전체 포트폴리오: [Robotics Software Portfolio](https://github.com/spongebobDG/robotics-software-portfolio)
