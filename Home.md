# 새벽 2시, 출근 첫날 서버가 털렸다 - ROOT DEFENSE

**[PC에서 바로 플레이](https://game.saaskr.com/games/%EC%83%88%EB%B2%BD-2%EC%8B%9C-%EC%B6%9C%EA%B7%BC-%EC%B2%AB%EB%82%A0-%EC%84%9C%EB%B2%84%EA%B0%80-%ED%84%B8%EB%A0%B8%EB%8B%A4-root-defense)** · 2026년 12월 18일 게임사스 공개

새벽 2시, 회사 서버에 로그인 실패 기록이 쏟아집니다. 비밀번호를 세 번 틀린 뒤 로그인에 성공한 사람도 있습니다. 직원의 실수일까요, 누군가 계정을 알아낸 걸까요?

Team PLJ가 만든 **턴제 보안 퍼즐**입니다. 신입 보안 담당자가 되어 가상의 회사에서 벌어지는 세 사건을 조사하고, 피해가 더 커지기 전에 조치한 뒤 사고 보고서를 제출합니다.

[게임 파일 다운로드](https://github.com/TeamPLJ/saaskr-game/blob/main/index.html) · [제작 과정](https://github.com/TeamPLJ/saaskr-game/wiki/%EC%A0%9C%EC%9E%91-%EA%B3%BC%EC%A0%95) · [시연과 개선](https://github.com/TeamPLJ/saaskr-game/wiki/%EC%8B%9C%EC%97%B0%EA%B3%BC-%EA%B0%9C%EC%84%A0) · [SAASKR 출품 기록](https://github.com/TeamPLJ/saaskr-game/wiki/%EC%B6%9C%ED%92%88-%EA%B8%B0%EB%A1%9D)

![스테이지 1의 로그인 경보, 목표 목록, 가이드와 터미널](https://raw.githubusercontent.com/wiki/TeamPLJ/saaskr-game/images/rd-1218-1.png)

*12월 18일 [구현본](https://github.com/TeamPLJ/saaskr-game/tree/d0b84ee3807ea116bfeef09d75efbb1a674177c7)의 첫 사건 화면. 왼쪽에서 목표를 확인하고, 가운데에서 자료를 읽고, 오른쪽 터미널에 명령어를 입력합니다.*

## 처음 플레이할 때

1. PC에서 [게임사스](https://game.saaskr.com/games/%EC%83%88%EB%B2%BD-2%EC%8B%9C-%EC%B6%9C%EA%B7%BC-%EC%B2%AB%EB%82%A0-%EC%84%9C%EB%B2%84%EA%B0%80-%ED%84%B8%EB%A0%B8%EB%8B%A4-root-defense)를 열고 **플레이**를 누릅니다.
2. 시작 화면에서 **Enter**를 누르고 ‘출근 첫날’ 튜토리얼을 따라갑니다. 탐색기에서 선배의 메모를 열면 첫 명령어가 나옵니다.
3. 매 턴 행동력 3점을 받습니다. 폴더 목록을 보는 데는 0점, 로그를 읽는 데는 1점, 접속을 차단하는 데는 3점이 듭니다. 행동력을 다 쓰면 다음 턴으로 넘어갑니다.
4. 각 사건의 목표를 달성하면 `report`로 사고 보고서를 제출합니다. 결과 화면에서 놓친 단서와 대응 해설을 확인할 수 있습니다.

파일로 실행하려면 [제출본](https://github.com/TeamPLJ/saaskr-game/blob/e91809f9ffcadc7cec44f40050df20105107f2d7/index.html)에서 **Download raw file**을 눌러 `index.html`을 저장한 뒤 브라우저에서 엽니다.

| 하고 싶은 일 | 조작 |
|---|---|
| 파일 열기 | 탐색기에서 파일 클릭 |
| 명령어 완성·실행 | `Tab`으로 자동 완성 후 `Enter` |
| 이전 입력 다시 보기 | ↑ 또는 ↓ |
| 사용 가능한 명령어와 비용 보기 | `help` |
| 단서 받기 | `hint` · 행동력 1점 사용, 결과에서 3점 감점 |
| 남은 행동력을 쓰지 않고 턴 넘기기 | `end` |

게임 속 파일과 명령어는 브라우저 안에서만 동작합니다. 공격이 진행될 때 화면이 붉게 깜빡입니다.

## 세 가지 사건

| 사건 | 판단할 문제 |
|---|---|
| 1 · 새벽의 로그인 폭주 | 정상 접속을 막지 않고 공격을 구분할 수 있을까? |
| 2 · 급여명세서.pdf.exe | 회계팀 PC가 느려진 원인을 메일과 실행 기록에서 찾을 수 있을까? |
| 3 · 잠기는 폴더 | 공유 파일이 더 잠기기 전에 확산을 막고 안전한 백업을 고를 수 있을까? |

<details>
<summary>두 번째와 세 번째 사건 화면 보기</summary>

**2 · 급여명세서.pdf.exe** — 메일함과 실행 중인 프로그램을 함께 조사합니다.

![스테이지 2의 회계팀 신고와 메일함](https://raw.githubusercontent.com/wiki/TeamPLJ/saaskr-game/images/rd-1218-2.png)

**3 · 잠기는 폴더** — 가이드 폴더 없이 경보와 파일 변경 기록을 살펴봅니다.

![스테이지 3의 파일 암호화 경보와 공유 폴더](https://raw.githubusercontent.com/wiki/TeamPLJ/saaskr-game/images/rd-1218-3.png)

</details>

세 사건을 마치면 최종 등급과 결과 QR을 확인할 수 있습니다. 순위는 현재 브라우저에 저장됩니다.

## 프로젝트 자료

- **초기 기획** · [웹 게임 아이디어 초안](https://github.com/TeamPLJ/saaskr-game/wiki/%EC%9B%B9%EA%B2%8C%EC%9E%84-%EC%95%84%EC%9D%B4%EB%94%94%EC%96%B4-%EC%B4%88%EC%95%88) · [ROOT DEFENSE 기획서](https://github.com/TeamPLJ/saaskr-game/wiki/IDEA-01-ROOT-DEFENSE)
- **개발 기록** · [게임 저장소](https://github.com/TeamPLJ/saaskr-game) · [게임 작업 보드](https://github.com/orgs/TeamPLJ/projects/3) · [팀 작업보고](https://github.com/TeamPLJ/team/wiki/%EC%9E%91%EC%97%85%EB%B3%B4%EA%B3%A0)
- **팀 회의** · [12월 17일 기획과 분담](https://github.com/TeamPLJ/team/issues/25) · [12월 18일 시연](https://github.com/TeamPLJ/team/issues/27) · [Team PLJ 위키](https://github.com/TeamPLJ/team/wiki)
