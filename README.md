# AI 허브

여러 AI(Claude, OpenAI, Gemini, OpenRouter)를 한 화면에서 쓰면서, **지침·호칭·기억을 한 번만 설정하면 모든 AI에 똑같이 적용되게** 만든 웹앱입니다. 같은 저장소에 틀린그림 대결 게임의 화면(`spot.html`)도 들어 있습니다.

## 왜 만들었나

AI마다 앱이 따로 있어서, 지침과 기억을 서비스마다 다시 입력해야 했습니다. 대화도 여러 곳에 흩어졌습니다. 그래서 설정과 대화를 한곳에 모았습니다.

## 기능

- **공통 지침·호칭·기억 일괄 적용**: 한 번 설정하면 어떤 AI로 보내든 매번 함께 전달됩니다. 각 API의 형식 차이는 앱이 맞춥니다. Claude는 `system`, Gemini는 `systemInstruction`, OpenAI는 system 메시지로 보냅니다.
- **AI 전환**: Claude, OpenAI, Gemini, OpenRouter를 지원하고, OpenAI 호환 API는 직접 추가할 수 있습니다.
- **폴더로 대화 관리**: 폴더를 만들어 대화를 정리합니다. 폴더를 지워도 안의 대화는 미분류로 옮겨져 사라지지 않습니다.
- **서버 없는 구조**: HTML 파일 하나로 동작합니다. API 키와 대화는 사용자 브라우저(localStorage)에만 저장되고, 별도 서버로 전송되지 않습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | AI 허브 |
| `spot.html` | 틀린그림 1:1 대결 게임 화면 (실시간 서버는 [spot-live](https://github.com/yongjun333/spot-live)) |
| `test.html` | 틀린 곳 생성 실험 페이지 |

Claude Code로 구현했고, 기능 기획과 화면 흐름은 직접 정했습니다.
