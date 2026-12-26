# Tests

이 디렉터리는 Python 표준 라이브러리 `unittest` 기반 테스트를 포함합니다.

## 개별 테스트 모듈 실행

저장소 루트에서 다음 명령을 실행합니다.

```bash
python -m unittest Tests.Domain.Entities.test_board
python -m unittest Tests.Domain.Entities.test_mole
python -m unittest Tests.Domain.Entities.TestMoleObserver
python -m unittest Tests.Application.GameManage.TestBoard
python -m unittest Tests.Application.GameManage.test_game_manager_p2
python -m unittest Tests.Application.GameManage.test_player_cursor_control
python -m unittest Tests.Application.StateFilter.TestBoard
python -m unittest Tests.Application.StateFilter.test_player_filter
python -m unittest Tests.Common.test_object_type
```

각 테스트 케이스나 클래스를 지정할 수도 있습니다.

```bash
python -m unittest package.module.TestClass
python -m unittest package.module.TestClass.test_method
```

## 참고

- 파일 이름이 `test_*.py`와 `Test*.py`로 혼재되어 있습니다. 기본 discovery 패턴이 대문자 `Test*.py` 파일을 모두 찾는다고 가정하지 말고, 위처럼 모듈을 명시해 실행하세요.
- Pygame 창이나 키 입력이 필요한 GUI 실험 스크립트는 이 디렉터리의 자동 단위 테스트와 별개입니다.
- 의존성 설치는 루트의 [requirements.txt](../requirements.txt)를 사용합니다.
