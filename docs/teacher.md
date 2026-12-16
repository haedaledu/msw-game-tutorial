# 선생님 준비 사항

## 수업 전

- [ ] 깃헙 조직에서 Copilot Business나 Enterprise를 쓰면 조직 소유자가 **MCP servers in Copilot** 정책을 켭니다. 처음에는 꺼져 있습니다. 꺼져 있으면 학생이 모두 맞게 해도 MSW 도구가 보이지 않습니다. ([GitHub 문서](https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp/extend-copilot-chat-with-mcp))
- [ ] 학생 계정 하나로 로그인해 [Copilot 설정](https://github.com/settings/copilot/features)에서 **MCP servers in Copilot**이 켜져 있는지 봅니다.
- [ ] 학생 컴퓨터에 메이플스토리 월드, VS Code, Node.js를 설치합니다.
- [ ] 학생의 넥슨 계정과 크리에이터 약관에 보호자 동의가 되어 있는지 확인합니다. 보호자 동의는 선생님이 대신할 수 없습니다.
- [ ] AI ToolKit의 MCP 이용 약관에 나이 제한이 있는지 먼저 읽어 봅니다.
- [ ] 수업에 쓸 컴퓨터 한 대로 0단계부터 5단계의 출시 정보 화면까지 먼저 해 봅니다.
- [ ] 보호자께 월드가 외부에 공개되고 출시 후 삭제할 수 없다는 점을 안내합니다.

## 검사하는 시점

| 시점 | 확인할 것 |
| --- | --- |
| 1단계 끝 | 첫 버전 기능이 3개 이하인지, 역할이 고르게 나뉘었는지 |
| 2단계 끝 | Copilot이 맵 이름을 말하는지, 학생이 API 키를 어디에도 붙여 넣지 않았는지 |
| 5단계 전 | 출시 점검표, 개인정보, 다른 게임을 베낀 부분 |
| 출시 버튼 누르기 전 | 비공개인지, 출시 지역이 대한민국만인지, 댓글과 비로그인 플레이가 꺼져 있는지 |
| 6단계 매주 | 운영 일지, 플레이어와 나눈 대화 |

## API 키 관리

메이커의 **연결** 버튼은 학생의 API 키를 월드 폴더의 `.vscode/mcp.json`에 그대로 저장합니다.

- 공용 컴퓨터라면 수업이 끝난 뒤 이 파일을 지웁니다. 다음 수업에 다시 연결합니다.
- 화면을 함께 볼 때 이 파일을 열지 않게 합니다.

## 학생 작업을 깃헙에 올릴 때

학생 저장소는 비공개로 시작합니다. 처음 커밋하기 전에 월드 폴더에 `.gitignore` 파일을 만들고 아래를 넣습니다.

```text
.vscode/mcp.json
.mcp.json
```

공개하기 전에 이름, 학교, API 키, 넥슨 리소스 파일이 들어 있는지 확인합니다. API 키가 한 번이라도 올라갔다면 파일을 지워도 기록에 남으니 키를 폐기합니다.

## 아직 직접 해 보지 않은 것

- macOS에서 연결하기
- 그룹 월드에서 팀으로 연결하고 출시하기
- 출시 버튼을 누른 다음의 화면, 비공개를 공개로 바꾸기

## 참고한 공식 문서

- [MSW MCP](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1368)
- [AI ToolKit](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1374)
- [AI 스킬 셋 설치](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1373)
- [LocalWorkspace](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1165)
- [ExtendedScriptFormat](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1166)
- [메이플 타일맵 만들기](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=747)
- [공동 제작 그룹 멤버의 등급과 권한](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=1077)
- [제작한 월드 불러오기 및 관리](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=213)
- [수익 출금하기](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=970)
