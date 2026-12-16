# 문제 해결

## Copilot이 MSW 도구를 못 찾음

위에서부터 하나씩 확인합니다.

1. VS Code 왼쪽 목록 맨 위가 **내 월드 폴더 이름**인가요? 한 단계 위 폴더나 `.vscode` 폴더를 열면 연결되지 않습니다. **File - Open Folder**로 다시 엽니다.
2. 메이커를 켜고 월드를 열어 두었나요?
3. 메이커의 **AI ToolKit Settings - MCP 서버**에서 **GitHub Copilot 연결**이 **연결 완료**인가요?
4. VS Code를 모두 닫았다가 다시 켰나요?
5. 새 채팅을 열어 다시 물어봤나요? 전에 쓰던 채팅에는 새 연결이 안 보일 수 있습니다.
6. `F1`을 누르고 `MCP: List Servers`를 실행합니다. `github-mcp-server`만 보이면 깃헙 조직 설정에서 막혔을 수 있습니다. 선생님께 화면을 보여 줍니다.

## 연결 버튼이 회색이라 안 눌림

**AI ToolKit Settings - MCP 서버** 맨 위의 이용 약관에 동의했는지 봅니다.

## `msw-maker-mcp.bat` 파일이 없다고 나옴

인터넷에서 본 설정을 직접 붙여 넣으면 메이커를 설치한 위치와 맞지 않을 수 있습니다. 직접 만든 설정 파일을 지우고 메이커의 **연결** 버튼으로 다시 연결합니다.

## msw-mcp만 안 됨

API 키가 틀렸거나 지워진 키일 수 있습니다. [MSW WorldInsight](https://maplestoryworlds-insight.nexon.com/credentials/api-keys)에서 키가 있는지 보고, 없으면 새로 만듭니다. `.vscode/mcp.json`에서 `Bearer` 뒤의 글자만 새 키로 바꾸고 저장한 다음 VS Code를 다시 켭니다.

## Copilot이 맵에 물건을 놓지 못한다고 함

**AI ToolKit Settings - AI 스킬 셋**에서 **GitHub Copilot 연결**을 했는지 봅니다. 연결한 뒤 VS Code를 다시 켜고 새 채팅에서 시킵니다.

## `node`를 찾을 수 없다고 나옴

[Node.js](https://nodejs.org/) LTS 버전을 설치하고 VS Code를 다시 켭니다.

## 캐릭터가 떨어지거나 발판이 없다고 함

맵에 땅이 없는 것입니다. [3. 제작](03-build.md)의 "땅 그리기"를 하고 `Ctrl+S`로 저장합니다.

## 메이커에서 고친 것을 Copilot이 모름

메이커에서 `Ctrl+S`로 저장했는지 봅니다.

## Copilot이 고쳤는데 게임이 그대로임

Play를 멈추고 Copilot에게 "메이커 워크스페이스를 새로고침하고 빌드 오류가 있는지 확인해 줘"라고 보냅니다.

## Copilot이 없는 기능을 쓴 것 같음

mLua는 AI가 자주 틀리는 언어입니다. 아래처럼 다시 묻습니다.

```text
네가 쓴 함수가 MSW에 실제로 있는지 msw-mcp로 확인해 줘.
없으면 있는 함수로 바꾸는 계획을 먼저 말해 줘.
```

## API 키를 채팅이나 깃헙에 올려 버림

지워도 기록에 남습니다. 바로 선생님께 말하고, [MSW WorldInsight](https://maplestoryworlds-insight.nexon.com/credentials/api-keys)에서 그 키를 삭제한 뒤 새로 만듭니다.
