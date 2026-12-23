# CMR 앱 공유 현황 조회 — `ms app share list`

!!! abstract "한 줄 요약"
    Copilot Managed Runtime(CMR) 앱이 **누구(사용자·그룹)에게 어떤 권한(play/edit/test)으로 공유됐는지**는 CMR CLI의 `ms app share list --json`으로 조회할 수 있습니다. 다만 **앱 목록 조회 범위가 로그인 계정 기준**이라, 테넌트 전체 점검에는 별도 설정이 필요합니다.

| 항목 | 내용 |
|---|---|
| 도구 | CMR CLI (`@microsoft/cmr-cli`, 실행 명령은 `ms`) — npm으로 설치하는 **외부 프로그램** |
| 확인 기준 | CLI v1.2.0, 2026년 12월 |
| 활용 | 앱별 공유 현황 수집 → 관리자용 공유 현황 대시보드·정기 점검 |
| 참고 문서 | [Copilot Managed Runtime CLI command reference](https://learn.microsoft.com/en-us/copilot/managed-runtime/developer/apps/ms-cli-command-reference) |

## 1. 조회 명령

```bash
ms app share list --app <앱ID> --environment-id <환경ID> --access play --json
```

| 매개변수 | 의미 |
|---|---|
| `--app` | 조회할 앱 ID |
| `--environment-id` | 앱이 있는 환경 ID |
| `--access` | `play`(실행) · `edit`(편집) · `test`(테스트) — **권한별로 따로 조회** |
| `--json` | 결과를 JSON 한 덩어리로 출력 (스크립트에서 필수, 모든 명령 공통 플래그) |

같은 그룹의 관련 명령:

| 명령 | 하는 일 |
|---|---|
| `ms app list` | 접근 가능한 앱 목록 (앱 ID 확인) |
| `ms app share` / `ms app unshare` | 공유 부여 / 회수 |
| `ms app share link list` | 테넌트 전체 공유 링크 목록 |

## 2. 결과 읽는 법

??? example "실제 결과 예시 (값은 가림)"
    ```json
    {
      "success": true,
      "appName": "<앱ID>",
      "access": "play",
      "repoType": "native",
      "results": [
        {
          "scope": "app",
          "roleDefinitionName": "MicrosoftAppReader",
          "unclassifiedCount": 0,
          "value": [
            {
              "roleAssignmentId": "<생략>",
              "scope": "/tenants/<테넌트ID>/environments/<환경ID>/repositories/<리포지토리ID>/microsoftapps/<앱ID>",
              "principalType": "User",
              "principalObjectId": "<생략>",
              "roleDefinitionId": "<생략>",
              "roleDefinitionName": "MicrosoftAppReader",
              "createdByPrincipalType": "User",
              "createdByPrincipalObjectId": "<생략>",
              "createdOn": "2026-12-21T08:22:13.5652622Z",
              "principalEmail": "<사용자 이메일>"
            },
            {
              "principalType": "Group",
              "principalObjectId": "<생략>",
              "roleDefinitionName": "MicrosoftAppReader",
              "createdOn": "2026-12-21T08:22:14.3374782Z",
              "principalEmail": "<그룹 이메일>"
            }
          ]
        }
      ]
    }
    ```

| 필드 | 의미 | 대시보드 활용 |
|---|---|---|
| `principalType` | `User` / `Group` | 공유 대상 유형 |
| `principalObjectId` | Entra ID 개체 ID | **Entra ID와 대조해 이름 조회의 키** |
| `principalEmail` | 이메일 (제공되는 경우) | 사람이 읽기 쉬운 식별자 |
| `roleDefinitionName` | 권한 역할 (예: `MicrosoftAppReader`) | 권한 종류 |
| `createdOn` | 공유가 만들어진 시각 (UTC) | 공유 시점 추적 |
| `createdByPrincipalObjectId` | 공유한 사람의 개체 ID | 누가 공유했는지 |

## 3. 꼭 알아둘 제약 사항

!!! warning "`ms app list`는 내 앱만 보여 줍니다"
    로그인한 계정이 **편집(edit) 또는 실행(play) 권한을 가진 앱만** 반환합니다. **Global Admin으로 로그인해도 테넌트 전체 앱이 나오지 않습니다.** (CLI v1.2.0 기준)

테넌트 전체 앱을 대상으로 하려면 (Microsoft 확인 내용):

1. Entra ID에 **서비스 주체(앱 등록)** 를 만들고 `ManagedApps.ReadWrite.All` 권한을 부여
2. 그 서비스 주체로 **Power Platform API**를 호출해 테넌트 전체 앱 목록 조회
3. 얻은 앱 ID로 `ms app share list` 반복

그 밖에:

- **그룹으로 공유된 경우 그룹 단위로만** 나옵니다. 실제 구성원은 Entra ID에서 따로 조회해야 합니다(`/groups/{id}/transitiveMembers`).
- `--access` 값마다 따로 호출해야 전체 권한을 볼 수 있습니다.
- 서비스 주체 방식의 정확한 API 경로와 호출 형식은 아직 직접 검증하지 못했습니다 **(추정·확인 필요)**.

## 4. 수집 스크립트 (PowerShell)

흐름: **로그인 → 앱 × 권한별 `ms app share list --json` → `ConvertFrom-Json`으로 평탄화 → Graph `getByIds`로 이름 붙이기 → CSV**

??? note "Get-CmrAppShare.ps1 (펼쳐 보기)"
    ```powershell
    # =====================================================================
    # Copilot Managed Runtime(CMR) 앱 공유 현황 수집 스크립트 (예시)
    # - CMR CLI(ms)의 'ms app share list' 결과를 권한(play/edit/test)별로 모아
    #   사용자/그룹 이름을 Entra ID에서 찾아 붙인 뒤 CSV로 저장합니다.
    # - 기준: @microsoft/cmr-cli v1.2.0 / PowerShell 7 권장
    # - 실제 환경에 적용하기 전 테스트 앱 1개로 먼저 실행해 보세요.
    # =====================================================================
    
    # ===== 0. 사전 설정 =====
    $EnvironmentId = '<환경 ID>'
    $AppIds        = @('<앱 ID 1>', '<앱 ID 2>')     # 조회할 앱 ID 목록
    $AccessLevels  = @('play', 'edit', 'test')
    $OutDir        = "$HOME\Documents\CmrAppShare"
    New-Item -ItemType Directory -Path $OutDir -Force | Out-Null
    
    # ----- 0-1. 도구 설치 (최초 1회) -----
    #   CMR CLI : Node.js 설치 후  npm install -g @microsoft/cmr-cli
    #   Graph   : 이름 조회용
    if (-not (Get-Module -ListAvailable Microsoft.Graph.Authentication)) {
        Install-Module Microsoft.Graph.Authentication -Scope CurrentUser -Force
    }
    
    # ----- 0-2. 로그인 (2곳) -----
    ms auth login                                                   # CMR CLI (브라우저 로그인)
    Connect-MgGraph -Scopes 'Directory.Read.All' -NoWelcome          # 사용자/그룹 이름 조회
    
    # (참고) 앱 ID 확인: 로그인 계정이 edit/play 권한을 가진 앱만 나옵니다.
    #   ms app list --json
    
    # ===== 1. 앱 x 권한별 공유 현황 수집 =====
    $rows = foreach ($app in $AppIds) {
        foreach ($acc in $AccessLevels) {
            $raw = ms app share list --app $app --environment-id $EnvironmentId --access $acc --json
            if ($LASTEXITCODE -ne 0) { Write-Warning "[$app/$acc] 조회 실패"; continue }
            $res = ($raw -join "`n") | ConvertFrom-Json
            foreach ($grp in $res.results) {
                foreach ($v in $grp.value) {
                    [PSCustomObject]@{
                        AppId         = $app
                        Access        = $acc
                        Role          = $v.roleDefinitionName
                        PrincipalType = $v.principalType          # User / Group
                        PrincipalId   = $v.principalObjectId
                        Email         = $v.principalEmail
                        DisplayName   = $null                      # 2단계에서 채움
                        CreatedOnUtc  = $v.createdOn
                        CreatedById   = $v.createdByPrincipalObjectId
                    }
                }
            }
        }
    }
    "공유 항목 $(@($rows).Count)건 수집"
    
    # ===== 2. Entra ID에서 이름 찾기 (공유 대상 + 공유한 사람) =====
    $ids = @($rows.PrincipalId + $rows.CreatedById) | Where-Object { $_ } | Sort-Object -Unique
    $names = @{}
    for ($i = 0; $i -lt $ids.Count; $i += 1000) {                   # getByIds는 1회 최대 1000개
        $chunk = $ids[$i..([Math]::Min($i + 999, $ids.Count - 1))]
        $body  = @{ ids = $chunk; types = @('user', 'group') } | ConvertTo-Json
        $r = Invoke-MgGraphRequest -Method POST -OutputType PSObject `
             -Uri 'https://graph.microsoft.com/v1.0/directoryObjects/getByIds' `
             -Body $body -ContentType 'application/json'
        foreach ($o in $r.value) { $names[$o.id] = $o.displayName }
    }
    foreach ($row in $rows) {
        $row.DisplayName = $names[$row.PrincipalId]
        $row | Add-Member -NotePropertyName CreatedByName -NotePropertyValue $names[$row.CreatedById]
    }
    
    # ===== 3. 저장 =====
    $rows | Sort-Object AppId, Access, PrincipalType |
        Format-Table AppId, Access, PrincipalType, DisplayName, Email, CreatedOnUtc -AutoSize
    $csv = Join-Path $OutDir "CmrAppShare_$(Get-Date -Format 'yyyyMMdd').csv"
    $rows | Export-Csv $csv -NoTypeInformation -Encoding UTF8
    "결과 저장: $csv"
    
    # ===== (선택) 4. 그룹 공유의 실제 구성원 펼치기 =====
    # 그룹으로 공유된 경우 CLI 결과에는 그룹만 나옵니다. 구성원은 Entra ID에서 따로 조회합니다.
    # 필요 권한: GroupMember.Read.All 또는 Directory.Read.All
    # $members = foreach ($g in ($rows | Where-Object PrincipalType -eq 'Group')) {
    #     $uri = "https://graph.microsoft.com/v1.0/groups/$($g.PrincipalId)/transitiveMembers?`$select=id,displayName,userPrincipalName"
    #     do {
    #         $r = Invoke-MgGraphRequest -Method GET -Uri $uri -OutputType PSObject
    #         $r.value | ForEach-Object {
    #             [PSCustomObject]@{ AppId=$g.AppId; Access=$g.Access; Group=$g.DisplayName
    #                                Member=$_.displayName; UPN=$_.userPrincipalName }
    #         }
    #         $uri = $r.'@odata.nextLink'
    #     } while ($uri)
    # }
    # $members | Export-Csv (Join-Path $OutDir 'CmrAppShare_GroupMembers.csv') -NoTypeInformation -Encoding UTF8
    ```

!!! tip "PowerShell 관점 포인트"
    - `ms`는 외부 프로그램이라 결과가 **텍스트**입니다. `--json` + `ConvertFrom-Json`으로 객체로 바꾼 뒤 다룹니다.
    - 외부 프로그램의 성공 여부는 `$LASTEXITCODE`로 확인합니다(cmdlet의 `$?`·오류 스트림과 다름).
    - 개체 ID → 이름 변환은 ID를 모아 `directoryObjects/getByIds`로 **한 번에** 조회합니다(최대 1,000개/회).
    - 스크립트는 예시이며 실제 테넌트에서 전체 실행 검증 전입니다 **(추정)**.

## 5. 관련 기록

- [CMR 배포 흐름과 Git의 역할](cmr-git-deploy.md)
- [CMR에 조건부 액세스 적용 — 엔터프라이즈 앱 등록](cmr-conditional-access-enterprise-app.md)
