# PAC CLI (Power Platform CLI)

**Power Platform CLI**(`pac`) 프로그램 **하나만** 다루는 페이지입니다. 환경 수명주기, 솔루션 ALM, Copilot Studio 에이전트를 명령어로 다룹니다.

| 항목 | 내용 |
|---|---|
| 정체 | 독립 실행 **프로그램** (`pac.exe`) — PowerShell 모듈이 아님 |
| 실행 환경 | Windows·macOS·Linux, PowerShell·cmd·bash 어디서나 |
| 결과 | **텍스트** 표. 일부 명령은 `--json` → `ConvertFrom-Json`으로 객체화 |
| 명령 형태 | `pac <그룹> <동작> --매개변수 값` → `pac admin list --type Sandbox` |
| 다른 도구 | 테넌트 전체 앱·플로·DLP 보고서는 [Power Apps 관리 모듈 페이지](powerapps-admin.md) |

!!! tip "이 페이지 읽는 법"
    - **제목 박스를 누르면 펼쳐집니다.** 바깥 박스 = 기능 묶음, 안쪽 박스 = 명령 하나. 처음에는 모두 접혀 있습니다.
    - 오른쪽 목차는 **단계**(1~5단계), 아래 표는 **기능별 바로가기**입니다.
    - `<환경ID>`처럼 꺾쇠로 감싼 값은 직접 바꿔 넣는 자리입니다.
    - ⚠️ = 조회가 아니라 **변경·삭제**하는 명령입니다. 먼저 `list` 명령으로 대상을 확인한 뒤 실행하세요.
    - **(추정)** = 공식 문서에서 확인하지 못한 내용입니다.

## 목차 — 기능으로 찾기

| 단계 | 하고 싶은 일 | 바로가기 |
|---|---|---|
| [1 설치·인증](#pac-phase1) | PAC CLI가 무엇인지 | [PAC CLI 이해](#pac-about) |
| | 설치·업데이트·도움말 | [dotnet tool install · pac help](#pac-install) |
| | 로그인·프로필 전환 | [pac auth create · select · who](#pac-auth) |
| [2 환경](#pac-phase2) | 환경 목록·환경 ID, 작업 환경 고르기 | [pac admin list · pac env select](#pac-env-read) |
| | 환경 만들기·백업·복사·삭제 ⚠️ | [pac admin create · backup · copy](#pac-env-lifecycle) |
| | 보안 역할 할당·서비스 주체 ⚠️ | [pac admin assign-user](#pac-env-access) |
| | DLP·테넌트 설정·관리형 환경 | [pac admin dlp-policy · set-governance-config](#pac-governance) |
| [3 솔루션](#pac-phase3) | 관리형·비관리형·게시자·접두사 | [개념 정리](#sol-concept) |
| | 솔루션 목록·버전 | [pac solution list](#sol-read) |
| | 로컬 프로젝트 만들기·내려받기 | [pac solution init · clone](#sol-project) |
| | 내보내기·가져오기 ⚠️ | [pac solution export · import](#sol-move) |
| | 구성 요소 추가·파일 변환·검사 | [add-solution-component · pack · check](#sol-component) |
| [4 에이전트](#pac-phase4) | 파일 기반 작업 방식 | [작업 폴더 루프](#cp-concept) |
| | 만들 수 있는 에이전트 종류(하네스) | [에이전트 종류(하네스)](#cp-harness) |
| | 에이전트 목록·Bot ID | [pac copilot list](#cp-read) |
| | 새로 만들기 (솔루션까지 한 번에) ⚠️ | [pac copilot init](#cp-create) |
| | 내려받기·동기화·패키징 | [clone · pull · push · pack](#cp-sync) |
| | 템플릿으로 복제 | [extract-template · create](#cp-template) |
| | 게시·상태·격리·삭제 ⚠️ | [publish · status · quarantine](#cp-publish) |
| [5 시나리오](#pac-phase5) | 처음부터 에이전트 만들기 | [① 새 에이전트](#sc-new-agent) |
| | 템플릿으로 다른 솔루션에 복제 | [② 복제](#sc-copy-agent) |
| | 개발 → 테스트 환경 배포 | [③ 배포](#sc-deploy) |
| | 환경별 에이전트 점검 | [④ 점검](#sc-audit) |

---

<a id="pac-phase1"></a>

## 1단계 · 설치·인증 프로필

**Power Platform CLI(PAC CLI)** 를 설치하고, 테넌트·환경에 연결하는 **인증 프로필**을 만드는 방법입니다.

**이 단계 바로가기** — [PAC CLI 이해](#pac-about) · [설치·확인](#pac-install) · [인증 프로필](#pac-auth)

---

<a id="pac-about"></a>

??? abstract "PAC CLI 이해 — 모듈이 아니라 프로그램"

    | 항목 | 내용 |
    |---|---|
    | 정체 | 독립 실행 프로그램 `pac.exe`. PowerShell에서 `Get-Command pac` → CommandType **Application** |
    | 실행 환경 | Windows·macOS·Linux. PowerShell, cmd, bash 어디서나 |
    | 명령 형태 | `pac <그룹> <동작> --매개변수 값` (예: `pac admin list --type Sandbox`) |
    | 매개변수 | 긴 이름 `--environment` 또는 짧은 이름 `-env` |
    | 결과 | **텍스트** 표. 일부 명령은 `--json`으로 JSON 출력 → PowerShell에서 `ConvertFrom-Json`으로 객체화 |
    | 다루는 범위 | 환경 수명주기, 인증, Dataverse, 솔루션, Power Pages, 코드 구성 요소, Copilot Studio 에이전트 등 |

    !!! tip "Power Apps 관리 모듈과 나눠 쓰기"
        테넌트 전체 앱·플로·DLP 보고서는 [Power Apps 관리 모듈](powerapps-admin.md#pa-phase2), 환경·솔루션·에이전트 작업은 PAC CLI가 편합니다.

<a id="pac-install"></a>

??? abstract "설치·확인"

    ??? example "설치 방법 3가지 비교"

        | 방법 | OS | 특징 |
        |---|---|---|
        | **.NET tool** | Windows·macOS·Linux | 어느 셸에서나 사용. 단 `pac data`, `pac package deploy/show`는 **안 됨** |
        | Windows MSI | Windows | 설치 버전 관리 가능 |
        | VS Code 확장 (Power Platform Tools) | Windows·macOS·Linux | 기본적으로 VS Code 터미널 안에서만 사용 |

        여러 방법을 한 PC에 함께 설치할 수 있습니다.

    ??? example "dotnet tool install — .NET tool로 설치·업데이트·제거"

        **사전 조건** — .NET SDK(10.0 권장)가 설치되어 있어야 합니다. 인터넷 연결이 필요하고, **사용자별로 설치**되므로 PC 관리자 권한이 필요 없습니다(설치한 사용자만 사용 가능).

        ```powershell
        dotnet tool install   --global Microsoft.PowerApps.CLI.Tool
        dotnet tool update    --global Microsoft.PowerApps.CLI.Tool
        dotnet tool uninstall --global Microsoft.PowerApps.CLI.Tool
        ```

        설치 위치: Windows `%USERPROFILE%\.dotnet\tools`, macOS·Linux `$HOME/.dotnet/tools`

    ??? example "설치 확인과 도움말"

        ```powershell
        Get-Command pac | Format-List      # Windows PowerShell — 경로·버전
        pac                                 # 둘째 줄에 버전 표시
        pac help                            # 명령 그룹 목록
        pac solution help                   # 그룹 안의 동작 목록 (추정: 그룹 이름 뒤 help)
        pac solution export --help          # 동작 하나의 매개변수
        ```

        `'pac' is not recognized` 오류가 나면 설치 경로가 PATH에 없는 것입니다. 새 터미널을 열거나 경로를 확인하세요.

<a id="pac-auth"></a>

??? abstract "인증 프로필 — pac auth"

    PAC CLI는 로그인 정보를 **인증 프로필**로 PC에 저장합니다. 개발·테스트·운영 테넌트(또는 고객사별)로 여러 프로필을 만들어 두고 바꿔 가며 씁니다. 대부분의 명령이 **현재 활성 프로필의 환경**을 기본 대상으로 씁니다.

    ??? example "pac auth create — 프로필 만들기(로그인)"

        | 매개변수 | 설명 |
        |---|---|
        | `--name` `-n` | 프로필 이름(최대 30자). 이름을 붙여 두면 전환이 쉬움 |
        | `--environment` `-env` | 기본 환경(ID, URL, 고유 이름, 부분 이름). 생략하면 기본(Default) 환경 |
        | `--deviceCode` `-dc` | 브라우저 팝업이 안 되는 곳에서 장치 코드로 로그인 |
        | `--applicationId` `--clientSecret` `--tenant` | 서비스 주체(앱 등록)로 로그인 |
        | `--managedIdentity` `-mi` | Azure Cloud Shell·관리 ID가 있는 환경에서 Azure ID로 로그인 |
        | `--cloud` `-ci` | `Public`(기본), `UsGov`, `China` 등 |

        ```powershell
        pac auth create --name Dev  --environment "<개발 환경 이름 또는 ID>"
        pac auth create --name Prod --environment "<운영 환경 ID>"
        pac auth create --name Dev --deviceCode           # WSL2·원격 환경 등
        ```

        **이어서 쓰는 명령** → [pac auth list · select](#pac-auth) · [pac env who](#pac-env-read)

    ??? example "pac auth list · select · who — 프로필 확인과 전환"

        ```powershell
        pac auth list                  # 프로필 목록. * 표시가 현재 활성
        pac auth select --name Prod    # 또는 --index 2
        pac auth who                   # 지금 누구로, 어느 환경에 연결됐는지
        ```

        !!! danger "변경 명령 전에 반드시 who"
            운영 프로필이 활성인 상태에서 테스트용 명령을 실행하는 실수를 막으려면, 변경 명령 직전에 `pac auth who`로 확인하는 습관을 들이세요.

    ??? example "pac auth update · name · delete · clear — 프로필 관리"

        | 명령 | 하는 일 |
        |---|---|
        | `pac auth update --index 1 --environment <환경ID>` | 프로필의 기본 환경 바꾸기 |
        | `pac auth name --index 1 --name "Contoso Dev"` | 이름 바꾸기 |
        | `pac auth delete --index 2` | 프로필 하나 삭제 |
        | `pac auth clear` | 이 PC의 프로필 **전부** 삭제 |
        | `pac auth token` | 현재 프로필의 Power Platform API 액세스 토큰 표시 (화면 공유 중 실행 금지) |

---

<a id="pac-phase2"></a>

## 2단계 · 환경 조회·관리

환경을 **찾고 → 고르고 → 만들고·복사하고·백업하고 → 사람에게 권한을 주는** 명령입니다. `pac env`는 *지금 연결된 환경* 중심, `pac admin`은 *테넌트 관리자* 작업 중심입니다.

**이 단계 바로가기** — [환경 찾기·고르기](#pac-env-read) · [환경 수명주기](#pac-env-lifecycle) · [사용자·보안 역할](#pac-env-access) · [거버넌스 설정](#pac-governance)

### 한눈에 보기

| 명령 | 하는 일 | 변경 |
|---|---|---|
| `pac admin list` | 테넌트의 모든 환경(유형·URL·ID) | |
| `pac env list` | Dataverse 환경 목록(검색 서비스 기준) | |
| `pac env select` | 현재 프로필의 작업 환경 바꾸기 | 로컬만 |
| `pac env who` | 지금 연결된 환경 정보 | |
| `pac env list-settings` / `update-settings` | 환경(조직) 설정 조회 / 변경 | ⚠️ |
| `pac admin create` / `delete` / `reset` | 환경 생성 / 삭제 / 초기화 | ⚠️ |
| `pac admin backup` / `list-backups` / `restore` | 백업 / 목록 / 복원 | ⚠️ |
| `pac admin copy` | 환경 복사 | ⚠️ |
| `pac admin assign-user` / `assign-group` | 보안 역할 할당 | ⚠️ |
| `pac admin set-governance-config` | 관리형 환경 켜기·끄기 | ⚠️ |

---

<a id="pac-env-read"></a>

??? abstract "환경 찾기·고르기"

    ??? example "pac admin list — 테넌트의 모든 환경"

        **할 수 있는 일** — 환경 이름, **환경 ID**, URL, 유형, 조직 ID를 표로 보여줍니다.

        | 매개변수 | 설명 |
        |---|---|
        | `--type` `-t` | `Trial`, `Sandbox`, `Production`, `Developer`, `Teams`, `SubscriptionBasedTrial` |
        | `--name` `-n` | 이름에 이 글자가 들어간 환경 |
        | `--environment` `-env` | 이름이나 ID에 이 글자가 들어간 환경 |
        | `--application` `-a` | 특정 애플리케이션이 설치된 환경 |
        | `--json` | JSON으로 출력 |

        ```powershell
        pac admin list
        pac admin list --type Sandbox

        # PowerShell에서 객체로 바꿔 쓰기
        $envs = pac admin list --json | ConvertFrom-Json
        $envs[0] | Get-Member        # 속성 이름 확인 후 사용
        ```

    ??? example "pac env list — Dataverse 환경 목록"

        `--filter` `-f`는 **정규식** 기반 검색입니다.

        ```powershell
        pac env list --filter dev
        ```

    ??? example "pac env select · pac env who — 작업 환경 고르기"

        **할 수 있는 일** — 현재 인증 프로필의 기본 환경을 바꿉니다. 이후 `--environment`를 생략한 명령은 이 환경에서 실행됩니다.

        | 매개변수 | 설명 |
        |---|---|
        | `--environment` `-env` | 환경 ID, URL, 고유 이름, 부분 이름 |

        ```powershell
        pac env select --environment <환경ID>
        pac env who                      # 확인 (--json 가능)
        ```

        **이어서 쓰는 명령** → [솔루션 목록](#sol-read) · [에이전트 목록](#cp-read)

    ??? example "pac env list-settings · update-settings · fetch — 환경 설정과 데이터 조회"

        | 명령 | 하는 일 |
        |---|---|
        | `pac env list-settings --filter number` | 조직(Organization) 테이블의 설정 값 조회 |
        | `pac env update-settings --name <설정> --value <값>` ⚠️ | 설정 변경 |
        | `pac env fetch --xml "<fetch>…</fetch>"` | FetchXML로 Dataverse 데이터 조회 |

<a id="pac-env-lifecycle"></a>

??? abstract "환경 수명주기 — 만들기·백업·복사·삭제 ⚠️"

    ??? example "pac admin create — 환경 만들기 ⚠️"

        | 매개변수 | 필수 | 설명 |
        |---|---|---|
        | `--type` `-t` | ✅ | `Trial`, `Sandbox`, `Production`, `Developer`, `Teams`, `SubscriptionBasedTrial` |
        | `--name` `-n` | | 환경 이름 |
        | `--domain` `-d` | | URL 도메인(이미 있으면 숫자가 붙음) |
        | `--region` `-r` | | 지역(기본 `unitedstates`) |
        | `--currency` `-c` / `--language` `-l` | | 통화(기본 USD) / 언어(기본 영어) |
        | `--security-group-id` `-sgid` | | 접근을 제한할 보안 그룹 (Teams 환경은 필수) |
        | `--input-file` `-if` | | 위 값을 JSON 파일로 전달 |

        ```powershell
        pac admin create --name "Contoso Test" --type Sandbox --domain ContosoTest
        pac admin status        # 진행 중인 작업 상태
        ```

    ??? example "pac admin backup · list-backups · restore — 백업과 복원 ⚠️"

        ```powershell
        pac admin backup --environment <환경ID> --label "변경 전 수동 백업"
        pac admin list-backups --environment <환경ID>
        # 최신 백업을 현재 선택된 환경으로 복원 (대상 환경 데이터가 덮어써짐)
        pac admin restore --selected-backup latest --source-env <원본 환경ID>
        ```

        | 매개변수 | 설명 |
        |---|---|
        | `--selected-backup` `-sb` | `latest` 또는 `'mm/dd/yyyy hh:mm'` |
        | `--source-env` / `--target-env` | 원본 / 대상 환경 (대상 생략 시 원본과 같음) |

    ??? example "pac admin copy — 환경 복사 ⚠️"

        | 매개변수 | 설명 |
        |---|---|
        | `--source-env` `-se` / `--target-env` `-te` | 원본 / 대상 환경 |
        | `--type` `-t` | `MinimalCopy`(사용자 지정·스키마만) 또는 `FullCopy`(데이터 포함) |
        | `--skip-audit-data` | 감사 데이터 제외 |

        ```powershell
        pac admin copy --name "Contoso Test" --source-env <운영ID> --target-env <테스트ID> --type MinimalCopy
        ```

    ??? example "pac admin delete · reset — 삭제·초기화 ⚠️"

        ```powershell
        pac admin delete --environment <환경ID>
        pac admin reset  --environment <환경ID>
        ```

        !!! danger "되돌릴 수 없음"
            실행 전 `pac auth who`와 `pac admin list`로 대상이 맞는지 두 번 확인하세요.

<a id="pac-env-access"></a>

??? abstract "사용자·보안 역할 ⚠️"

    ??? example "pac admin list-roles — 환경의 보안 역할 목록"

        ```powershell
        pac admin list-roles --environment <환경ID>
        ```

    ??? example "pac admin assign-user · assign-group — 보안 역할 할당 ⚠️"

        | 매개변수 | 설명 |
        |---|---|
        | `--user` `-u` | 사용자 UPN 또는 개체 ID (앱 사용자면 애플리케이션 ID) |
        | `--role` `-r` | 보안 역할 이름 또는 ID (`"Basic User"`, `"System Administrator"`, `"Environment Maker"` 등) |
        | `--environment` `-env` | 환경 ID 또는 URL |
        | `--application-user` `-au` | 앱 사용자(서비스 주체)일 때 |
        | `--group` `-g` / `--team-type` / `--membership-type` | (assign-group) Entra 그룹을 Dataverse 팀으로 연결 |

        ```powershell
        pac admin assign-user --environment <환경ID> --user "user@contoso.com" --role "Basic User"
        ```

    ??? example "pac admin self-elevate — 나에게 시스템 관리자 역할 ⚠️"

        전역·Power Platform·Dynamics 365 관리자만 실행할 수 있습니다. 환경 보안 그룹 때문에 들어갈 수 없는 환경을 점검할 때 씁니다.

        ```powershell
        pac admin self-elevate --environment <환경ID>
        ```

    ??? example "pac admin create-service-principal — 앱 등록 + 앱 사용자 만들기 ⚠️"

        Entra 앱 등록을 만들고 환경에 앱 사용자(기본 역할 System Administrator)로 추가합니다.

        !!! danger "클라이언트 비밀이 화면에 그대로 출력됩니다"
            실행 결과를 공유하거나 기록에 남기지 마세요. 필요하면 `--role`로 최소 권한 역할을 지정하세요.

<a id="pac-governance"></a>

??? abstract "거버넌스 설정"

    ??? example "pac admin dlp-policy list · show — DLP 조회"

        ```powershell
        pac admin dlp-policy list
        pac admin dlp-policy show --policy-name <정책ID>
        ```

    ??? example "pac admin list-tenant-settings · update-tenant-settings — 테넌트 설정"

        ```powershell
        pac admin list-tenant-settings --settings-file .\tenant-settings.json   # 파일로 저장
        pac admin update-tenant-settings --setting-name <설정 경로> --setting-value <값>   # ⚠️
        ```

        설정 경로 예: `powerPlatform.helpSupportSettings.useSupportBingSearchByAllUsers`

    ??? example "pac admin set-governance-config — 관리형 환경 ⚠️"

        | 매개변수 | 설명 |
        |---|---|
        | `--environment` `-env` | 대상 환경 |
        | `--protection-level` `-pl` | `Standard` = 관리형 환경 켜기, `Basic` = 끄기 |
        | `--disable-group-sharing` | 그룹 공유 끄기 |
        | `--max-limit-user-sharing` `-ml` | 그룹 공유를 껐을 때 공유 가능한 인원 수 |
        | `--solution-checker-mode` `-scm` | `none`, `warn`, `block` |
        | `--maker-onboarding-url` / `--maker-onboarding-markdown` | 메이커 첫 화면 안내 |

        ```powershell
        pac admin set-governance-config --environment <환경ID> --protection-level Standard --solution-checker-mode warn
        ```

    ??? example "pac admin set-runtime-state — 관리 모드 ⚠️"

        ```powershell
        pac admin set-runtime-state --environment <환경ID> --runtime-state AdminMode   # 관리자만 접속
        pac admin set-runtime-state --environment <환경ID> --runtime-state Enabled     # 정상화
        ```

---

<a id="pac-phase3"></a>

## 3단계 · 솔루션

솔루션은 앱·플로·테이블·에이전트를 **한 묶음으로 옮기는 상자**입니다. 개발 환경에서 만든 것을 테스트·운영 환경으로 옮기는 ALM(수명주기 관리)의 중심이 `pac solution`입니다.

**이 단계 바로가기** — [개념 정리](#sol-concept) · [조회](#sol-read) · [로컬 프로젝트](#sol-project) · [내보내기·가져오기](#sol-move) · [구성 요소·검사](#sol-component)

### 한눈에 보기

| 명령 | 하는 일 | 변경 |
|---|---|---|
| `pac solution list` | 환경의 솔루션 목록 | |
| `pac solution online-version` | 환경에 있는 솔루션 버전 조회·변경 | ⚠️(변경 시) |
| `pac solution init` | 내 PC에 빈 솔루션 프로젝트 만들기 | 로컬 |
| `pac solution clone` / `sync` | 환경의 솔루션을 프로젝트로 가져오기 / 다시 맞추기 | 로컬 |
| `pac solution export` | 솔루션을 .zip으로 내보내기 | |
| `pac solution create-settings` | 배포 설정 파일(연결 참조·환경 변수) 만들기 | 로컬 |
| `pac solution import` | .zip을 환경으로 가져오기 | ⚠️ |
| `pac solution publish` / `upgrade` / `delete` | 게시 / 업그레이드 적용 / 삭제 | ⚠️ |
| `pac solution pack` / `unpack` | .zip ↔ 폴더 | 로컬 |
| `pac solution add-solution-component` | 솔루션에 구성 요소 추가 | ⚠️ |
| `pac solution check` | 솔루션 검사기 실행 | |

---

<a id="sol-concept"></a>

??? abstract "개념 정리 — 관리형·비관리형, 게시자, 접두사"

    | 용어 | 뜻 |
    |---|---|
    | 비관리형(Unmanaged) | **개발 환경**에서 편집하는 상태 |
    | 관리형(Managed) | **테스트·운영 환경**에 배포하는 잠긴 상태. 직접 편집하지 않고 새 버전으로 업그레이드 |
    | 게시자(Publisher) | 솔루션을 만든 주체. 이름 규칙: 영문·숫자·`_`, 숫자로 시작 불가 |
    | 접두사(Prefix) | 게시자가 만든 구성 요소 이름 앞에 붙는 2~8자. 영문으로 시작, `mscrm`으로 시작 불가 (예: `hd_ticket`) |
    | 고유 이름(Unique name) | 명령에서 솔루션을 가리킬 때 쓰는 이름(표시 이름 아님) |
    | 배포 설정 파일 | 대상 환경에서 쓸 **연결 참조·환경 변수 값**을 담은 JSON |

<a id="sol-read"></a>

??? abstract "조회"

    ??? example "pac solution list — 솔루션 목록"

        | 매개변수 | 설명 |
        |---|---|
        | `--environment` `-env` | 대상 환경 (생략 시 현재 프로필의 환경) |
        | `--includeSystemSolutions` | Microsoft 시스템 솔루션 포함 |
        | `--json` | JSON 출력 |

        ```powershell
        pac solution list
        pac solution list --json | ConvertFrom-Json | Select-Object -First 5
        ```

        **이어서 쓰는 명령** → [내보내기](#sol-move) · [에이전트 만들기](#cp-create)

    ??? example "pac solution online-version — 환경의 솔루션 버전"

        ```powershell
        pac solution online-version --solution-name <고유이름>                          # 조회
        pac solution online-version --solution-name <고유이름> --solution-version 1.0.0.2   # 변경 ⚠️
        ```

<a id="sol-project"></a>

??? abstract "로컬 프로젝트 — init · clone · sync"

    ??? example "pac solution init — 빈 솔루션 프로젝트"

        **할 수 있는 일** — 현재 폴더에 새 솔루션 프로젝트(`.cdsproj`)를 만듭니다. **환경에는 아직 아무것도 생기지 않습니다.** 빌드(`dotnet build`)해서 나온 .zip을 `pac solution import`로 가져와야 환경에 솔루션이 생깁니다.

        | 매개변수 | 설명 |
        |---|---|
        | `--publisher-name` `-pn` | 게시자 이름 (필수) |
        | `--publisher-prefix` `-pp` | 접두사 (필수) |
        | `--outputDirectory` `-o` | 만들 폴더 |

        ```powershell
        pac solution init --publisher-name Helpdesk --publisher-prefix hd
        ```

        !!! tip "에이전트용 솔루션이라면"
            [pac copilot init --environment](#cp-create)가 솔루션과 에이전트를 **한 번에** 만들어 가져오기까지 해 줍니다.

    ??? example "pac solution clone — 환경의 솔루션을 프로젝트로"

        **할 수 있는 일** — 환경에 있는 솔루션을 `.cdsproj` 프로젝트 형태로 내려받습니다. **새 구성 요소(플러그인 등)를 추가해 다시 빌드**할 때 씁니다.

        | 매개변수 | 설명 |
        |---|---|
        | `--name` `-n` | 솔루션 이름 (필수) |
        | `--outputDirectory` `-o` | 저장 폴더 |
        | `--packagetype` `-p` | `Unmanaged`, `Managed`, `Both`(기본) |
        | `--include` `-i` | 함께 가져올 설정 (`general`, `autonumbering` 등) |

        ```powershell
        pac solution clone --name <고유이름> --outputDirectory .\src
        pac solution sync         # 프로젝트 폴더 안에서: 환경의 최신 상태로 다시 맞춤
        ```

    ??? info "clone과 export의 차이"

        | 구분 | clone | export |
        |---|---|---|
        | 결과 | 프로젝트 폴더(`.cdsproj`, 풀어진 상태) | .zip 파일 |
        | 새 구성 요소 추가 | 가능 (`add-reference` 후 빌드) | 불가 |
        | 언제 | 소스 관리·빌드 파이프라인 | 단순 이동·백업 |

<a id="sol-move"></a>

??? abstract "내보내기·가져오기 — 환경 간 이동"

    ??? example "pac solution export — .zip으로 내보내기"

        | 매개변수 | 설명 |
        |---|---|
        | `--name` `-n` | 솔루션 고유 이름 (필수) |
        | `--path` `-p` | 저장할 .zip 경로 |
        | `--managed` `-m` | 관리형으로 내보내기 (스위치) |
        | `--overwrite` `-ow` | 같은 파일이 있으면 덮어쓰기 |
        | `--async` `-a` / `--max-async-wait-time` | 큰 솔루션을 비동기로 (기본 대기 60분) |

        ```powershell
        pac solution export --name <고유이름> --path .\<고유이름>_managed.zip --managed
        ```

        **이어서 쓰는 명령** → [create-settings](#sol-move) → [import](#sol-move)

    ??? example "pac solution create-settings — 배포 설정 파일 만들기"

        **할 수 있는 일** — 솔루션 안의 **연결 참조와 환경 변수** 목록을 JSON 파일로 뽑습니다. 값을 대상 환경에 맞게 채워 `import --settings-file`로 넘깁니다.

        ```powershell
        pac solution create-settings --solution-zip .\<고유이름>_managed.zip --settings-file .\settings.test.json
        ```

    ??? example "pac solution import — 환경으로 가져오기 ⚠️"

        | 매개변수 | 설명 |
        |---|---|
        | `--path` `-p` | .zip 경로 (생략하면 현재 폴더를 `.cdsproj` 프로젝트로 간주) |
        | `--environment` `-env` | 대상 환경 |
        | `--settings-file` | 배포 설정 파일 |
        | `--publish-changes` `-pc` | 가져온 뒤 게시 |
        | `--activate-plugins` `-ap` | 플러그인·워크플로 활성화 |
        | `--force-overwrite` `-f` | 비관리형 사용자 지정 덮어쓰기 |
        | `--stage-and-upgrade` `-up` | 가져오면서 업그레이드까지 적용 |
        | `--skip-lower-version` `-slv` | 같거나 높은 버전이 이미 있으면 건너뜀 |
        | `--async` `-a` | 비동기 |

        ```powershell
        pac solution import --path .\<고유이름>_managed.zip --settings-file .\settings.test.json --publish-changes
        ```

    ??? example "pac solution publish · upgrade · delete ⚠️"

        ```powershell
        pac solution publish                                    # 모든 사용자 지정 게시
        pac solution upgrade --solution-name <고유이름> --async  # 보류 중인 업그레이드 적용
        pac solution delete  --solution-name <고유이름>          # 솔루션 삭제
        ```

<a id="sol-component"></a>

??? abstract "구성 요소·파일 변환·검사"

    ??? example "pac solution add-solution-component — 구성 요소 추가 ⚠️"

        | 매개변수 | 설명 |
        |---|---|
        | `--solutionUniqueName` `-sn` | 대상 비관리형 솔루션 |
        | `--component` `-c` | 구성 요소 스키마 이름 또는 ID |
        | `--componentType` `-ct` | 구성 요소 유형 번호 (예: 테이블 = 1) |
        | `--AddRequiredComponents` `-arc` | 필요한 구성 요소도 함께 추가 |

        ```powershell
        pac solution add-solution-component --solutionUniqueName <고유이름> --component contact --componentType 1
        ```

    ??? example "pac solution unpack · pack — .zip ↔ 폴더"

        ```powershell
        pac solution unpack --zipfile .\Sol.zip --folder .\Sol_src     # 풀기 (소스 관리용)
        pac solution pack   --zipfile .\Sol.zip --folder .\Sol_src     # 다시 묶기
        ```

        .zip을 일반 압축 프로그램으로 풀지 말고 이 명령을 쓰는 것이 권장됩니다.

    ??? example "pac solution check — 솔루션 검사기"

        ```powershell
        pac solution check --path .\Sol.zip --outputDirectory .\check --geo Korea
        ```

        `--geo`로 검사 서비스 지역을 고릅니다(`Korea`, `Asia`, `Japan` 등).

---

<a id="pac-phase4"></a>

## 4단계 · Copilot Studio 에이전트

`pac copilot` 명령으로 Copilot Studio 에이전트를 **조회하고, 새로 만들고, 내 PC에서 파일로 편집해 동기화하고, 게시**합니다.

**이 단계 바로가기** — [작업 방식 이해](#cp-concept) · [에이전트 종류(하네스)](#cp-harness) · [조회](#cp-read) · [새로 만들기](#cp-create) · [가져오기·동기화](#cp-sync) · [템플릿 복제](#cp-template) · [게시·상태·관리](#cp-publish) · [기타](#cp-etc)

### 한눈에 보기

| 명령 | 하는 일 | 인증 필요 | 변경 |
|---|---|---|---|
| `pac copilot list` | 환경의 에이전트 목록(Bot ID, 솔루션 ID, 상태) | ✅ | |
| `pac copilot init` | 새 에이전트 작업 폴더 만들기 (`--environment`면 솔루션+에이전트 생성까지, `--authoring-mode`로 종류 선택) | 환경 지정 시 | ⚠️ |
| `pac copilot clone` | 기존 에이전트를 작업 폴더로 내려받기 | ✅ | 로컬 |
| `pac copilot pull` / `push` | 서버 ↔ 작업 폴더 동기화 | ✅ | push ⚠️ |
| `pac copilot pack` | 작업 폴더 → 솔루션 .zip | ❌ | 로컬 |
| `pac copilot extract-template` / `create` | 템플릿 YAML 뽑기 / 템플릿으로 새 에이전트 | ✅ | create ⚠️ |
| `pac copilot publish` | 게시 | ✅ | ⚠️ |
| `pac copilot status` | 배포(프로비저닝) 상태 | ✅ | |
| `pac copilot quarantine` | 격리 / 격리 해제 | ✅ | ⚠️ |
| `pac copilot delete` | 삭제 | ✅ | ⚠️ |

!!! note "최신 버전 필요"
    `init`, `clone`, `pull`, `push`, `pack`은 최근에 추가된 명령입니다. 없다고 나오면 `dotnet tool update --global Microsoft.PowerApps.CLI.Tool`로 업데이트하세요.

---

<a id="cp-concept"></a>

??? abstract "작업 방식 이해 — 작업 폴더(workspace) 루프"

    에이전트를 **파일 묶음으로 내 PC에 두고** 편집한 뒤 환경과 맞추는 방식입니다.

    ```text
    ① 시작   init(새로)  또는  clone(기존)   → 작업 폴더 + 동기화 메타데이터 생성
    ② 받기   pull   서버 변경을 내 파일에 병합 (편집 전에 항상)
    ③ 편집   VS Code 등에서 파일 수정
    ④ 보내기 push   바뀐 것만 업로드 (같은 항목이 서버에서도 바뀌었으면 멈추고 pull 요구)
    ⑤ 게시   publish
    (배포용) pack → solution import
    ```

    - `pull`과 `push`는 작업 폴더의 메타데이터에서 환경·에이전트를 읽기 때문에 `--environment`를 받지 않습니다. **init·clone으로 만든 폴더 안에서만** 동작합니다.
    - 에이전트를 가리키는 `--bot` 값은 **Bot ID(GUID) 또는 스키마 이름** 둘 다 됩니다.

<a id="cp-harness"></a>

??? abstract "에이전트 종류(하네스)와 PAC CLI — 무엇을 만들 수 있나"

    **하네스(harness)** 는 모델과 에이전트 구성 사이에서 *언제 모델을 부르고, 무엇을 보내고, 어떤 도구를 부를지* 정하는 **실행 계층**입니다. 에이전트를 만들 때 고르는 '엔진 종류'로 이해하면 됩니다. 과금·기능도 하네스에 따라 달라집니다.

    | 하네스 | 맞는 일 | 메모 |
    |---|---|---|
    | Microsoft Copilot 하네스 | 추론이 많은 다단계 업무, 여러 도구·파일을 오가는 일, Word·Excel·PDF 생성·편집, 스킬·메모리 | 2026-10-28에 'GitHub Copilot 하네스'에서 이름이 바뀜. Copilot 크레딧 사용량 과금 |
    | 표준(Standard) 하네스 | 토픽·트리거·노드로 경로를 직접 그리는 규칙 기반 대화, 에이전트 플로 | 기존 에이전트 대부분 |
    | Customer Conversation 하네스 | 웹 채팅·전화로 고객 응대, 상담원 연결 | 고객 서비스용 |

    **PAC CLI에서 고르는 방법** — `pac copilot init`에는 하네스 이름을 받는 매개변수(`--type` 같은 것)가 **없습니다**. 대신 **작성 방식** `--authoring-mode`를 고릅니다.

    | `--authoring-mode` 값 | 공식 문서 설명 | 하네스로 보면 |
    |---|---|---|
    | `classic` (기본값) | 기본 작성 방식. `--template default` / `minimal`은 이 모드에만 적용 | 표준 하네스 에이전트 **(추정)** |
    | `cli-copilot` | CLI로 작성하는 CliCopilot 에이전트 | Microsoft Copilot 하네스 에이전트 **(추정)** |

    - 추정 근거: Copilot 하네스 에이전트 전용 CLI인 `msagent` 문서가 같은 종류를 "CLI / GitHub Copilot 기반 에이전트"(`--mcs-agent-type CLI`)라고 부릅니다. PAC 문서 자체는 '하네스'라는 말을 쓰지 않습니다.
    - 확인 방법: 만든 뒤 Copilot Studio에서 에이전트가 어느 하네스로 표시되는지 봅니다. `pac copilot init --help`로 허용 값도 다시 확인하세요.

    !!! info "Copilot 하네스 전용 CLI — msagent (미리 보기)"
        `Microsoft.Agents.Hosting.Cli`(.NET tool로 설치, 명령 이름 `msagent`)는 Copilot 하네스 에이전트·워크플로를 파일로 만들고 배포·평가·게시하는 **별도 프로그램**입니다. 미리 보기 단계라 이 페이지에서는 다루지 않고, 나중에 별도 페이지로 정리합니다.

    관련 노트 → [Standard → Copilot harness 업그레이드](../implementation/copilot-harness-upgrade.md)

<a id="cp-read"></a>

??? abstract "조회"

    ??? example "pac copilot list — 에이전트 목록"

        **할 수 있는 일** — 이름, **Bot ID**, 구성 요소 상태(Published 등), 관리형 여부, **솔루션 ID**, 상태를 보여줍니다.

        ```powershell
        pac copilot list                               # 현재 프로필의 환경
        pac copilot list --environment <환경ID>
        ```

        **이어서 쓰는 명령** → [clone](#cp-sync) · [extract-template](#cp-template) · [publish](#cp-publish)

<a id="cp-create"></a>

??? abstract "새로 만들기 — pac copilot init"

    ??? example "pac copilot init — 새 에이전트 작업 폴더 (2가지 모드)"

        | 모드 | 조건 | 하는 일 | 로그인 |
        |---|---|---|---|
        | 로컬 스캐폴드 | `--environment` **없음** | 템플릿 파일만 폴더에 생성. 환경에는 아무것도 안 생김 | 불필요 |
        | 부트스트랩 ⚠️ | `--environment` **있음** | 파일 생성 → 솔루션으로 묶기 → 환경에 가져오기 → 작업 폴더 연결까지 **한 번에** | 필요 |

        | 매개변수 | 필수 | 설명 |
        |---|---|---|
        | `--name` `-n` | ✅ | 에이전트 표시 이름 |
        | `--publisher-prefix` `-pp` | ✅ | 솔루션 게시자 접두사 |
        | `--environment` `-env` | | 지정하면 부트스트랩 모드 |
        | `--project-dir` `-pd` | | 작업 폴더 (**비어 있어야 함**) |
        | `--schema-name` `-sn` | | 스키마 이름 직접 지정. 생략 시 `{접두사}_{정리된 이름}` |
        | `--instructions` `-ins` | | 에이전트 지침(시스템 지침) |
        | `--template` `-t` | | `default` 또는 `minimal` (classic 모드만) |
        | `--authoring-mode` `-am` | | `classic`(기본) 또는 `cli-copilot` |

        !!! warning "없는 매개변수 — 자주 하는 오해"
            `--type`(하네스), `--solution`(솔루션 이름), `--publisher`(게시자 이름)는 **init에 없습니다**.

            - 하네스 → `--authoring-mode classic | cli-copilot` 로 고름 ([하네스 설명](#cp-harness))
            - 솔루션 → 부트스트랩이 **새로 만듦**. 이름은 에이전트 스키마 이름에서 자동으로 정해짐 **(추정 — pack의 기본 규칙과 같다고 봄)**
            - 게시자 → **접두사**(`--publisher-prefix`)만 받음. 게시자 표시 이름은 지정할 수 없음

        ```powershell
        # ① 표준 하네스(classic) 에이전트 — 한 줄로 솔루션 + 에이전트 생성
        pac copilot init --name "Helpdesk Agent" --publisher-prefix hd `
            --environment <환경ID> --project-dir .\helpdesk

        # ② cli-copilot 에이전트(Copilot 하네스로 보임) — 한 줄로 생성
        pac copilot init --name "AP Agent" --publisher-prefix hd `
            --authoring-mode cli-copilot --environment <환경ID> --project-dir .\ap-agent
        ```

        ??? tip "솔루션 이름을 직접 정하고 싶다면 — 4단계로 나눠 실행"

            init에는 솔루션 이름 매개변수가 없지만 `pack`에는 `--solution-name`이 있습니다.

            ```powershell
            pac copilot init  --name "Helpdesk Agent" --publisher-prefix hd --project-dir .\helpdesk   # 로컬 파일만
            pac copilot pack  --publisher-prefix hd --project-dir .\helpdesk `
                --solution-name HelpdeskSolution --output-path .\out                                     # 이름 정해 .zip
            pac solution import --path .\out\<생성된 zip>                                                # 환경에 배포
            pac copilot clone --bot <Bot ID 또는 스키마 이름> --output-dir .\synced                       # 동기화 폴더 연결
            ```

        !!! warning "자주 만나는 상황"
            - 같은 스키마 이름의 에이전트가 이미 있으면 멈추고 `pac copilot clone`을 안내합니다.
            - 막 만든 환경은 첫 가져오기가 느려 "Async operations are currently disabled" 오류가 날 수 있습니다. 1~2분 뒤 다시 실행하세요.

        **이어서 쓰는 명령** → [solution list로 솔루션 확인](#sol-read) · [copilot list로 에이전트 확인](#cp-read) · [pull · push](#cp-sync)

<a id="cp-sync"></a>

??? abstract "가져오기·동기화 — clone · pull · push · pack"

    ??? example "pac copilot clone — 기존 에이전트 내려받기"

        | 매개변수 | 설명 |
        |---|---|
        | `--bot` `-id` | Bot ID 또는 스키마 이름 (필수) |
        | `--environment` `-env` | 환경 (생략 시 현재 프로필) |
        | `--output-dir` `-od` | 상위 폴더 (그 아래 에이전트 표시 이름으로 폴더 생성, 비어 있어야 함) |
        | `--display-name` `-dn` | 폴더 이름을 다르게 할 때 |

        ```powershell
        pac copilot clone --bot <Bot ID> --environment <환경ID> --output-dir .\agents
        ```

    ??? example "pac copilot pull · push — 동기화 ⚠️"

        ```powershell
        cd .\agents\<에이전트 폴더>
        pac copilot pull     # 편집 전: 서버 변경을 내 파일에 병합 (3-way merge)
        # … 파일 편집 …
        pac copilot pull     # 보내기 직전에 한 번 더
        pac copilot push     # 바뀐 것만 업로드 — 실제 에이전트가 바로 바뀜
        ```

        - `pull`은 내 파일을 덮어쓸 수 있으니 중요한 로컬 작업은 Git 커밋 후 실행하세요.
        - `push`는 지식 파일, 클라우드 플로, 연결 참조까지 바뀐 것을 올립니다. 충돌하면 멈추고 `pull`을 요구합니다.

    ??? example "pac copilot pack — 배포용 솔루션 .zip 만들기"

        인증·환경 없이 내 PC에서만 동작하므로 빌드 파이프라인에 넣기 좋습니다. **가져오기는 하지 않습니다.**

        ```powershell
        pac copilot pack --publisher-prefix hd --project-dir .\helpdesk --output-path .\out
        pac solution import --path .\out\<생성된 zip>      # 이어서 배포
        ```

        | 매개변수 | 설명 |
        |---|---|
        | `--publisher-prefix` `-pp` | 접두사 (필수) |
        | `--project-dir` `-pd` | 작업 폴더 |
        | `--output-path` `-op` | .zip 저장 위치 |
        | `--solution-name` `-sn` | 솔루션 고유 이름 (생략 시 스키마 이름에서 파생) |

<a id="cp-template"></a>

??? abstract "템플릿 복제 — extract-template · create"

    ??? example "pac copilot extract-template — 기존 에이전트를 템플릿 YAML로"

        | 매개변수 | 설명 |
        |---|---|
        | `--bot` `-id` | 원본 에이전트 (필수) |
        | `--templateFileName` | 저장할 YAML 경로 (필수) |
        | `--environment` `-env` | 원본 환경 |
        | `--overwrite` `-o` | 덮어쓰기 |

        ```powershell
        pac copilot extract-template --bot <Bot ID> --templateFileName .\faq-template.yaml
        ```

    ??? example "pac copilot create — 템플릿으로 새 에이전트 ⚠️"

        | 매개변수 | 필수 | 설명 |
        |---|---|---|
        | `--displayName` | ✅ | 새 에이전트 표시 이름 |
        | `--schemaName` | ✅ | 새 에이전트 스키마(고유) 이름 |
        | `--solution` `-s` | ✅ | 넣을 솔루션 이름 → 먼저 [solution list](#sol-read)로 확인 |
        | `--templateFileName` | ✅ | extract-template로 뽑은 YAML |
        | `--environment` `-env` | | 대상 환경 |

        ```powershell
        pac copilot create --displayName "FAQ Agent (Sales)" --schemaName hd_faqsales `
            --solution <솔루션 고유이름> --templateFileName .\faq-template.yaml
        ```

        스키마 이름은 솔루션 게시자 접두사로 시작하도록 맞추는 것을 권장합니다 **(추정 — 공식 문서에 규칙 명시 없음)**.

<a id="cp-publish"></a>

??? abstract "게시·상태·관리 ⚠️"

    ??? example "pac copilot publish · status — 게시와 상태 확인"

        ```powershell
        pac copilot publish --bot <Bot ID 또는 스키마 이름>
        pac copilot status  --bot-id <Bot ID>          # "has been provisioned" 확인
        ```

        `status`의 매개변수 이름은 `--bot`이 아니라 **`--bot-id`** 입니다.

    ??? example "pac copilot quarantine — 격리 ⚠️"

        문제가 있는 에이전트를 사용자에게서 격리합니다.

        ```powershell
        pac copilot quarantine --bot-id <Bot ID> --environment <환경ID>
        ```

        격리 해제는 `--status`에 false를 주는 방식으로 문서화되어 있지만 스위치 표기와 함께 적혀 있어 문법이 모호합니다. 실행 전 `pac copilot quarantine --help`로 확인하세요.

    ??? example "pac copilot delete — 삭제 ⚠️"

        ```powershell
        pac copilot delete --bot <Bot ID> --confirm
        ```

        `--confirm`(`-y`)이 있어야 실제로 삭제됩니다.

<a id="cp-etc"></a>

??? abstract "기타 — 번역·MCP·AI Builder 모델"

    | 명령 | 하는 일 |
    |---|---|
    | `pac copilot extract-translation --bot <ID> --all --format json --outdir .` | 다국어 콘텐츠를 파일로 추출 |
    | `pac copilot merge-translation --file <파일> --solution <이름>` ⚠️ | 번역 파일을 에이전트에 반영 (`--whatif`로 미리 보기) |
    | `pac copilot mcp --run` | PAC CLI 내장 로컬 MCP 서버 실행 (코딩 에이전트에서 PAC 기능 사용) |
    | `pac copilot model list` | 환경의 AI Builder 모델 목록 |
    | `pac copilot model predict --model-name <이름> --text "<입력>"` | AI Builder 모델에 텍스트 보내기 |

---

<a id="pac-phase5"></a>

## 5단계 · 시나리오 — 명령 이어 붙이기

PAC CLI 명령을 **업무 순서대로** 이어 붙인 예시입니다. 앞 명령의 결과(환경 ID, 솔루션 이름, Bot ID)가 다음 명령의 입력이 되는 흐름에 주목하세요.

**이 단계 바로가기** — [① 처음부터 에이전트 만들기](#sc-new-agent) · [② 기존 에이전트를 다른 솔루션에 복제](#sc-copy-agent) · [③ 개발 → 테스트 배포](#sc-deploy) · [④ 환경별 에이전트 점검](#sc-audit)

```mermaid
flowchart LR
  A[pac auth create] --> B[pac admin list]
  B -->|환경 ID| C[pac env select]
  C --> D[pac copilot init --environment]
  D -->|솔루션 + 에이전트 생성| E[pac solution list / pac copilot list]
  E -->|Bot ID| F[pull → 편집 → push]
  F --> G[pac copilot publish]
  G --> H[pac copilot status]
```

---

<a id="sc-new-agent"></a>

??? abstract "① 처음부터 에이전트 만들기 — 환경 조회 → 솔루션·에이전트 생성 → 게시 ⚠️"

    **상황** — 개발 환경에 새 솔루션을 만들고, 그 안에 헬프데스크 에이전트를 만들어 게시하고 싶다.

    | 단계 | 명령 | 다음 단계로 넘기는 값 |
    |---|---|---|
    | 1 로그인 | [pac auth create](#pac-auth) | 인증 프로필 |
    | 2 환경 찾기 | [pac admin list](#pac-env-read) | **환경 ID** |
    | 3 환경 고르기 | [pac env select](#pac-env-read) · `pac env who` | 작업 대상 확정 |
    | 4 솔루션+에이전트 생성 | [pac copilot init --environment](#cp-create) | 작업 폴더 |
    | 5 결과 확인 | [pac solution list](#sol-read) · [pac copilot list](#cp-read) | **솔루션 이름, Bot ID** |
    | 6 편집 | [pull → 편집 → push](#cp-sync) | |
    | 7 게시 | [pac copilot publish · status](#cp-publish) | |

    ```powershell
    # 1) 로그인 (개발용 프로필)
    pac auth create --name Dev

    # 2) 샌드박스 환경 목록에서 환경 ID 확인
    pac admin list --type Sandbox

    # 3) 작업 환경 고르고 확인
    pac env select --environment <개발 환경ID>
    pac env who

    # 4) 솔루션 + 에이전트를 한 번에 생성 (부트스트랩 모드)
    #    Copilot 하네스 쪽으로 만들려면 --authoring-mode cli-copilot 추가 (추정 대응)
    pac copilot init --name "Helpdesk Agent" --publisher-prefix hd `
        --project-dir .\helpdesk --environment <개발 환경ID> `
        --instructions "사내 IT 문의에 답하는 헬프데스크 에이전트"

    # 5) 무엇이 생겼는지 확인
    pac solution list          # 새 솔루션 고유 이름
    pac copilot list           # 새 에이전트의 Bot ID

    # 6) 파일로 편집하고 올리기
    cd .\helpdesk
    pac copilot pull
    #    … 토픽·지침 파일 편집 …
    pac copilot pull
    pac copilot push

    # 7) 게시하고 상태 확인
    pac copilot publish --bot <Bot ID>
    pac copilot status  --bot-id <Bot ID>
    ```

    ??? tip "솔루션 이름을 직접 정하거나 파이프라인에 넣고 싶다면 — 단계별 실행"

        한 줄(init --environment)은 솔루션 이름을 자동으로 정합니다. 이름을 정하려면 pack의 `--solution-name`을 씁니다.

        ```powershell
        pac copilot init --name "Helpdesk Agent" --publisher-prefix hd --project-dir .\helpdesk     # 로컬만
        pac copilot pack --publisher-prefix hd --project-dir .\helpdesk `
            --solution-name HelpdeskSolution --output-path .\out                                    # 이름 정해 .zip
        pac solution import --path .\out\<생성된 zip> --publish-changes                             # 배포
        pac copilot clone --bot <Bot ID 또는 스키마 이름> --output-dir .\synced                      # 동기화 폴더 연결
        ```

<a id="sc-copy-agent"></a>

??? abstract "② 기존 에이전트를 템플릿으로 다른 솔루션에 복제 ⚠️"

    **상황** — 잘 만든 FAQ 에이전트를 영업팀용 솔루션 안에 복제하고 싶다.

    **흐름** — [에이전트 목록](#cp-read) → [템플릿 추출](#cp-template) → [대상 솔루션 확인](#sol-read) → [템플릿으로 생성](#cp-template) → [게시](#cp-publish)

    ```powershell
    pac copilot list                                        # 원본 Bot ID
    pac copilot extract-template --bot <원본 Bot ID> --templateFileName .\faq-template.yaml
    pac solution list                                       # 대상 솔루션 고유 이름
    pac copilot create --displayName "FAQ Agent (Sales)" --schemaName hd_faqsales `
        --solution <대상 솔루션 고유이름> --templateFileName .\faq-template.yaml
    pac copilot list                                        # 새 Bot ID
    pac copilot publish --bot hd_faqsales
    ```

    !!! note "복제되지 않는 것"
        연결(커넥터 로그인), 채널 설정, 공유 설정은 환경·사용자에 묶여 있어 새 에이전트에서 다시 확인해야 합니다 **(추정 — 템플릿 범위는 문서에 상세히 나오지 않음)**.

<a id="sc-deploy"></a>

??? abstract "③ 개발 → 테스트 환경 배포 — 관리형 솔루션 ⚠️"

    **상황** — 개발 환경에서 완성한 솔루션(에이전트 포함)을 테스트 환경에 관리형으로 배포하고 싶다.

    **흐름** — [관리형 내보내기](#sol-move) → [배포 설정 파일](#sol-move) → [프로필 전환](#pac-auth) → [가져오기](#sol-move) → 확인

    ```powershell
    # 1) 개발 환경에서 관리형으로 내보내기
    pac auth select --name Dev
    pac solution export --name <고유이름> --path .\<고유이름>_managed.zip --managed

    # 2) 테스트 환경용 연결 참조·환경 변수 값 파일 만들기
    pac solution create-settings --solution-zip .\<고유이름>_managed.zip --settings-file .\settings.test.json
    #    settings.test.json 을 열어 테스트 환경의 연결 ID·환경 변수 값을 채움

    # 3) 테스트 프로필로 전환 — 반드시 확인
    pac auth select --name Test
    pac auth who

    # 4) 가져오기 + 게시
    pac solution import --path .\<고유이름>_managed.zip --settings-file .\settings.test.json --publish-changes

    # 5) 확인
    pac solution list
    pac copilot list
    ```

    !!! tip "다음 단계"
        같은 흐름을 GitHub Actions·Azure DevOps 파이프라인에 넣으면 자동 배포가 됩니다. 이때는 서비스 주체로 로그인(`pac auth create --applicationId … --clientSecret … --tenant …`)합니다.

<a id="sc-audit"></a>

??? abstract "④ 환경별 에이전트 점검 — 조회만, 안전"

    **상황** — 샌드박스 환경마다 어떤 에이전트가 있는지 한 번에 훑어보고 싶다.

    ```powershell
    # 1) 환경 목록을 JSON → 객체로
    $envs = pac admin list --type Sandbox --json | ConvertFrom-Json
    $envs[0] | Get-Member          # 환경 ID가 들어 있는 속성 이름 확인

    # 2) 환경마다 에이전트 목록을 파일로 저장 (속성 이름은 1에서 확인한 것으로 바꾸기)
    foreach ($e in $envs) {
        $id = $e.<환경ID 속성>
        "===== $id =====" | Out-File .\agents-audit.txt -Append
        pac copilot list --environment $id | Out-File .\agents-audit.txt -Append
    }

    # 3) DLP 정책도 함께 확인
    pac admin dlp-policy list
    ```

    `pac copilot list`는 텍스트를 출력하므로 여기서는 파일에 그대로 모읍니다. 객체로 가공하려면 [Power Apps 관리 모듈](powerapps-admin.md#pa-phase2)처럼 객체를 돌려주는 도구가 편합니다.
