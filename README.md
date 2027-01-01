# BattleGroupVR2 한국어 패치

BattleGroupVR2(Steam · PCVR)의 비공식 한국어 패치입니다.

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 최신 버전 | **v.2.0.0** |
| 지원 게임 | Windows Steam / PCVR · 게임 빌드 27819163 (2027년 1월 1일 업데이트) 기준 |
| 설치 도구 | [ZECOLE VR 런처](https://github.com/zecole-vr/zecole-launcher) **1.1.13 이상** (Windows 10/11 64비트, WebView2, .NET Framework 4.8) |
| 제작 | 제콜 (ZECOLE) · [YouTube](https://www.youtube.com/@zecole) |

## 설치

**[ZECOLE_Launcher.exe 받기](https://github.com/zecole-vr/zecole-launcher/releases/latest/download/ZECOLE_Launcher.exe)** · 설치 없이 바로 실행 · 설치·업데이트·원본 복구를 모두 런처에서 합니다.

1. 게임을 종료합니다.
2. 런처를 실행하고 왼쪽 목록에서 **BattleGroupVR2**를 고릅니다.
3. **한글패치 설치**를 누르고 관리자 권한 요청에 **예**를 선택합니다.
4. 완료 메시지가 나오면 게임을 실행합니다.

### 알아 둘 점

- **게임이 업데이트돼도 기존 번역이 남습니다.** 게임 파일을 바꾸지 않고, 게임을 켤 때 번역을 입힙니다.
- 게임 업데이트로 바뀌거나 새로 생긴 문구는 새 한글패치가 나올 때까지 영어로 나올 수 있습니다.
- 이전 버전(v.1.4.1 이하)을 쓰고 있었다면 **한글패치 업데이트**를 누르세요. 게임 파일을 원본으로 되돌린 뒤 새 방식으로 바꿉니다.
- "다른 모드가 쓰는 시작 파일이 있습니다"라고 나오면 그 모드를 제거한 뒤 다시 설치하세요.

## 복구

1. 게임을 종료합니다.
2. 런처의 BattleGroupVR2 화면에서 **원본 복구**를 누릅니다.
3. 완료 메시지가 나오면 게임을 실행합니다.

- 추가한 번역 파일만 빼며, 세이브와 설정은 그대로입니다.
- 이전 버전이 만든 `BattleGroupVR2_Data/KoreanPatchBackup-v…` 폴더는 지우지 않습니다. 새 방식으로 바꾼 뒤에는 쓰이지 않습니다.
- 복구에 실패하면 **Steam 라이브러리 → 게임 속성 → 설치된 파일 → 게임 파일 무결성 검사**로 게임 파일을 되돌리세요.

## 포함된 외부 구성 요소

- [UnityDoorstop](https://github.com/NeighTools/UnityDoorstop) 4.6.0 · GNU LGPL 2.1 · 수정하지 않은 원본
- [Mono.Cecil](https://github.com/jbevain/cecil) · MIT · 일부 기능을 뺀 수정본
- 라이선스 원문은 설치 후 게임 폴더의 `ZecoleKorean/licenses`에 있습니다.
