# 2. Copilot과 메이커 연결

월드 파일을 내 컴퓨터로 내려받고, Copilot이 메이커를 다룰 수 있게 MCP를 연결합니다. MCP는 AI가 다른 프로그램을 쓸 수 있게 이어 주는 통로입니다.

| 이름 | 하는 일 |
| --- | --- |
| msw-maker-mcp | 내 컴퓨터의 메이커 작업 도구를 Copilot에게 줍니다 |
| msw-mcp | 월드 제작에 필요한 도구와 정보를 줍니다. API 키가 필요합니다 |

## 1) 백업하기

메이커에서 **File - Export to File**을 눌러 월드를 파일로 저장합니다.

## 2) 로컬 워크스페이스 켜기

1. 메이커에서 **Workspace - WorldConfig - LocalWorkspace**를 켭니다. 그룹 월드는 그룹장이나 매니저가 처음 켭니다.
2. 월드 파일을 저장할 빈 폴더를 고릅니다.
3. **WorldConfig - LocalWorkspace - UseExtendedScriptFormat**을 켭니다.

> **주의**: UseExtendedScriptFormat은 미리보기 기능이고, 켠 뒤에는 이것만 따로 끌 수 없습니다. 그래서 1)번 백업을 먼저 합니다.

## 3) API 키 받기

[MSW MCP 공식 문서](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1368)를 보고 API 키를 발급받습니다. 키는 비밀번호와 같습니다. 파일에 적지 않고 5)번에서 VS Code가 물어볼 때만 입력합니다.

> **확인 필요**: 키 발급 화면과 순서를 직접 해 보고 이곳에 적습니다.

## 4) 설정 파일 넣기

1. VS Code에서 **File - Open Folder**로 2)번에서 고른 폴더를 엽니다.
2. 폴더 안에 `.vscode` 폴더를 만들고 그 안에 `mcp.json` 파일을 만듭니다.
3. 내 컴퓨터에 맞는 내용을 그대로 붙여 넣고 저장합니다: [Windows](../templates/mcp.windows.json) / [macOS](../templates/mcp.macos.json)
4. 폴더 안에 `.github` 폴더를 만들고 [Copilot 규칙 파일](../templates/copilot-instructions.md)을 `copilot-instructions.md`라는 이름으로 넣습니다. `[ ]` 칸은 기획서를 보고 채웁니다.

## 5) 연결 확인하기

1. 메이커에서 월드를 열어 둔 채로 VS Code를 다시 시작합니다.
2. Copilot 채팅을 열고 **Agent** 모드로 바꿉니다.
3. API 키를 물어보면 입력합니다.
4. **Tools** 목록에 `msw-maker-mcp`와 `msw-mcp`가 있는지 봅니다.
5. 아래 문장을 보냅니다.

```text
MSW 도구로 지금 열린 월드의 맵과 엔티티 목록을 읽어서 알려 줘.
아무것도 만들거나 고치지 마.
```

## 다음으로 가는 기준

Copilot이 말한 목록이 메이커의 Hierarchy 창과 같으면 [3. 제작](03-build.md)으로 갑니다. 다르거나 도구가 안 보이면 [문제 해결](troubleshooting.md)을 봅니다.
