# Power Apps 관리 모듈

`Microsoft.PowerApps.Administration.PowerShell` 모듈 **하나만** 다루는 페이지입니다. 테넌트 전체의 환경·앱·플로·연결·DLP·테넌트 설정을 PowerShell **객체**로 조회하고 관리합니다.

| 항목 | 내용 |
|---|---|
| 정체 | PowerShell **모듈** (cmdlet 묶음) |
| 실행 환경 | **Windows PowerShell 5.1 전용** — PowerShell 7, macOS, Cloud Shell에서는 쓸 수 없음 |
| 결과 | **객체** → `Where-Object`, `Export-Csv`에 바로 연결 |
| 명령 형태 | `동사-명사` → `Get-AdminFlow -EnvironmentName <환경ID>` |
| 다른 도구 | 환경 수명주기·솔루션·에이전트 작업은 [PAC CLI 페이지](pac-cli.md) |

!!! tip "이 페이지 읽는 법"
    - **제목 박스를 누르면 펼쳐집니다.** 바깥 박스 = 기능 묶음, 안쪽 박스 = 명령 하나. 처음에는 모두 접혀 있습니다.
    - 오른쪽 목차는 **단계**(1~4단계), 아래 표는 **기능별 바로가기**입니다.
    - `<환경ID>`처럼 꺾쇠로 감싼 값은 직접 바꿔 넣는 자리입니다.
    - ⚠️ = 조회가 아니라 **변경·삭제**하는 명령입니다. 같은 대상을 먼저 `Get-` 명령으로 확인한 뒤 실행하세요.
    - **(추정)** = 공식 문서에서 확인하지 못한 내용입니다.

## 목차 — 기능으로 찾기

| 단계 | 하고 싶은 일 | 바로가기 |
|---|---|---|
| [1 준비](#pa-phase1) | 모듈이 무엇이고 어디서 도는지 | [모듈 이해](#pa-about) |
| | 설치·버전 확인·업데이트 | [Install-Module · Update-Module](#pa-install) |
| | 로그인 (대화형·서비스 주체) | [Add-PowerAppsAccount](#pa-login) |
| | 모르는 명령 찾기·도움말 | [Get-Command · Get-Help · Get-Member](#pa-discover) |
| | 결과가 너무 많을 때 | [결과 다루기 기본](#pa-output) |
| [2 조회](#pa-phase2) | 환경 목록·환경 ID | [Get-AdminPowerAppEnvironment](#pa-env) |
| | 앱 목록·소유자 | [Get-AdminPowerApp](#pa-app) |
| | 플로 목록·HTTP 액션 플로 | [Get-AdminFlow](#pa-flow) |
| | 연결·사용자 지정 커넥터 | [Get-AdminPowerAppConnection](#pa-conn) |
| | 라이선스·사용자 사용 현황 | [Get-AdminPowerAppLicenses](#pa-license) |
| | DLP·테넌트 설정 조회 | [Get-DlpPolicy · Get-TenantSettings](#pa-policy) |
| [3 변경 ⚠️](#pa-phase3) | 환경 만들기 | [New-AdminPowerAppEnvironment](#pa-env-create) |
| | 앱 소유자 변경·복구·삭제 | [Set-AdminPowerAppOwner](#pa-app-manage) |
| | 플로 끄기·공동 소유자 추가·삭제 | [Disable-AdminFlow · Set-AdminFlowOwnerRole](#pa-flow-manage) |
| | DLP 정책 변경·위반 연결 정리 | [New-DlpPolicy · Set-DlpPolicy](#pa-dlp) |
| | 테넌트 설정 변경 | [Set-TenantSettings](#pa-tenant) |
| [4 시나리오](#pa-phase4) | 환경별 앱·플로 인벤토리 | [① 인벤토리](#sc-inventory) |
| | 퇴사자 리소스 인계 | [② 퇴사자 인계](#sc-offboarding) |
| | HTTP 액션 플로 점검 → DLP | [③ HTTP 플로 점검](#sc-http) |
| | 앱을 'Everyone'과 공유하지 못하게 | [④ 공유 제한](#sc-share) |

---

<a id="pa-phase1"></a>

## 1단계 · 준비·로그인·명령 찾기

**Power Apps 관리 모듈**(`Microsoft.PowerApps.Administration.PowerShell`)을 설치하고 로그인한 뒤, 처음 보는 명령을 스스로 찾아 쓰는 방법까지 정리합니다.

**이 단계 바로가기** — [모듈 이해](#pa-about) · [설치·업데이트](#pa-install) · [로그인](#pa-login) · [명령 찾기](#pa-discover) · [결과 다루기 기본](#pa-output)

---

<a id="pa-about"></a>

??? abstract "모듈 이해 — 무엇이고 어디서 돌아가나"

    | 항목 | 내용 |
    |---|---|
    | 정체 | PowerShell 모듈. 설치하면 `.psd1`(설명서)·`.psm1`(함수)·`.dll`이 내 PC 모듈 폴더에 복사됨 |
    | 실행 환경 | **Windows PowerShell 5.x 전용**. .NET Framework 기반이라 PowerShell 6.0 이상(pwsh)과 호환되지 않음 |
    | 쓸 수 없는 곳 | PowerShell 7 창, macOS·Linux, Azure Cloud Shell(리눅스 + PowerShell 7) |
    | 명령 규칙 | 관리자용 명령은 이름에 `Admin`이 들어감 (`Get-AdminPowerApp`) |
    | 권한 | 관리자가 아니어도 실행은 되지만 **본인 소유 리소스만** 보임 |
    | 통신 대상 | 설치할 때만 PowerShell Gallery, 실행할 때는 Entra ID(로그인)와 Power Platform API |

    ```powershell
    # 지금 창이 5.1인지 확인 — Desktop 이면 5.1, Core 면 7
    $PSVersionTable.PSEdition
    $PSVersionTable.PSVersion
    ```

    !!! warning "필요한 관리 역할"
        테넌트 관리자, Power Platform 관리자, Dynamics 365 관리자 중 하나가 있어야 테넌트 전체를 조회할 수 있습니다.
        이 역할이 있어도 **Power Platform 관리 센터에 한 번도 로그인하지 않았다면** cmdlet이 권한 오류로 실패합니다.
        환경 관리자는 자신이 관리하는 환경만 봅니다.

<a id="pa-install"></a>

??? abstract "설치·업데이트"

    ??? example "Install-Module — 모듈 설치"

        **할 수 있는 일** — PowerShell Gallery에서 모듈을 내려받아 내 PC 모듈 폴더에 설치합니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-Name` (1번째 자리) | 설치할 모듈 이름 |
        | `-Scope CurrentUser` | 내 사용자 폴더에만 설치 → **PC 관리자 권한 불필요** |
        | `-Scope AllUsers` | 모든 사용자용(Program Files) → PC 관리자 권한 필요 |
        | `-AllowClobber` | 이름이 겹치는 명령이 있어도 설치 (메이커용 모듈 설치 시 사용) |

        ```powershell
        # 관리자용 모듈
        Install-Module -Name Microsoft.PowerApps.Administration.PowerShell -Scope CurrentUser
        # (선택) 메이커용 모듈
        Install-Module -Name Microsoft.PowerApps.PowerShell -AllowClobber -Scope CurrentUser
        ```

        저장소 신뢰 여부를 물으면 `A`(모두 예)를 입력합니다.

    ??? example "Get-Module · Update-Module — 버전 확인과 업데이트"

        ```powershell
        Get-Module -ListAvailable -Name Microsoft.PowerApps.Administration.PowerShell |
            Select-Object Name, Version, ModuleBase
        Update-Module -Name Microsoft.PowerApps.Administration.PowerShell
        ```

        `ModuleBase`가 실제로 설치된 폴더입니다. 5.1은 `문서\WindowsPowerShell\Modules\…` 아래에 설치됩니다.

    ??? tip "설치가 안 될 때 확인 순서"

        1. 5.1 창인지 확인 (`$PSVersionTable.PSEdition`)
        2. 회사 프록시·SSL 검사 장비 때문에 PowerShell Gallery 접속이 막혔는지 확인 (다른 네트워크에서 한 번 시도해 보면 빠르게 구분됨)
        3. 오래된 5.1은 TLS 1.2를 지정해야 할 수 있음

        ```powershell
        [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
        ```

<a id="pa-login"></a>

??? abstract "로그인 — Add-PowerAppsAccount"

    ??? example "Add-PowerAppsAccount — 대화형 로그인"

        **할 수 있는 일** — Entra ID로 로그인해 이후 cmdlet이 쓸 토큰을 받습니다. 로그인하지 않고 명령을 실행하면 로그인 창이 자동으로 뜹니다. 로그인 정보는 최대 8시간 동안 갱신됩니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-Endpoint` | 클라우드 지정. 기본값 `prod`. 그 외 `preview`, `usgov`, `usgovhigh`, `dod`, `china` 등 |
        | `-Username` / `-Password` | 계정을 직접 넘길 때 (MFA 환경에서는 대화형 로그인을 권장) |

        ```powershell
        Add-PowerAppsAccount -Endpoint prod
        ```

    ??? example "Add-PowerAppsAccount — 서비스 주체(앱 등록)로 로그인"

        **할 수 있는 일** — 사람 계정 대신 Entra 앱 등록의 클라이언트 ID와 비밀(또는 인증서)로 로그인합니다. 예약 실행 같은 무인 자동화에 씁니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-TenantID` | 테넌트 ID |
        | `-ApplicationId` | 앱 등록의 클라이언트 ID |
        | `-ClientSecret` | 클라이언트 비밀 |

        ```powershell
        Add-PowerAppsAccount -Endpoint prod -TenantID $tenantId -ApplicationId $appId -ClientSecret $secret
        ```

        !!! danger "비밀 값 관리"
            비밀 값을 스크립트나 `$PROFILE`에 그대로 적지 마세요. 서비스 주체는 Power Platform 관리 앱으로 미리 등록해야 합니다.

<a id="pa-discover"></a>

??? abstract "명령 찾기 — Get-Command · Get-Help · Get-Member"

    처음 보는 모듈은 **Get-Command로 찾기 → Get-Help로 예시 보기 → Get-Member로 결과 구조 보기** 순서로 익힙니다. 셋 다 조회만 하고 클라우드와 통신하지 않습니다.

    ??? example "Get-Command — 모듈 안의 명령 찾기"

        | 매개변수 | 설명 |
        |---|---|
        | `-Module` | 모듈 이름 (와일드카드 가능: `*PowerApps.Admin*`) |
        | `-Verb` / `-Noun` | 동사·명사로 검색 (`-Noun *Flow*`) |
        | `-Name` (1번째 자리) | 명령 이름. 실행하지 않고 정보만 조회 |

        ```powershell
        # 이 모듈의 명령 전체
        Get-Command -Module Microsoft.PowerApps.Administration.PowerShell
        # 플로 관련 조회 명령만
        Get-Command -Module *PowerApps.Admin* -Verb Get -Noun *Flow*
        # 이 명령은 Cmdlet인가 Function인가
        Get-Command Get-AdminFlow | Select-Object CommandType, Source, Version
        ```

    ??? example "Get-Help — 사용법과 예시"

        ```powershell
        Get-Help Get-AdminPowerAppEnvironment -Examples   # 예시만
        Get-Help Get-AdminPowerAppEnvironment -Detailed   # 매개변수 설명 포함
        Get-Help Get-AdminFlow -Parameter Filter          # 매개변수 하나만 (몇 번째 자리인지 등)
        ```

        `-` 다음에 **Tab**을 누르면 매개변수 이름이 차례로 완성됩니다.

    ??? example "Get-Member — 결과 객체의 속성 이름 확인"

        속성 이름은 모듈 버전에 따라 달라질 수 있으므로, 필터를 쓰기 전에 실제 이름을 확인합니다.

        ```powershell
        $flows = Get-AdminFlow -EnvironmentName <환경ID>
        $flows[0] | Get-Member -MemberType NoteProperty
        ```

<a id="pa-output"></a>

??? abstract "결과 다루기 기본 — 많이 나올 때"

    | 하고 싶은 일 | 쓰는 법 |
    |---|---|
    | 실행 중 멈추기 | `Ctrl + C` (조회 명령은 중단해도 영향 없음) |
    | 앞의 몇 개만 | 파이프 뒤에 `Select-Object -First 10` |
    | 한 번 조회해서 여러 번 쓰기 | `$flows = Get-AdminFlow` → `$flows.Count` (재통신 없음) |
    | 필요한 열만 | 파이프 뒤에 `Select-Object DisplayName, EnvironmentName` |
    | 조건으로 거르기 | 파이프 뒤에 `Where-Object { $_.DisplayName -like "*테스트*" -and $_.Enabled }` |
    | Excel로 보기 | 파이프 뒤에 `Export-Csv .\result.csv -NoTypeInformation -Encoding UTF8` |

    !!! tip "비교 연산자"
        `==`, `>` 대신 `-eq`, `-gt`, `-lt`, `-like`를 씁니다. `>`는 **파일 저장** 기호라서 비교에 쓰면 파일이 만들어집니다.

---

<a id="pa-phase2"></a>

## 2단계 · 조회 — 인벤토리

테넌트에 무엇이 있는지 **읽기만** 하는 명령입니다. 모두 `Get-`으로 시작하므로 실행해도 리소스는 바뀌지 않습니다.
조회 결과의 ID(`EnvironmentName`, `AppName`, `FlowName`)는 [3단계 변경 명령](#pa-phase3)의 입력값이 됩니다.

**이 단계 바로가기** — [환경](#pa-env) · [앱](#pa-app) · [플로](#pa-flow) · [연결·커넥터](#pa-conn) · [라이선스·사용자](#pa-license) · [정책·테넌트 설정](#pa-policy)

### 한눈에 보기

| 명령 | 하는 일 | 주요 매개변수 |
|---|---|---|
| `Get-AdminPowerAppEnvironment` | 환경 목록·환경 ID | `-Default`, `-EnvironmentName`, `-Filter` |
| `Get-AdminPowerApp` | 캔버스 앱 목록·소유자 | `-EnvironmentName`, `-Owner`, `-AppName` |
| `Get-AdminDeletedPowerAppsList` | 삭제된 앱(28일 이내) | `-EnvironmentName` |
| `Get-AdminFlow` | 플로 목록 | `-EnvironmentName`, `-CreatedBy`, `-FlowName` |
| `Get-AdminFlowOwnerRole` | 플로 소유자·권한 | `-EnvironmentName`, `-FlowName` |
| `Get-AdminFlowWithHttpAction` | HTTP 액션을 쓰는 플로 | `-EnvironmentName` |
| `Get-AdminPowerAppConnection` | 연결 목록 | 환경을 파이프로 전달 |
| `Get-AdminPowerAppConnector` | 사용자 지정 커넥터 | — |
| `Get-AdminPowerAppLicenses` | 라이선스 할당 CSV | `-OutputFilePath` |
| `Get-DlpPolicy` | 데이터 정책(DLP) | — |
| `Get-TenantSettings` | 테넌트 설정 | — |

!!! note "이름(Name)과 표시 이름(DisplayName)"
    이 모듈에서 `EnvironmentName`, `AppName`, `FlowName`은 **고유 ID(GUID)** 이고, 사람이 읽는 이름은 `DisplayName`입니다. 이름만 보고 반대로 생각하기 쉬우니 주의하세요.

---

<a id="pa-env"></a>

??? abstract "환경 조회"

    ??? example "Get-AdminPowerAppEnvironment — 환경 목록과 환경 ID"

        **할 수 있는 일** — 내가 관리자인 환경(테넌트 관리자는 전체)의 목록과 상세 정보를 가져옵니다. 다른 명령에 넣을 **환경 ID를 얻는 출발점**입니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-Filter` (1번째 자리) | 표시 이름 검색, 와일드카드 가능 (`*Dev*`) |
        | `-EnvironmentName` | 특정 환경 ID 하나만 |
        | `-Default` | 기본(Default) 환경만 |
        | `-CreatedBy` | 만든 사람(이메일 또는 개체 ID)으로 제한 |
        | `-EnvironmentSku` | 환경 유형으로 제한 |
        | `-Capacity` | 용량 정보 포함 |
        | `-GetGenerativeAiSettings` | 생성형 AI 설정 포함 |

        ```powershell
        # 이름과 ID만
        Get-AdminPowerAppEnvironment | Select-Object DisplayName, EnvironmentName

        # 기본 환경의 ID를 변수에 담기 (기본 환경 ID는 Default-<테넌트ID> 형태)
        $defaultEnv = (Get-AdminPowerAppEnvironment -Default).EnvironmentName

        # 이름으로 골라 ID 얻기
        $envId = (Get-AdminPowerAppEnvironment "*Dev*").EnvironmentName
        ```

        **이어서 쓰는 명령** → [앱 조회](#pa-app) · [플로 조회](#pa-flow) · [연결 조회](#pa-conn)

    ??? example "Get-AdminPowerAppEnvironmentLocations — 만들 수 있는 지역"

        환경을 만들 때 `-LocationName`에 넣을 값을 확인합니다.

        ```powershell
        Get-AdminPowerAppEnvironmentLocations
        ```

        **이어서 쓰는 명령** → [환경 만들기 ⚠️](#pa-env-create)

<a id="pa-app"></a>

??? abstract "앱 조회"

    ??? example "Get-AdminPowerApp — 캔버스 앱 목록과 소유자"

        **할 수 있는 일** — 환경의 캔버스 앱 목록, 앱 ID(`AppName`), 소유자, 생성일 등을 가져옵니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-Filter` (1번째 자리) | 표시 이름 검색, 와일드카드 가능 |
        | `-EnvironmentName` | 특정 환경으로 제한 (`-AppName`과 함께 쓸 때 필수) |
        | `-Owner` | 소유자로 제한 — 이메일 또는 Entra 개체 ID |
        | `-AppName` | 특정 앱 ID 하나만 |

        ```powershell
        # 환경 하나의 앱
        Get-AdminPowerApp -EnvironmentName $envId | Select-Object DisplayName, AppName

        # 소유자별 앱 개수 (Learn 예시)
        Get-AdminPowerApp | Select-Object -ExpandProperty Owner |
            Select-Object -ExpandProperty displayname | Group-Object

        # 특정 사용자가 소유한 앱
        Get-AdminPowerApp -Owner <사용자 이메일 또는 개체ID>
        ```

        **이어서 쓰는 명령** → [앱 소유자 변경 ⚠️](#pa-app-manage)

    ??? example "Get-AdminDeletedPowerAppsList — 복구 가능한 삭제 앱"

        삭제 후 **28일 이내**의 캔버스 앱만 보입니다. 여기에 없는 앱은 복구할 수 없습니다.

        ```powershell
        Get-AdminDeletedPowerAppsList -EnvironmentName $envId
        ```

        **이어서 쓰는 명령** → [삭제 앱 복구 ⚠️](#pa-app-manage)

<a id="pa-flow"></a>

??? abstract "플로 조회"

    ??? example "Get-AdminFlow — 플로 목록"

        **할 수 있는 일** — 클라우드 플로 목록과 플로 ID(`FlowName`)를 가져옵니다. 테넌트 관리자가 아무 조건 없이 실행하면 **전체 환경을 훑기 때문에 매우 많이 나옵니다** → 환경을 지정하세요.

        | 매개변수 | 설명 |
        |---|---|
        | `-Filter` (1번째 자리) | 표시 이름 검색, 와일드카드 가능 (`*승인*`) |
        | `-EnvironmentName` | 특정 환경으로 제한 |
        | `-CreatedBy` | 만든 사람 — **Entra 개체 ID만** 가능 |
        | `-FlowName` | 특정 플로 ID 하나만 |
        | `-IncludeDeleted $true` | 일시 삭제(soft-delete)된 플로 포함 |

        ```powershell
        $flows = Get-AdminFlow -EnvironmentName $envId     # 한 번만 통신
        $flows.Count
        $flows | Select-Object -First 10 DisplayName, FlowName, Enabled

        # 전체를 CSV로 (Learn 예시)
        Get-AdminFlow | Export-Csv -Path .\FlowExport.csv -NoTypeInformation -Encoding UTF8
        ```

        **이어서 쓰는 명령** → [플로 소유자 확인](#pa-flow) · [플로 끄기·공동 소유자 추가 ⚠️](#pa-flow-manage)

    ??? example "Get-AdminFlowOwnerRole — 플로 소유자와 권한"

        ```powershell
        Get-AdminFlowOwnerRole -EnvironmentName $envId -FlowName <플로ID>
        ```

        | 매개변수 | 설명 |
        |---|---|
        | `-EnvironmentName` | 환경 ID |
        | `-FlowName` | 플로 ID (표시 이름 아님) |

    ??? example "Get-AdminFlowWithHttpAction — HTTP 액션을 쓰는 플로"

        **할 수 있는 일** — 외부 주소로 HTTP 요청을 보내는 플로를 찾습니다. 데이터 유출 점검의 출발점입니다.

        ```powershell
        Get-AdminFlowWithHttpAction -EnvironmentName $envId
        ```

        **이어서 쓰는 명령** → [시나리오: HTTP 액션 플로 점검](#sc-http)

    ??? example "Get-AdminFlowUserDetails — 사용자의 플로 사용 정보"

        `-UserId`는 사용자의 **Entra 개체 ID**입니다.

        ```powershell
        Get-AdminFlowUserDetails -UserId $Global:currentSession.userId   # 현재 로그인 사용자
        ```

<a id="pa-conn"></a>

??? abstract "연결·커넥터 조회"

    ??? example "Get-AdminPowerAppConnection — 연결 목록"

        **할 수 있는 일** — 환경의 API 연결(사용자가 커넥터에 로그인해 만든 연결) 목록을 가져옵니다. 환경 객체를 **파이프로 넘겨** 쓸 수 있습니다.

        ```powershell
        # 기본 환경의 연결 (Learn 예시)
        Get-AdminPowerAppEnvironment -Default | Get-AdminPowerAppConnection
        ```

    ??? example "Get-AdminPowerAppConnector — 사용자 지정 커넥터"

        테넌트의 사용자 지정 커넥터 목록입니다.

        ```powershell
        Get-AdminPowerAppConnector
        ```

        !!! warning "알려진 제한"
            **솔루션 안에 있는 사용자 지정 커넥터는 이 명령에 나오지 않습니다.**

<a id="pa-license"></a>

??? abstract "라이선스·사용자 조회"

    ??? example "Get-AdminPowerAppLicenses — 라이선스 할당 내보내기"

        **할 수 있는 일** — Power Apps·Power Automate 라이선스 할당(셀프 가입·체험판 포함)을 CSV로 저장합니다. 내부 체험판처럼 M365 관리 센터에 안 보이는 플랜도 나옵니다.

        ```powershell
        Get-AdminPowerAppLicenses -OutputFilePath .\licenses.csv
        ```

        !!! warning "결과 해석 주의"
            Power Platform 서비스에 **한 번이라도 접속한 사용자만** 포함됩니다. 라이선스 변경은 최대 7일 늦게 반영될 수 있습니다.

    ??? example "Get-AdminPowerAppsUserDetails — 사용자 한 명의 사용 정보"

        ```powershell
        Get-AdminPowerAppsUserDetails -OutputFilePath .\userDetails.txt -UserPrincipalName <사용자 UPN>
        ```

        같은 이름의 파일이 있으면 덮어씁니다.

<a id="pa-policy"></a>

??? abstract "정책·테넌트 설정 조회"

    ??? example "Get-DlpPolicy — 데이터 정책(DLP) 목록"

        ```powershell
        $policies = Get-DlpPolicy
        $policies | Get-Member     # 구조 확인 후 필요한 속성 선택
        ```

        !!! warning "알려진 제한"
            PowerShell로 본 정책의 커넥터 표시 이름은 정책을 만들었거나 마지막으로 이동한 시점의 이름입니다. 기본 그룹에 새로 추가된 커넥터는 나오지 않을 수 있습니다.

        **이어서 쓰는 명령** → [DLP 변경 ⚠️](#pa-dlp)

    ??? example "Get-PowerAppDlpPolicyExemptResources — 정책 예외 리소스"

        ```powershell
        Get-PowerAppDlpPolicyExemptResources -TenantId <테넌트ID> -PolicyName <정책ID>
        ```

    ??? example "Get-TenantSettings — 테넌트 설정"

        ```powershell
        $settings = Get-TenantSettings
        # 메이커가 앱을 '조직 전체(Everyone)'와 공유하지 못하게 막았는지
        $settings.PowerPlatform.PowerApps.disableShareWithEveryone
        ```

        **이어서 쓰는 명령** → [테넌트 설정 변경 ⚠️](#pa-tenant)

    ??? example "Get-AllowedConsentPlans — 셀프 체험판 허용 여부"

        사용자가 스스로 체험판·개발자 플랜을 받을 수 있는지 확인합니다.

        ```powershell
        Get-AllowedConsentPlans
        ```

    ??? example "Get-AdminPowerAppSharepointFormEnvironment — SharePoint 사용자 지정 양식 저장 환경"

        한 번도 지정하지 않았다면 기본 환경이 나옵니다.

        ```powershell
        Get-AdminPowerAppSharepointFormEnvironment
        ```

---

<a id="pa-phase3"></a>

## 3단계 · 변경 — 거버넌스 ⚠️

리소스를 **만들고, 바꾸고, 끄고, 지우는** 명령입니다. 실행 전에 [2단계 조회 명령](#pa-phase2)으로 대상 ID를 확인하고, 운영 환경에서는 변경 기록(무엇을 언제 바꿨는지)을 남기세요.

**이 단계 바로가기** — [환경 만들기](#pa-env-create) · [앱 관리](#pa-app-manage) · [플로 관리](#pa-flow-manage) · [DLP·데이터 정책](#pa-dlp) · [테넌트 설정](#pa-tenant)

### 한눈에 보기

| 명령 | 하는 일 | 되돌리기 |
|---|---|---|
| `New-AdminPowerAppEnvironment` | 환경 만들기 | 환경 삭제 |
| `Set-AdminPowerAppOwner` | 앱 소유자 변경 (기존 소유자는 보기 권한으로) | 다시 소유자 변경 |
| `Remove-AdminPowerApp` | 앱 삭제 | 28일 이내 `Get-AdminRecoverDeletedPowerApp` |
| `Disable-AdminFlow` / `Enable-AdminFlow` | 플로 끄기 / 켜기 | 반대 명령 |
| `Set-AdminFlowOwnerRole` | 플로에 사용자·그룹 권한 추가 | `Remove-AdminFlowOwnerRole` |
| `Remove-AdminFlow` | 플로 삭제 | 제한적 |
| `New-/Set-/Remove-DlpPolicy` | 데이터 정책 관리 | 정책 수정 |
| `Start-DLPEnforcementOnConnections…` | 정책 위반 연결을 사용 중지 | 정책 수정 후 다시 실행 |
| `Set-TenantSettings` | 테넌트 설정 변경 | 이전 값으로 다시 설정 |

!!! danger "변경 전 습관"
    1. 같은 조건으로 `Get-` 명령을 먼저 실행해 **대상 개수와 목록**을 확인합니다.
    2. 결과를 `Export-Csv`로 저장해 둡니다(되돌릴 때 근거).
    3. 반복문으로 여러 개를 바꿀 때는 **한 건만 먼저** 실행해 결과를 확인합니다.

---

<a id="pa-env-create"></a>

??? abstract "환경 만들기"

    ??? example "New-AdminPowerAppEnvironment — 환경 생성 ⚠️"

        **할 수 있는 일** — 새 환경을 만듭니다. `-ProvisionDatabase`를 붙이면 Dataverse 데이터베이스까지 함께 만듭니다.

        | 매개변수 | 필수 | 설명 |
        |---|---|---|
        | `-DisplayName` | | 환경 표시 이름 |
        | `-LocationName` | ✅ | 지역. 값은 `Get-AdminPowerAppEnvironmentLocations`로 확인 |
        | `-EnvironmentSku` | ✅ | 유형: `Trial`, `Sandbox`, `Production`, `Developer`, `Teams`, `SubscriptionBasedTrial` |
        | `-ProvisionDatabase` | | Dataverse 함께 생성 (스위치). 쓰면 아래 두 값이 필수 |
        | `-LanguageName` | (DB 생성 시) | 언어. `Get-AdminPowerAppCdsDatabaseLanguages`로 확인 |
        | `-CurrencyName` | (DB 생성 시) | 통화. `Get-AdminPowerAppCdsDatabaseCurrencies`로 확인 |
        | `-DomainName` | | 환경 URL에 들어갈 도메인 |
        | `-SecurityGroupId` | | 환경 접근을 제한할 Entra 보안 그룹 개체 ID |
        | `-Description` | | 용도 설명 |
        | `-WaitUntilFinished` | | 기본 `$true` — 생성이 끝날 때까지 기다림 |

        ```powershell
        # Learn 예시: 아시아 지역 Production 환경
        New-AdminPowerAppEnvironment -DisplayName 'Asia Dev' -Location asia -EnvironmentSku Production
        ```

        **이어서 쓰는 명령** → [환경 조회로 생성 확인](#pa-env) · PAC CLI로 [보안 역할 할당](pac-cli.md#pac-env-access)

<a id="pa-app-manage"></a>

??? abstract "앱 관리"

    ??? example "Set-AdminPowerAppOwner — 앱 소유자 변경 ⚠️"

        **할 수 있는 일** — 캔버스 앱의 소유자를 바꿉니다. **기존 소유자는 '보기 가능' 권한으로 바뀝니다.** 퇴사자 앱 인계에 씁니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-AppName` | 앱 ID (표시 이름 아님) |
        | `-AppOwner` | 새 소유자의 Entra 개체 ID |
        | `-EnvironmentName` | 환경 ID |

        ```powershell
        # 현재 로그인한 나를 소유자로 (Learn 예시)
        Set-AdminPowerAppOwner -AppName <앱ID> -AppOwner $Global:currentSession.userId -EnvironmentName <환경ID>
        ```

        **이어서 쓰는 명령** → [시나리오: 퇴사자 리소스 인계](#sc-offboarding)

    ??? example "Get-AdminRecoverDeletedPowerApp — 삭제한 앱 복구 ⚠️"

        [Get-AdminDeletedPowerAppsList](#pa-app)에 보이는 앱(삭제 후 28일 이내)만 복구됩니다. 이름은 `Get-`이지만 **복구를 실행**하는 명령입니다.

        ```powershell
        Get-AdminRecoverDeletedPowerApp -AppName <앱ID> -EnvironmentName <환경ID>
        ```

    ??? example "Remove-AdminPowerApp — 앱 삭제 ⚠️"

        ```powershell
        Get-Help Remove-AdminPowerApp -Examples     # 실행 전 매개변수 확인
        ```

        삭제 후 28일 안에는 위 복구 명령으로 되살릴 수 있습니다.

    ??? example "Set-AdminPowerAppAsFeatured · Set-AdminPowerAppAsHero — 모바일 앱 목록 상단 고정"

        추천(Featured) 앱은 Power Apps 모바일 목록 위쪽에 모이고, 히어로(Hero) 앱은 맨 위 한 개입니다. 히어로로 지정하려면 먼저 추천 앱이어야 합니다.

        ```powershell
        Set-AdminPowerAppAsFeatured -AppName <앱ID>
        Get-AdminPowerApp '<앱 표시 이름>' | Set-AdminPowerAppAsHero    # 파이프로 전달
        ```

<a id="pa-flow-manage"></a>

??? abstract "플로 관리"

    ??? example "Disable-AdminFlow · Enable-AdminFlow — 플로 끄기·켜기 ⚠️"

        **할 수 있는 일** — 플로를 중지하거나 다시 켭니다. 문제 플로를 **삭제하기 전에 먼저 끄는** 용도로 좋습니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-EnvironmentName` | 환경 ID |
        | `-FlowName` | 플로 ID |

        ```powershell
        Disable-AdminFlow -EnvironmentName <환경ID> -FlowName <플로ID>
        Enable-AdminFlow  -EnvironmentName <환경ID> -FlowName <플로ID>
        ```

        두 매개변수 모두 **속성 이름으로 파이프 입력**을 받으므로, 조회 결과를 바로 넘길 수도 있습니다(한 건으로 먼저 확인 권장).

    ??? example "Set-AdminFlowOwnerRole — 플로에 사용자·그룹 권한 추가 ⚠️"

        **할 수 있는 일** — 사용자나 보안 그룹을 플로의 공동 소유자(편집) 또는 보기 권한자로 추가합니다.

        | 매개변수 | 설명 |
        |---|---|
        | `-EnvironmentName` | 환경 ID |
        | `-FlowName` | 플로 ID |
        | `-PrincipalType` | `User` 또는 `Group`(보안 그룹) |
        | `-PrincipalObjectId` | 사용자·그룹의 Entra 개체 ID |
        | `-RoleName` | `CanEdit`(공동 소유자) 또는 `CanView` |

        ```powershell
        Set-AdminFlowOwnerRole -EnvironmentName <환경ID> -FlowName <플로ID> `
            -PrincipalType Group -PrincipalObjectId <그룹 개체ID> -RoleName CanEdit
        ```

        되돌릴 때는 `Remove-AdminFlowOwnerRole`을 씁니다(`Get-Help`로 매개변수 확인).

    ??? example "Remove-AdminFlow — 플로 삭제 ⚠️"

        ```powershell
        Get-Help Remove-AdminFlow -Examples
        ```

        먼저 `Disable-AdminFlow`로 끄고 영향이 없는지 지켜본 뒤 삭제하는 순서를 권장합니다.

    ??? example "Add-AdminFlowsToSolution — 솔루션 밖 플로를 솔루션으로 옮기기 ⚠️"

        환경의 비솔루션 플로를 Dataverse 솔루션으로 옮깁니다. 매개변수로 특정 플로만, 특정 솔루션으로, 한 번에 몇 개씩 옮길지 정할 수 있습니다.

        ```powershell
        Add-AdminFlowsToSolution -EnvironmentName <환경ID>
        Get-Help Add-AdminFlowsToSolution -Detailed
        ```

<a id="pa-dlp"></a>

??? abstract "DLP·데이터 정책"

    ??? example "New-DlpPolicy · Set-DlpPolicy · Remove-DlpPolicy — 정책 관리 ⚠️"

        | 명령 | 하는 일 |
        |---|---|
        | `New-DlpPolicy` | 로그인한 관리자의 테넌트에 새 데이터 정책 생성 |
        | `Set-DlpPolicy` | 정책 표시 이름 등 수정 |
        | `Remove-DlpPolicy` | 정책 삭제 |

        ```powershell
        Get-Help New-DlpPolicy -Examples
        ```

        !!! tip "실무 팁"
            커넥터 그룹(비즈니스·비즈니스 외·차단)을 처음 설계할 때는 관리 센터 화면이 편합니다. PowerShell은 **현재 상태를 보고서로 뽑거나, 같은 설정을 여러 번 반복할 때** 강합니다.

    ??? example "New-/Set-/Remove-PowerAppDlpPolicyExemptResources — 특정 앱·플로를 정책 예외로 ⚠️"

        예외 처리에는 테넌트 ID, 정책 ID, 리소스 ID와 유형이 필요합니다. 리소스 ID와 유형은 메이커 모듈의 `Get-PowerApp`, `Get-Flow` 결과의 `Internal.id`, `Internal.type`에서 가져옵니다.

        ```powershell
        $flow = Get-Flow -FlowName <플로ID>
        $exempt = [pscustomobject]@{
            exemptResources = @([pscustomobject]@{ id = $flow.Internal.id; type = $flow.Internal.type })
        }
        New-PowerAppDlpPolicyExemptResources -TenantId <테넌트ID> -PolicyName <정책ID> -NewDlpPolicyExemptResources $exempt
        ```

    ??? example "Start-DLPEnforcementOnConnectionsInEnvironment — 위반 연결 정리 ⚠️"

        **할 수 있는 일** — 정책을 바꾼 뒤 **이미 만들어져 있던 연결**에 정책을 적용합니다. 위반 연결은 사용 중지되고, 더 이상 위반이 아닌 연결은 다시 켜집니다.

        ```powershell
        Start-DLPEnforcementOnConnectionsInEnvironment -EnvironmentName <환경ID>
        Start-DLPEnforcementOnConnectionsInTenant          # 테넌트 전체
        ```

        !!! danger "영향 범위"
            사용 중인 앱·플로가 즉시 멈출 수 있습니다. 환경 단위로 먼저 실행하고 결과를 확인한 뒤 확대하세요.

<a id="pa-tenant"></a>

??? abstract "테넌트 설정"

    ??? example "Set-TenantSettings — 테넌트 설정 변경 ⚠️"

        **할 수 있는 일** — `Get-TenantSettings`로 받은 설정 객체를 고친 뒤 통째로 다시 보냅니다.

        ```powershell
        # 메이커의 'Everyone(조직 전체)' 앱 공유 막기 (Learn 예시)
        $settings = Get-TenantSettings
        $settings.powerPlatform.powerApps.disableShareWithEveryone = $true
        Set-TenantSettings -RequestBody $settings
        ```

        `true`면 관리자 역할만 Everyone과 공유할 수 있습니다. 보안 그룹 공유는 크기와 관계없이 계속 가능합니다.

    ??? example "Remove-AllowedConsentPlans · Add-AllowedConsentPlans — 셀프 체험판 막기·허용 ⚠️"

        ```powershell
        Remove-AllowedConsentPlans -Types "Internal"   # 사용자가 스스로 받는 체험판·개발자 플랜 차단
        ```

        관리자가 대신 할당하는 것은 계속 가능합니다. signup.microsoft.com을 통한 셀프 가입까지 막으려면 Entra 쪽 설정(`Update-MgPolicyAuthorizationPolicy -AllowedToSignUpEmailBasedSubscriptions`)도 함께 조정합니다.

    ??? example "Set-/Reset-AdminPowerAppSharepointFormEnvironment — SharePoint 양식 저장 환경 ⚠️"

        새로 만드는 SharePoint 사용자 지정 양식이 저장될 환경(**프로덕션 환경만 가능**)을 지정합니다. 기존 양식은 옮겨지지 않고, 지정한 환경을 지우면 그 안의 양식도 함께 삭제됩니다.

        ```powershell
        Set-AdminPowerAppSharepointFormEnvironment -EnvironmentName <환경ID>
        Reset-AdminPowerAppSharepointFormEnvironment    # 기본 환경으로 되돌림
        ```

---

<a id="pa-phase4"></a>

## 4단계 · 시나리오 — 명령 이어 붙이기

앞 단계의 명령을 **실제 업무 흐름 순서**로 이어 붙인 예시입니다. 각 시나리오는 *조회 → 확인 → 변경* 순서를 지킵니다.

**이 단계 바로가기** — [① 환경별 앱·플로 인벤토리](#sc-inventory) · [② 퇴사자 리소스 인계](#sc-offboarding) · [③ HTTP 액션 플로 점검](#sc-http) · [④ Everyone 공유 막기](#sc-share)

!!! note "공통 준비"
    Windows PowerShell **5.1** 창에서 실행합니다. 각 시나리오는 `Add-PowerAppsAccount -Endpoint prod`로 로그인했다고 가정합니다.

---

<a id="sc-inventory"></a>

??? abstract "① 환경별 앱·플로 인벤토리 — 조회만, 안전"

    **상황** — "우리 테넌트에 환경마다 앱과 플로가 몇 개씩 있나?"를 보고서로 만들고 싶다.

    **흐름** — [환경 조회](#pa-env) → 환경마다 [앱](#pa-app)·[플로](#pa-flow) 조회 → 표로 합치기 → CSV

    ```powershell
    # 1) 환경 목록 (한 번만 통신해서 변수에 저장)
    $envs = Get-AdminPowerAppEnvironment

    # 2) 환경마다 앱·플로 개수 세기
    $report = foreach ($e in $envs) {
        $apps  = Get-AdminPowerApp -EnvironmentName $e.EnvironmentName
        $flows = Get-AdminFlow     -EnvironmentName $e.EnvironmentName
        [pscustomobject]@{
            Environment   = $e.DisplayName
            EnvironmentId = $e.EnvironmentName
            Apps          = @($apps).Count
            Flows         = @($flows).Count
        }
    }

    # 3) 화면 확인 → CSV 저장 (UTF8: Excel에서 한글이 깨지지 않음)
    $report | Sort-Object Flows -Descending | Format-Table
    $report | Export-Csv .\inventory.csv -NoTypeInformation -Encoding UTF8
    ```

    ??? tip "코드 읽는 법"

        | 부분 | 뜻 |
        |---|---|
        | `foreach ($e in $envs) { … }` | 환경을 하나씩 꺼내 `$e`에 담고 반복 |
        | `[pscustomobject]@{ … }` | 보고서 한 줄(열 이름 = 값)을 만드는 문법 |
        | `$report = foreach …` | 반복문이 내보낸 줄들을 모두 `$report`에 모음 |
        | `@($apps).Count` | 결과가 0개·1개여도 개수가 정확히 나오도록 배열로 감쌈 |

    **확장 아이디어** — `Get-AdminFlow` 결과에서 `Enabled`가 `False`인 플로 수, 최근 수정일이 90일 넘은 플로 수를 열로 추가해 정리 대상을 뽑을 수 있습니다(속성 이름은 `Get-Member`로 먼저 확인).

<a id="sc-offboarding"></a>

??? abstract "② 퇴사자 리소스 인계 — 조회 후 변경 ⚠️"

    **상황** — 퇴사 예정자가 만든 앱과 플로가 멈추지 않도록 인수자에게 넘기고 싶다.

    **흐름** — 소유 [앱](#pa-app)·[플로](#pa-flow) 찾기 → 목록 저장 → [앱 소유자 변경](#pa-app-manage) → [플로 공동 소유자 추가](#pa-flow-manage)

    ```powershell
    # 0) 두 사람의 Entra 개체 ID (Entra 관리 센터 > 사용자 > 개체 ID)
    $leaverId = "<퇴사자 개체ID>"
    $newOwner = "<인수자 개체ID>"

    # 1) 조회 — 무엇이 몇 개인지
    $apps  = Get-AdminPowerApp -Owner $leaverId
    $flows = Get-AdminFlow -CreatedBy $leaverId
    "앱 {0}개, 플로 {1}개" -f @($apps).Count, @($flows).Count

    # 2) 근거 저장
    $apps  | Select-Object DisplayName, AppName, EnvironmentName  | Export-Csv .\leaver-apps.csv  -NoTypeInformation -Encoding UTF8
    $flows | Select-Object DisplayName, FlowName, EnvironmentName | Export-Csv .\leaver-flows.csv -NoTypeInformation -Encoding UTF8

    # 3) 앱 소유자 변경 — 기존 소유자는 '보기 가능'으로 바뀜
    foreach ($a in $apps) {
        Set-AdminPowerAppOwner -AppName $a.AppName -AppOwner $newOwner -EnvironmentName $a.EnvironmentName
    }

    # 4) 플로에 인수자를 공동 소유자로 추가
    foreach ($f in $flows) {
        Set-AdminFlowOwnerRole -EnvironmentName $f.EnvironmentName -FlowName $f.FlowName `
            -PrincipalType User -PrincipalObjectId $newOwner -RoleName CanEdit
    }
    ```

    !!! warning "남는 문제"
        플로 안의 **연결(커넥터 로그인)** 은 여전히 퇴사자 계정일 수 있습니다. 계정이 비활성화되면 플로가 실패하므로, 인수자가 플로를 열어 연결을 자기 계정으로 바꿔야 합니다.

<a id="sc-http"></a>

??? abstract "③ HTTP 액션 플로 점검 → DLP 확인 → 위반 연결 정리 ⚠️"

    **상황** — 외부로 데이터를 보낼 수 있는 HTTP 액션 플로를 파악하고, 정책을 강화한 뒤 기존 연결에도 적용하고 싶다.

    **흐름** — [HTTP 플로 찾기](#pa-flow) → [DLP 정책 확인](#pa-policy) → (관리 센터에서 정책 수정) → [위반 연결 정리](#pa-dlp)

    ```powershell
    # 1) 점검할 환경
    $envId = (Get-AdminPowerAppEnvironment -Default).EnvironmentName

    # 2) HTTP 액션 플로 목록 저장
    Get-AdminFlowWithHttpAction -EnvironmentName $envId |
        Export-Csv .\http-flows.csv -NoTypeInformation -Encoding UTF8

    # 3) 현재 데이터 정책 확인
    Get-DlpPolicy | Get-Member

    # 4) 정책을 수정한 뒤, 기존 연결에 적용 (위반 연결 사용 중지)
    Start-DLPEnforcementOnConnectionsInEnvironment -EnvironmentName $envId
    ```

    !!! danger "4번은 운영 영향이 큽니다"
        사용 중인 플로가 즉시 멈출 수 있으니 2번 목록의 담당자에게 먼저 알리고 실행하세요.

<a id="sc-share"></a>

??? abstract "④ 앱을 'Everyone'과 공유하지 못하게 막기 ⚠️"

    **흐름** — [설정 조회](#pa-policy) → [설정 변경](#pa-tenant) → 다시 조회로 확인

    ```powershell
    $settings = Get-TenantSettings
    $settings.powerPlatform.powerApps.disableShareWithEveryone          # 변경 전 값 기록
    $settings.powerPlatform.powerApps.disableShareWithEveryone = $true
    Set-TenantSettings -RequestBody $settings
    (Get-TenantSettings).powerPlatform.powerApps.disableShareWithEveryone   # True 확인
    ```
