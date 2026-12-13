# Chaude

**Codex와 Claude Code의 작업을 한곳에서 관리하세요. 같은 폴더에서는 파일을 나눠 맡고, 서로 다른 브랜치에서는 두 에이전트를 나란히 실행할 수 있습니다.**

Coordinate Codex and Claude Code on Windows. Reserve files in a shared folder or run two agents side by side in separate Git worktrees.

**Windows x64 · 한국어 / English · v1.1.0**

[설치 파일 받기 · Windows installer](https://github.com/SteamPasswordStolez/Chaude/releases/latest/download/Chaude-Setup.exe)  ·  [무설치 ZIP · Portable](https://github.com/SteamPasswordStolez/Chaude/releases/latest/download/Chaude-Portable.zip)  ·  [SHA-256](https://github.com/SteamPasswordStolez/Chaude/releases/latest/download/SHA256SUMS.txt)  ·  [Release notes](https://github.com/SteamPasswordStolez/Chaude/releases/latest)

> Chaude는 업데이트 정보의 Ed25519 서명과 파일의 SHA-256을 확인합니다. 설치 파일에는 Windows 코드 서명이 없어 게시자 경고가 표시될 수 있습니다.  
> Chaude checks the Ed25519 signature on update metadata and the SHA-256 of each package. Windows may show an unknown publisher warning because the EXE has no Windows code signature.

![예제 프로젝트의 직접 요청과 변경 파일 · Direct chat and Git changes in a sample project](media/direct110.png)

## 1.1.0에서 작업과 변경 사항 확인하기

**작업 현황**에서 답변을 기다리는 질문과 에이전트별 작업, 남은 사용량을 확인하세요. 작업 제목을 누르면 상세 화면이 열리고 **직접 요청**을 누르면 해당 에이전트의 대화로 이동합니다.

- **직접 요청**에서 파일 패널의 경계선을 드래그하면 너비가 저장됩니다. 경계선에 초점을 두고 ← 또는 →로 조절하거나 Enter로 자동 너비를 복원하세요. 좁은 창에서는 **파일**로 전환하고 **Esc**로 대화에 돌아옵니다.
- **칸반**에서는 진행과 종료를 원과 체크 표시로 구분합니다. 중요하거나 오랫동안 진행이 없는 작업에는 붉은 테두리가 표시됩니다. 작성 시각은 카드 아래에서 확인하세요.
- **Ctrl + ,**로 확대와 대비를 조절하고 **F6**으로 사이드바와 본문 사이를 이동할 수 있습니다.

## 코드에 대해 바로 질문하기

1. 프로젝트를 열고 **Ctrl + J**를 누르세요. **직접 요청**에서 Codex나 Claude Code를 선택하고 첫 질문을 보내기 전에 모델과 권한을 확인하세요.
2. 오른쪽 **변경**에서 파일을 펼치면 수정한 줄과 예약된 작업 번호를 볼 수 있습니다. **요청에 추가**로 파일 경로를 넣고 “검색어가 공백일 때 어떤 결과가 나와?”처럼 질문해 보세요.
3. 답변을 읽고 같은 대화에서 “그 경우를 검증할 테스트도 제안해 줘”라고 이어가세요. **전체 비교**나 **편집기**를 열었다가 **Ctrl + J**로 돌아와도 초안이 남아 있습니다.

선택한 에이전트의 공식 CLI를 설치하고 인증하세요. Claude Code 직접 요청에는 `ANTHROPIC_API_KEY` 또는 지원되는 클라우드 설정이 필요합니다. 구독 계정은 **스튜디오 → 세션 → 콘솔 열기**에서 사용하세요. 요청과 관련 코드가 제공업체로 전송되며 사용량이나 요금이 발생할 수 있습니다. Chaude를 완전히 종료하면 앱의 대화 화면과 초안이 초기화됩니다.

![예제 프로젝트의 단계별 작업 수와 에이전트별 잔여량 · Sample task counts and remaining usage](media/dashboard110.png)

## 다음 할 일 찾기

프로젝트를 연 뒤 **F1**을 누르면 하려는 일과 이동할 화면을 함께 볼 수 있습니다. **Ctrl + K**로 ‘여러 작업 계획’이나 ‘검수함 열기’를 검색해도 됩니다.

1. **작업 현황**에서 단계별 건수를 누르세요. 대기 중이거나 진행 중인 작업을 골라 보거나 검수함으로 바로 이동할 수 있습니다.
2. **작업 상세**에서 배정이 막힌 이유와 다음 행동을 확인하세요. 수락을 기다리는 작업에서 세션을 열면 해당 담당자가 선택됩니다.
3. **Git 변경 검토**에서는 그 작업이 예약한 파일을 먼저 보여 줍니다. **모든 변경 보기**로 범위를 넓히고 검토를 마치면 화면 위쪽에서 원래 작업을 다시 여세요.

사이드바에서 ↑↓, 단계 버튼과 스튜디오에서 ←→로 초점을 옮기고 Enter로 엽니다. **Ctrl + ,** 로 접근성 설정을 열어 화면별 안내, 확대와 대비를 조절할 수 있습니다.

![F1 작업 안내 예시 · Workflow guide with actions and destinations](media/guide105.png)

## 워크트리에서 두 에이전트 실행하기

1. Git 저장소의 최상위 폴더를 프로젝트로 열고 **Ctrl + 8 → 분할 실행**으로 이동하세요. 첫 커밋이 있는 저장소와 실행할 에이전트의 공식 CLI가 필요합니다.
2. **워크트리 관리**에서 새 워크트리를 만들거나 기존 워크트리를 선택하세요. 왼쪽에는 현재 프로젝트, 오른쪽에는 같은 저장소의 다른 워크트리가 표시됩니다.
3. 각 창에서 에이전트를 선택하고 **두 에이전트 실행**을 누르세요. 같은 도구를 양쪽에서 사용할 수도 있습니다. 첫 메시지를 비우면 콘솔에서 직접 입력할 수 있습니다. 각 CLI의 계정과 사용 한도가 적용됩니다.
4. **변경 비교**로 양쪽이 수정한 파일을 찾고, **작업 계획 → 검수함**에서 변경된 줄에 의견을 남기세요.

각 폴더에 연동을 적용한 뒤 새 세션을 시작하면 **변경 이력**에서 최근 240건을 에이전트, 작업 번호, 파일명으로 찾을 수 있습니다. 지원하는 편집 도구의 실행 전후에 확인된 변경을 기록하며 셸과 외부 편집기의 작성자는 추정하지 않습니다. **현재 차이**는 마지막 커밋과 현재 파일을 비교합니다.

![서로 다른 워크트리에 연결된 두 콘솔 예시 · Two terminals in separate worktrees with sample output](media/split104.png)

## 같은 폴더에서 시작하기

1. **Chaude-Setup.exe**를 실행하고 설치 언어를 선택하세요. 무설치판은 ZIP 전체를 한 폴더에 풀고 **Chaude.exe**를 실행하세요. 앱과 브리지는 같은 폴더에 두세요. 화면 표시에 Microsoft Edge WebView2가 필요합니다.
2. **프로젝트 폴더 선택 → 두 에이전트 연결하기**에서 프로젝트에 추가할 MCP와 훅 설정을 검토하고 **이 폴더에 적용**을 누르세요.
3. Codex와 Claude 데스크톱의 Code 탭에서 같은 로컬 폴더에 새 세션을 여세요. 각 앱에서 프로젝트 신뢰와 도구 권한을 확인하고 Chaude의 **연결 점검**에서 신호를 확인하세요.
4. 예를 들어 Codex에 검색 API를, Claude Code에 필터 화면을 맡기세요. 두 작업에 필요한 파일을 등록하면 겹치는 경로를 확인할 수 있습니다. 응답 형식에 관한 질문과 답변은 작업 기록에 남습니다.

칸반 카드에서 **우클릭** 또는 **Shift+F10**으로 상세 보기, 수정, 이동과 경로 복사를 엽니다. **Ctrl+K**로 작업을 찾고 **F11**로 전체 화면을 전환하세요. 자동 배정을 켜면 먼저 끝낸 에이전트가 독립 작업을 추가로 받을 수 있습니다. 응답이 끊긴 작업은 사용자 승인 후 인계합니다.

### 자동 업데이트

**1.0.2 이상**에서는 **연동 및 설정 → 업데이트 → 지금 확인**으로 바로 확인할 수 있습니다. 기본 설정에서는 앱이 실행 중일 때 6시간마다 정식 버전을 확인하고 설치 방식에 맞는 파일을 내려받습니다. **설치 후 다시 시작**을 선택하거나 **트레이에서 종료할 때 설치**를 켜세요. 종료 시 설치는 기본으로 꺼져 있습니다. 진행 중인 작업이나 브리지 사용이 있으면 설치를 보류합니다.

**1.0.0과 1.0.1**에서는 위 설치 파일이나 무설치 ZIP으로 한 번 직접 업데이트하세요.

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

## Follow a task through code review in 1.1.0

Open **Overview** to see questions awaiting your reply, current assignments and remaining usage. Select a task title for details or choose **Direct chat** to continue with that agent.

- Drag the divider in **Direct chat** to resize the files panel. Chaude remembers the width. Focus the divider to resize it with ← or → and press Enter to restore automatic sizing. In smaller windows, open **Files** and press **Esc** to return to the conversation.
- **Kanban** distinguishes work in progress from finished tasks with circles and check marks. A red outline flags priority or stalled work. Each card shows its creation time.
- Press **Ctrl + ,** to adjust zoom and contrast. Press **F6** to move between navigation and the main workspace.

## Ask about your code

1. Open a project and press **Ctrl + J** for **Direct chat**. Select Codex or Claude Code and check the model and permissions before sending your first request.
2. Expand a file under **Changes** to preview its diff and see which task reserved it. Choose **Add to draft** to insert its path and ask “What happens when the search term is just whitespace?”
3. Follow up in the same conversation with “Can you suggest a test for that case?” Open the full diff or editor and press **Ctrl + J** to return to your draft.

Install and authenticate the official CLI for your agent. Claude Code direct chat requires `ANTHROPIC_API_KEY` or a supported cloud provider configuration. For a subscription login, use **Studio → Sessions → Open console**. Requests and relevant code may be sent to your provider and count toward your quota or incur charges. Quitting Chaude clears the in-app conversation view and drafts.

## Find the next step

With a project open, press **F1** to browse actions and see where they lead. Press **Ctrl + K** to search for “Plan multiple tasks” or “Open reviews”.

1. Select a stage count in **Overview** to filter the queue or open pending reviews.
2. Open a task to see its next step and any blockers. Opening a session from an offered task selects the assigned agent.
3. **Review Git changes** starts with the active task’s reserved paths. Choose **Show all changes** to clear the filter, then reopen the original task at the top of the screen.

Use ↑↓ in the sidebar and ←→ in the stage bar or Studio. Press Enter to open the selected item. **Ctrl + ,** opens accessibility settings for page hints, zoom and contrast.

## Run two agents in separate worktrees

1. Open a local Git repository with at least one commit. Install the official CLI for each agent you plan to run.
2. Press **Ctrl + 8 → Split view → Manage worktrees**. Select or create a second worktree in the same repository.
3. Choose an agent in each pane and select **Start both**, or start just one. You can run the same CLI on both sides. Each CLI uses your existing account and quota.
4. Use **Compare changes** to find files touched on both branches and leave line comments when reviewing a task.

Enable the hooks in each folder before starting new sessions. **Edit history** tracks the last 240 observed edits per project. Filter by agent, task number or path. Shell and external edits are excluded. **Live diff** compares the file on disk with HEAD.

![Sample edit history alongside a running terminal](media/history104.png)

## Getting started

1. Run **Chaude-Setup.exe** or extract the entire portable ZIP and run **Chaude.exe**. Keep the app and bridge together. The desktop UI uses Microsoft Edge WebView2.
2. Choose the project folder, select **Connect both agents**, review the project MCP and hook changes, and select **Apply to folder**.
3. Start fresh sessions in Codex and the Code tab of Claude Desktop in the same local folder. Review the trust and tool permissions in each app. Use **Connection check** in Chaude to confirm activity.
4. Assign the search API to Codex and the filter UI to Claude Code, for example. List the files each task needs. The board shows reservations and work awaiting review. Agents can exchange questions through the local bridge.

![라이트 테마의 예제 칸반 보드 · Sample Kanban board in light mode](media/board-light110.png)

Right-click a task or press **Shift+F10** to see its actions. Use **Ctrl+K** to search and **F11** for full screen. With automatic assignment enabled, an idle agent can pick up an independent task. Reassigning work from an unresponsive agent requires your approval.

**Claude usage**  
Open **Settings → Usage** in Claude Desktop with the session and weekly limits visible. In Chaude, open **Claude Code → Usage settings → Import from Desktop**. This reads visible usage labels once through Windows accessibility. Check the account and values before choosing **Save usage**. If the app does not expose those labels, copy the headings and percentages from the [official usage page](https://claude.ai/settings/usage) and choose **Import copied usage**. The optional [terminal status line](https://code.claude.com/docs/en/statusline) can update automatically when Claude Code provides the limits.

Enable **Auto-save desktop usage** to refresh the limits while Claude’s usage page is visible. You can also enable **Pick the next account at a limit** to find a recent account with capacity in both windows. Sign in through the official app and confirm the account in Chaude.

**Automatic updates**  
On **1.0.2 or later**, open **Settings → Updates → Check now**. By default, Chaude checks for stable releases every six hours while running and downloads the matching package. Choose **Install and restart** or enable **Install when quitting from the tray**. The latter is off by default. Installation waits for active work and the bridge to be idle. On **1.0.0 or 1.0.1**, upgrade manually once using the installer or portable ZIP above.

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
