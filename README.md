# Chaude

**Codex와 Claude Code가 같은 폴더에서 작업할 때, 누가 어떤 파일을 맡았는지 한눈에 확인하세요.**

Coordinate Codex and Claude Code in one local project. See who has reserved each file, follow questions between agents, and review work before handing it off.

**Windows x64 · 한국어 / English · v1.0.2**

[설치 파일 받기 · Windows installer](https://github.com/SteamPasswordStolez/Chaude/releases/latest/download/Chaude-Setup.exe)  ·  [무설치 ZIP · Portable](https://github.com/SteamPasswordStolez/Chaude/releases/latest/download/Chaude-Portable.zip)  ·  [SHA-256](https://github.com/SteamPasswordStolez/Chaude/releases/latest/download/SHA256SUMS.txt)  ·  [Release notes](https://github.com/SteamPasswordStolez/Chaude/releases/latest)

> Chaude는 업데이트 정보의 Ed25519 서명과 파일의 SHA-256을 확인합니다. 설치 파일에는 Windows 코드 서명이 없어 게시자 경고가 표시될 수 있습니다.  
> Chaude checks the Ed25519 signature on update metadata and the SHA-256 of each package. Windows may show an unknown publisher warning because the EXE has no Windows code signature.

![예시 프로젝트의 작업 현황과 에이전트별 잔여량 · Sample project overview with usage windows](media/overview.png)

## 같은 폴더에서 시작하기

1. **Chaude-Setup.exe**를 실행하고 설치 언어를 선택하세요. 무설치판은 ZIP 전체를 한 폴더에 풀고 **Chaude.exe**를 실행하세요. 앱과 브리지는 같은 폴더에 두세요. 화면 표시에 Microsoft Edge WebView2가 필요합니다.
2. **프로젝트 폴더 선택 → 두 에이전트 연결하기**에서 프로젝트에 추가할 MCP와 훅 설정을 검토하고 **이 폴더에 적용**을 누르세요.
3. Codex와 Claude 데스크톱의 Code 탭에서 같은 로컬 폴더에 새 세션을 여세요. 각 앱에서 프로젝트 신뢰와 도구 권한을 확인하고 Chaude의 **연결 점검**에서 신호를 확인하세요.
4. 예를 들어 Codex에 검색 API를, Claude Code에 필터 화면을 맡기세요. 두 작업에 필요한 파일을 등록하면 겹치는 경로를 확인할 수 있습니다. 응답 형식에 관한 질문과 답변은 작업 기록에 남습니다.

칸반 카드에서 **우클릭** 또는 **Shift+F10**으로 상세 보기, 수정, 이동과 경로 복사를 엽니다. **Ctrl+K**로 작업을 찾고 **F11**로 전체 화면을 전환하세요. 자동 배정을 켜면 먼저 끝낸 에이전트가 독립 작업을 추가로 받을 수 있습니다. 응답이 끊긴 작업은 사용자 승인 후 인계합니다.

### 1.0.2부터 자동 업데이트 사용하기

1.0.0 또는 1.0.1을 쓰고 있다면 위 설치 파일이나 무설치 ZIP으로 한 번 직접 업데이트하세요. 이후에는 Chaude가 실행 중일 때 6시간마다 GitHub에서 새 버전을 확인하고 내려받습니다. **연동 및 설정 → 업데이트**에서 **설치 후 다시 시작**을 선택하세요. **트레이에서 종료할 때 설치**를 켜면 작업과 브리지 사용이 끝난 뒤 트레이 메뉴에서 종료할 때 업데이트합니다.

### Claude 잔여량이 비어 있다면

- **데스크톱**에서 Claude 앱의 **설정 → 사용량**을 열어 **현재 세션**과 **이번 주**(주간 한도)가 보이게 두세요. Chaude의 **Claude Code → 사용량 설정 → 데스크톱에서 가져오기**를 누르면 Windows 접근성 기능으로 보이는 한도 항목을 한 번 읽습니다. 같은 계정인지 확인하고 남은 비율과 초기화 시각을 대조한 뒤 **입력값 저장**을 누르세요.
- **데스크톱 사용량 자동 저장**을 켜면 Claude 앱의 사용량 화면이 보이는 동안 수치를 주기적으로 저장합니다. 화면을 닫으면 마지막 값을 유지합니다.
- 앱 버전이나 언어, 창 크기에 따라 항목을 읽지 못할 수 있습니다. [공식 사용량](https://claude.ai/settings/usage)에서 항목 제목과 사용률을 함께 복사한 뒤 **복사한 사용량 가져오기**를 누르거나 잔여율을 직접 입력하세요.
- **터미널**에서는 연동할 때 Claude Code 상태줄을 선택하면 [상태줄에 제공되는 한도](https://code.claude.com/docs/en/statusline)가 자동으로 반영됩니다. 세션의 첫 응답 전이나 한도 값이 제공되지 않는 환경에서는 수신할 값이 없을 수 있습니다.

**한도 소진 시 다음 계정 자동 선택**을 켜면 5시간 또는 주간 한도를 다 썼을 때 최근 기록에서 두 한도가 모두 남은 계정을 찾습니다. 공식 앱에 직접 로그인한 뒤 Chaude에서 계정을 확인하세요.

### 사용 전 알아둘 점

- 기본 조율은 로컬에서 동작하며 별도의 모델 API 키가 필요 없습니다. 에이전트에는 각자의 계정과 이용 권한이 필요합니다. 선택형 AI 조율자를 설정하면 설정한 제공자에게 요청을 보낼 수 있습니다.
- 파일 예약과 훅은 지원되는 편집 작업의 충돌을 줄입니다. 셸 명령, 외부 편집기와 자동 포매터의 쓰기는 막을 수 없습니다. 중요한 파일은 버전 관리나 백업으로 보호하세요.
- 연결하면 프로젝트의 `.codex/config.toml`, `.codex/hooks.json`, `.mcp.json`, `.claude/settings.local.json`에 설정을 병합합니다. 커밋할 파일을 검토하세요. 제거하거나 실행 파일 위치를 바꾸기 전에 프로젝트 연결을 해제하세요.
- 이전 버전에서 업데이트할 때는 작업을 저장하고 트레이 메뉴에서 **종료**한 뒤 설치하세요. 설치 위치가 달라졌다면 **연결 점검 → 설정 다시 적용**에서 브리지 경로를 확인하세요.

## Getting started

1. Run **Chaude-Setup.exe** or extract the entire portable ZIP and run **Chaude.exe**. Keep the app and bridge together. The desktop UI uses Microsoft Edge WebView2.
2. Choose the project folder, select **Connect both agents**, review the project MCP and hook changes, and select **Apply to folder**.
3. Start fresh sessions in Codex and the Code tab of Claude Desktop in the same local folder. Review the trust and tool permissions in each app. Use **Connection check** in Chaude to confirm activity.
4. Assign the search API to Codex and the filter UI to Claude Code, for example. List the files each task needs. The board shows reservations and work awaiting review. Agents can exchange questions through the local bridge.

![Sample Kanban board with the task context menu open](media/kanban.png)

Right-click a task or press **Shift+F10** to see its actions. Use **Ctrl+K** to search and **F11** for full screen. With automatic assignment enabled, an idle agent can pick up an independent task. Reassigning work from an unresponsive agent requires your approval.

**Claude usage**  
Open **Settings → Usage** in Claude Desktop with the session and weekly limits visible. In Chaude, open **Claude Code → Usage settings → Import from Desktop**. This reads visible usage labels once through Windows accessibility. Check the account and values before choosing **Save usage**. If the app does not expose those labels, copy the headings and percentages from the [official usage page](https://claude.ai/settings/usage) and choose **Import copied usage**. The optional [terminal status line](https://code.claude.com/docs/en/statusline) can update automatically when Claude Code provides the limits.

Enable **Auto-save desktop usage** to refresh the limits while Claude’s usage page is visible. You can also enable **Pick the next account at a limit** to find a recent account with capacity in both windows. Sign in through the official app and confirm the account in Chaude.

**Automatic updates**  
If you have 1.0.0 or 1.0.1, upgrade manually once using the installer or portable ZIP above. Starting with 1.0.2, Chaude checks GitHub every six hours while running and downloads new releases. Open **Settings → Updates** to install and restart. To apply an update when work and the bridge are idle, enable **Install when quitting from the tray** and quit from the tray menu.

**Scope and updates**  
The default coordinator runs locally without an additional model API key. Bring your own accounts for the coding tools. Optional AI coordination sends requests to your configured provider. Reservations cover supported edits through hooks. Shell commands, external editors and formatters can still modify files. Review the configuration changes before committing. To upgrade, save work and quit Chaude from the tray first. Disconnect projects before removing or relocating the app.

## 파일 확인 · Verify your download

PowerShell에서 내려받은 파일의 SHA-256을 [공개 해시](https://github.com/SteamPasswordStolez/Chaude/releases/latest/download/SHA256SUMS.txt)와 비교하세요. 무설치판은 파일명을 `Chaude-Portable.zip`으로 바꾸세요.  
Compare the SHA-256 output with the published checksums. For the portable build, use the ZIP filename.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Chaude-Setup.exe
```

이 저장소에는 배포 안내와 Windows 릴리스가 있습니다. GitHub에서 자동으로 만드는 소스 압축 파일에는 안내 자료만 들어 있습니다.  
This repository hosts the distribution guide and Windows releases. GitHub’s automatic source archives contain the guide and its images. Download the EXE or portable ZIP to run Chaude.
