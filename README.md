# CatchMole

Python과 Pygame으로 만든 두더지 잡기 게임 프로젝트입니다. 단일 플레이어(P1)와 2인 대전(P2) 버전이 있으며, 두더지·황금 두더지·폭탄·해커 등의 오브젝트를 이용한 점수 경쟁을 구현합니다.

## 빠른 시작

요구 환경과 상세 실행 방법은 [개발 가이드](docs/DEVELOPMENT_GUIDE.md)를 참고하세요.

```bash
git clone https://github.com/TakSung/CatchMole.git
cd CatchMole
python -m venv .venv
# macOS / Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# 저장소 루트에서 실행
python Game/Catch_Mole_P1.py
# 또는
python Game/Catch_Mole_P2.py
```

## 게임 모드

### P1: 싱글 플레이

- 목표 점수: 150점
- 방향키로 커서를 이동하고 Space 키로 공격합니다.
- 일반 두더지 +1, 해커 +5, 황금 두더지 +20, 폭탄 -3, 빨간 폭탄 -10점입니다.
- 해커 효과로 방향키가 일정 시간 반전되는 기능이 있습니다.

### P2: 2인 대전

- 각 플레이어가 150점에 도달하면 게임이 종료됩니다.
- P1 커서: WASD 이동, Space 공격
- P2 커서: 숫자 키패드 8/5/4/6 이동, Enter 공격
- 일반 두더지 +5, 황금 두더지 +60, 폭탄 -3, 빨간 폭탄 -20점입니다.

## 프로젝트 구조

- `Application/`: 플레이어 조작, 게임 매니저, 상태 효과 연결
- `Common/`: 게임 오브젝트와 플레이어 상태 정의
- `Domain/`: 보드, 커서, 오브젝트, 인터페이스
- `Game/`: P1/P2 실행 파일, 렌더링 보조 클래스, 실험 스크립트
- `Tests/`: unittest 테스트
- `docs/`: 설계 아이디어, 회의록, 개발 문서

## 문서

- [문서 목차](docs/README.md)
- [아키텍처 안내](docs/ARCHITECTURE.md)
- [개발 가이드 및 테스트](docs/DEVELOPMENT_GUIDE.md)
- [과거 기획·회의 기록](docs/HISTORY.md)
- [Game 실험 스크립트 안내](Game/README.md)

## 알려진 이슈와 주의사항

- 해커 효과가 이미 적용된 상태에서 다시 해커를 잡으면 상태 타이머가 겹쳐 예상보다 일찍 정상 상태로 돌아올 수 있습니다.
- 게임 스크립트는 이미지 파일을 상대 경로로 불러옵니다. 위 예시처럼 저장소 루트에서 실행하세요.
- P1/P2의 점수, 키 설정, 보드 크기와 게임 흐름은 서로 다릅니다.
- `Game/random_test*.py`와 `Game/test_gui/`는 실험용 코드이며, 메인 게임 실행 파일이나 자동 테스트와 구분합니다.

## 이미지 라이선스

기존 이미지 출처는 아래 원본 README 기록을 따릅니다.

| 이미지 | 출처 |
| --- | --- |
| hacker.png | [Flaticon](https://www.flaticon.com/kr/free-icon/hacker_4228171) |
| boomboom.png | [PNGTree](https://kor.pngtree.com/freepng/bomb-explosion_2503362.html) |

이미지별 사용 조건은 각 제공처의 현재 라이선스와 다운로드 당시 조건을 확인하세요.
