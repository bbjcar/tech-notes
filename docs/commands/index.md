# 명령어 노트

Power Platform·M365를 **명령어로 운영하고 거버넌스하기** 위해 공부한 내용을 정리합니다. **한 페이지 = 도구(모듈·프로그램) 하나**입니다.

| 페이지 | 정체 | 실행 환경 | 강한 분야 |
|---|---|---|---|
| [Power Apps 관리 모듈](powerapps-admin.md) | PowerShell **모듈** | Windows PowerShell 5.1 전용 | 테넌트 전체 앱·플로·연결·DLP·테넌트 설정 |
| [PAC CLI](pac-cli.md) | 독립 실행 **프로그램** | Windows·macOS·Linux | 환경 수명주기, 솔루션 ALM, Copilot Studio 에이전트 |

각 페이지는 **맨 위 목차(기능으로 찾기) → 단계별 명령 → 시나리오** 순서입니다. 명령마다 **할 수 있는 일 → 매개변수 → 예시 → 이어서 쓰는 명령**을 적습니다.

## 같은 일, 어느 도구로?

| 하고 싶은 일 | Power Apps 관리 모듈 | PAC CLI |
|---|---|---|
| 로그인 | [Add-PowerAppsAccount](powerapps-admin.md#pa-login) | [pac auth create](pac-cli.md#pac-auth) |
| 환경 목록·환경 ID | [Get-AdminPowerAppEnvironment](powerapps-admin.md#pa-env) | [pac admin list](pac-cli.md#pac-env-read) |
| 환경 만들기 ⚠️ | [New-AdminPowerAppEnvironment](powerapps-admin.md#pa-env-create) | [pac admin create](pac-cli.md#pac-env-lifecycle) |
| DLP 조회 | [Get-DlpPolicy](powerapps-admin.md#pa-policy) | [pac admin dlp-policy list](pac-cli.md#pac-governance) |
| 앱·플로 인벤토리 | [Get-AdminPowerApp · Get-AdminFlow](powerapps-admin.md#pa-app) | — |
| 솔루션·에이전트 | — | [pac solution](pac-cli.md#pac-phase3) · [pac copilot](pac-cli.md#pac-phase4) |

## 앞으로 추가할 페이지

- **msagent (Copilot Studio CLI, 미리 보기)** — Microsoft Copilot 하네스 에이전트·워크플로를 파일로 만들고 배포
- Microsoft Graph PowerShell · Exchange Online · SharePoint(PnP) — M365 관리 센터 영역

!!! info "작성 기준"
    - 2026년 12월 Microsoft Learn 명령 참조 문서 기준입니다. 명령과 매개변수는 버전마다 바뀌므로 실행 전 `Get-Help <명령> -Examples` 또는 `pac <그룹> <동작> --help`로 확인하세요.
    - 공식 문서에 없는 내용은 **(추정)** 으로 표시합니다.
    - 접는 상자는 `???`(처음 접힘), `???+`(처음 펼침), 늘 펼친 상자는 `!!!` 문법으로 씁니다. 상자 안 내용은 4칸 들여쓰기입니다.
