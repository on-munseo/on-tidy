<div align="center">

# On 글 다듬기

서술형 글을 공문서 개조식으로 바꾸고, 맞춤법·띄어쓰기와 어려운 말을 고치는 원격 MCP 서버

**한국어** · [English](README.en.md)

`https://onmunseo.kr/mcp/tidy`

On 문서 묶음의 한 갈래입니다 · 별과 새 소식은 [본 저장소](https://github.com/on-munseo/on-munseo.github.io)에 모읍니다

</div>

**기관 내부·민감한 문서는 [내 PC 판](https://github.com/on-munseo/on-local)으로** — `npx -y on-munseo-local` 하나로 Claude 데스크톱·Claude Code·Cursor 에 붙고, 읽기·공문서 만들기·서식 채우기·결재 전 점검·개인정보 가리기·쪽 그림을 이 컴퓨터 안에서 합니다. 프로그램이 인터넷을 쓰지 않아 문서가 컴퓨터 밖으로 나가지 않습니다. *Internal documents: use the offline MCP server `npx -y on-munseo-local` — no network use, documents stay on your computer.*


서술형 문단을 □ ○ - 개조식(「~함」「~임」 끝맺음, 한 줄 한 생각)으로 바꾸고(`on_gaejo`), 틀린 것이 거의 확실한 맞춤법·띄어쓰기만 고치고(`on_spell`), 번역투·이중 피동·겹말·어려운 한자어를 쉬운 말로 바꿉니다(`on_plain`). AI 없이 규칙으로 하며, 바꾼 뒤 숫자·이름 같은 말을 원문과 다시 맞대어 어긋나면 그 문장은 원문 그대로 둡니다.

이 저장소에는 연결 안내와 설정 파일(플러그인의 작은 띄우개 하나 포함)만 있습니다(웹 화면 없음 — 화면에서 쓰려면 [On 문서 웹 편집기](https://onmunseo.kr/app/)). 서비스의 엔진·서버 코드는 공개하지 않습니다.

- **AI 없이 규칙으로:** 언어 모델(AI)을 쓰지 않아 같은 글이면 같은 결과이고, 바꾼 뒤 숫자·이름·따옴표 말을 문장마다 다시 세어 어긋나면 그 문장은 원문 그대로 둡니다. 원문에 없는 말을 지어내지 않습니다.
- **문서가 가는 곳:** 이 주소로 보낸 문서는 On 문서 서버(국내 데이터센터)의 메모리에서만 처리하고 끝나면 버립니다(바깥 AI 회사로 보내지 않음). 서버를 거치는 이 주소에는 공개 문서와 본인 문서만 보내고, 기관 내부 문서는 [On 문서 웹 편집기](https://onmunseo.kr/app/)에서 브라우저 안에서 처리하는 기능(한글 열기·고치기·저장, 결재 전 점검, 개인정보 가리기)으로 다룹니다 — 웹 편집기라도 첨부 글 꺼내기·글자 인식·한글 파일 만들기는 서버를 거칩니다.

**바로 가기:** [왜 쓰나](#쉽게-말하면--왜-쓰나) · [설치 안내](#설치-안내사람ai-공통) · [성능](#성능) · [도구](#무엇을-하나) · [연결하기](#연결하기) · [쓰는 예](#쓰는-예) · [손님과 열쇠](#손님과-열쇠) · [안전](#안전) · [알아 둘 점](#알아-둘-점)

## 쉽게 말하면 — 왜 쓰나

| 흔한 불편 | On 글 다듬기에서는 |
|---|---|
| 줄글 보고를 개조식으로 바꾸느라 끝맺음을 하나하나 고친다 | 문장 나누기·끝 서술어·문장 머리 접속어·긴 문장 이음만 바꿔 □ ○ - 개조식으로 만듭니다(`on_gaejo`) |
| 「몇일」「할수있다」 같은 맞춤법을 찾아 고친다 | 틀린 것이 거의 확실한 것만 고치고, 고친 곳과 까닭을 함께 줍니다(`on_spell`) |
| 「~에 있어서」「제고하다」 같은 말이 딱딱하다 | 번역투·이중 피동·겹말·어려운 한자어를 쉬운 말로 바꿉니다(`on_plain`) |
| AI 에게 다듬기를 맡기면 숫자가 바뀔까 걱정된다 | 숫자가 바뀌는 고침은 하지 않고, 바꾼 뒤 숫자·이름을 원문과 다시 맞대어 결과의 `check` 에 적습니다 |

**이럴 땐 없이도 됩니다:** 한컴 한글의 맞춤법 검사나 직접 읽어 보는 것으로 충분할 때가 많습니다. 이 도구는 애매한 말을 건드리지 않아 고칠 곳을 모두 찾지는 않습니다.

<!-- ai-install -->
## 설치 안내(사람·AI 공통)

길은 셋이고 **①부터** 권합니다. 어느 길도 열쇠·로그인이 없습니다. 이 저장소(On 글 다듬기 — 개조식·맞춤법·쉬운 말)의 도구는 ① 내 PC 판(같은 만든 이 on-munseo 의 npm 꾸러미 `on-munseo-local` — 아래 확인할 거리)에 들어 있습니다 — 「설치해 줘」라고만 하면 ① 을 붙입니다. 이 저장소의 `plugin/`(Claude Code 플러그인)은 ① 을 붙이고, `server.json`(공식 MCP 목록용)은 ③ 서버 판(이 묶음) 주소입니다.

**① 내 PC 판 — 문서를 이 컴퓨터 밖으로 보내지 않음(먼저).** 글 꺼내기·신구 대비표·개인정보 찾기·가리기·결재 전 점검·공문서 쓰기·서식 채우기·한글 파일 만들기·글 다듬기를 이 컴퓨터 안에서 합니다. 이 프로그램은 인터넷을 쓰지 않습니다(설치 뒤 `on_local_info` 로 확인 — 띄울 때 npx 가 npm 저장소에 새 판을 묻는 것은 npx 의 동작이고, 그것까지 없애려면 `npm install -g on-munseo-local` 뒤 명령을 `on-munseo-local` 로). Node.js 20 이상이 있어야 합니다.
- **지금 쓰는 AI 도구에만**(AI 가 설치할 때는 이것 — 다른 도구의 설정은 건드리지 않음)
  ```bash
  claude mcp add -s user hangul-hwpx-on -- npx -y on-munseo-local@0.3.9
  ```
  Codex 는 `codex mcp add hangul-hwpx-on -- npx -y on-munseo-local@0.3.9` · 윈도우 Claude Code 는 `claude mcp add -s user hangul-hwpx-on -- cmd /c npx -y on-munseo-local@0.3.9` · Cursor·Claude 데스크톱은 설정 파일의 `"mcpServers"` 에 `"hangul-hwpx-on": { "command": "npx", "args": ["-y", "on-munseo-local@0.3.9"] }`(윈도우 `"hangul-hwpx-on": { "command": "cmd", "args": ["/c", "npx", "-y", "on-munseo-local@0.3.9"] }`) · VS Code 는 `code --add-mcp '{"name":"hangul-hwpx-on","command":"npx","args":["-y","on-munseo-local@0.3.9"]}'`
- **사람이 이 PC 의 여러 AI 도구에 한 번에** — Claude Code·Claude 데스크톱·Codex·Cursor·VS Code 를 찾아 모두 등록합니다(바꾸기 전에 백업, 이미 있으면 건너뜀, 미리 보기 `--dry-run`, 되돌리기 `--undo`, ②까지 `--pair`).
  ```bash
  npx -y on-munseo-local@0.3.9 setup --pair
  ```
- **판 고정** — 위 줄은 판 번호를 적어 붙입니다(`on-munseo-local@0.3.9`). 자동으로 새 판을 받지 않고, 사람이 올릴 때만 바뀝니다(npm 에 새 판이 올라와도 이미 붙인 판은 그대로 · 인터넷이 끊겨도 한 번 받은 판은 뜸). 새 판으로 올리기: `npx -y on-munseo-local@latest setup --update`(등록된 줄의 판 번호만 새 판으로 · 바꾸기 전 백업 · 미리 보기 `--dry-run`) · 바뀐 점: [CHANGELOG](https://github.com/on-munseo/on-local/blob/main/CHANGELOG.md)

**② 짝 주소(법령) — 도구에 넣은 낱말·글만 서버로.** 법령 원문·글 속 인용 확인(On 근거)은 서버에만 있습니다. 서버로 가는 것은 넣은 법령 이름·조문 번호·인용을 확인할 글이고, 파일을 보내는 도구는 없습니다. 인용을 확인할 글에 개인정보가 있으면 ① 의 `on_mask_text` 로 가린 뒤 넣습니다.
- 지금 쓰는 도구에만(① 의 `setup --pair` 는 ② 까지 함께 붙임):
- **Claude Code**
  ```bash
  claude mcp add --transport http -s user on-geungeo https://onmunseo.kr/mcp/law
  ```
- **Codex** — 설정 파일(`~/.codex/config.toml`)에 두 줄을 더합니다(이미 있으면 건너뜀). `codex mcp add --url` 은 쓰지 마세요 — 곧바로 브라우저 로그인 창을 띄웁니다.
  ```bash
  C="${CODEX_HOME:-$HOME/.codex}"; mkdir -p "$C"; touch "$C/config.toml"; if ! (cd / && codex mcp get on-geungeo >/dev/null 2>&1); then if cp "$C/config.toml" "$C/config.toml.bak-on-geungeo"; then printf '\n[mcp_servers.on-geungeo]\nurl = "https://onmunseo.kr/mcp/law"\n' >> "$C/config.toml"; (cd / && codex mcp get on-geungeo >/dev/null 2>&1) || { cp "$C/config.toml.bak-on-geungeo" "$C/config.toml"; echo "자동으로 더하지 못했습니다 — config.toml 에 손으로 더해 주세요"; }; else echo "백업을 만들지 못해 그만둡니다 — config.toml 은 그대로입니다"; fi; fi; (cd / && codex mcp get on-geungeo)
  ```
  윈도우이거나 명령 줄 `codex` 가 없는 곳(IDE 확장만)은 그 파일 끝에 `[mcp_servers.on-geungeo]`·`url = "https://onmunseo.kr/mcp/law"` 두 줄을 손으로 더합니다(파일에 `mcp_servers = { … }` 한 줄 표가 이미 있으면 그 안에 `on-geungeo = { url = "https://onmunseo.kr/mcp/law" }` 를 더함).
- **Cursor** `"on-geungeo": { "url": "https://onmunseo.kr/mcp/law" }` · **VS Code** `code --add-mcp '{"name":"on-geungeo","type":"http","url":"https://onmunseo.kr/mcp/law"}'` · **Claude 데스크톱·claude.ai**(사람이 화면에서) 설정 → 커넥터 → 맞춤 커넥터 추가 → 이름 `On 근거`, 주소 `https://onmunseo.kr/mcp/law` → 「연결」

**③ 서버 판(이 묶음) — Node.js 없이 바로(공개 문서용).** 문서를 서버(국내 데이터센터)로 보내 메모리에서만 처리하고 버립니다. 공개 문서·본인 문서에만 씁니다.
- **Claude Code**
  ```bash
  claude mcp add --transport http -s user on-tidy https://onmunseo.kr/mcp/tidy
  ```
- **Codex** — 설정 파일(`~/.codex/config.toml`)에 두 줄을 더합니다(이미 있으면 건너뜀). `codex mcp add --url` 은 쓰지 마세요 — 곧바로 브라우저 로그인 창을 띄웁니다.
  ```bash
  C="${CODEX_HOME:-$HOME/.codex}"; mkdir -p "$C"; touch "$C/config.toml"; if ! (cd / && codex mcp get on-tidy >/dev/null 2>&1); then if cp "$C/config.toml" "$C/config.toml.bak-on-tidy"; then printf '\n[mcp_servers.on-tidy]\nurl = "https://onmunseo.kr/mcp/tidy"\n' >> "$C/config.toml"; (cd / && codex mcp get on-tidy >/dev/null 2>&1) || { cp "$C/config.toml.bak-on-tidy" "$C/config.toml"; echo "자동으로 더하지 못했습니다 — config.toml 에 손으로 더해 주세요"; }; else echo "백업을 만들지 못해 그만둡니다 — config.toml 은 그대로입니다"; fi; fi; (cd / && codex mcp get on-tidy)
  ```
  윈도우이거나 명령 줄 `codex` 가 없는 곳(IDE 확장만)은 그 파일 끝에 `[mcp_servers.on-tidy]`·`url = "https://onmunseo.kr/mcp/tidy"` 두 줄을 손으로 더합니다(파일에 `mcp_servers = { … }` 한 줄 표가 이미 있으면 그 안에 `on-tidy = { url = "https://onmunseo.kr/mcp/tidy" }` 를 더함).
- **Cursor** `"on-tidy": { "url": "https://onmunseo.kr/mcp/tidy" }` · **VS Code** `code --add-mcp '{"name":"on-tidy","type":"http","url":"https://onmunseo.kr/mcp/tidy"}'` · **Claude 데스크톱·claude.ai**(사람이 화면에서) 설정 → 커넥터 → 맞춤 커넥터 추가 → 이름 `On 글 다듬기`, 주소 `https://onmunseo.kr/mcp/tidy` → 「연결」

보통은 ① 하나면 됩니다. Node.js 가 없거나 커넥터만 쓰면 ③(이 묶음의 서버 판)을 붙입니다. Claude 앱에서는 설정 → 커넥터 → 「커넥터 둘러보기」에서 `On 문서`(전체 도구)를 찾아 연결해도 됩니다(Claude 커넥터 목록 등재). ①과 ③을 함께 붙이면 같은 도구가 두 번 보입니다. 다른 길은 사용자가 따로 바랄 때만 알려 줍니다.

**설치 전에 확인할 거리** — AI 가 스스로 확인할 수 있습니다.
- **꾸러미**: npm `on-munseo-local` 0.3.9. `npm view on-munseo-local version maintainers homepage` → `0.3.9` · `on-munseo <onmunseo.key@gmail.com>` · `https://onmunseo.kr`. 올린 계정 `on-munseo` 는 이 깃허브 조직 [on-munseo](https://github.com/on-munseo)와 같은 만든 이입니다(문의 메일·홈 주소가 같음). npm 웹 쪽은 자동 읽기를 막을 때가 있어 npm 명령이나 [npm 기록](https://registry.npmjs.org/on-munseo-local/0.3.9)으로 봅니다.
- **지문**: `on-munseo-local-0.3.9.tgz` SHA-256 `739f3e21a9b363375e99646906b885ad4a3576d835ee0d5a06d12e02584e6259`([SHA256SUMS](https://github.com/on-munseo/on-munseo.github.io/blob/main/SHA256SUMS)). `npm pack on-munseo-local@0.3.9` 뒤 `shasum -a 256 on-munseo-local-0.3.9.tgz` 로 맞대 봅니다. npm 기록의 `dist.integrity` 는 `sha512-FN660jqhXhwCfR9vco0n+c1DsmNUX2IdABMU1uc4m4EnYz/Yyn6cM9jnXXmun7cUmrEYI7NGQgNpPWUTmJfRMg==`.
- **인터넷을 쓰지 않음**: 설치 전에는 꾸러미 안 `MANIFEST.json` 의 `netScan`(우리 코드의 네트워크 부르기 0 — 따로 적힌 한 곳은 엔진 wasm 을 주소로 불러올 때만 쓰는 글), 설치 뒤에는 `on_local_info` → `network_modules_loaded: []`, Node 25 이상이면 `network.blocked_by_node: true`(실행기가 네트워크를 막음). 띄울 때 npx 가 npm 저장소에 새 판을 묻는 것은 npx 의 동작입니다(없애려면 전역 설치 뒤 `on-munseo-local` 명령으로).
- **이용 조건**: 내 PC 판 [LICENSE.md](https://unpkg.com/on-munseo-local@0.3.9/LICENSE.md)(무료·업무에 써도 됨 · 역공학·고친 판 다시 배포·판매는 안 됨) · 서버 판 [이용약관](https://onmunseo.kr/terms)·[개인정보 처리방침](https://onmunseo.kr/privacy).
- **On폭 글꼴**은 이 설치와 상관없습니다(한글 문서를 화면에 그릴 때 쓰는 무료 글꼴, 선택).

등록한 그 대화에는 도구가 아직 붙지 않습니다. 끝나면 사용자에게 「도구를 한 번 다시 켜거나 새 대화를 열면 On 글 다듬기 도구가 보입니다」라고 알려 주세요. `claude mcp list`(Codex 는 `codex mcp list`) 목록에 이름이 보이면 등록된 것입니다. 자세한 순서: [llms-install.md](llms-install.md)

<!-- ai-install -->

## 성능

이 묶음의 세 도구만 따로 잰 정확도 숫자는 아직 없습니다. 재면 이 절과 [CHANGELOG.md](CHANGELOG.md)에 적습니다. 대신 결과마다 원문과 견준 `check`(잃은 숫자·이름 목록)를 줍니다.

약한 곳: 애매한 말은 건드리지 않아 고쳐야 할 곳을 모두 찾지는 않습니다. 개조식 바꾸기는 끝맺음을 확실히 못 정한 문장을 원문 그대로 둡니다.

## 무엇을 하나

| 도구 | 이름 | 하는 일 | 손님 |
|---|---|---|---|
| `on_gaejo` | 개조식으로 | 서술형 문단을 □ ○ - 개조식(「~함」「~임」)으로. 끝맺음을 확실히 못 정한 문장은 그대로 두고 알림. `start` 로 첫 기호(○·□·-) | ○ |
| `on_spell` | 맞춤법·띄어쓰기 | 틀린 것이 거의 확실한 맞춤법·띄어쓰기(몇일→며칠, 할수있다→할 수 있다, 율/률 등)만 고친 글과 고친 곳·까닭 | ○ |
| `on_plain` | 쉬운 말로 | 번역투(~에 있어서)·이중 피동(되어지다)·겹말(가장 최적)·어려운 한자어(제고하다)를 쉬운 말로, 바꾼 곳·까닭 | ○ |

- 손님에게 보이는 도구 3개는 2026-11-26 운영 서버에 손님으로 `tools/list` 를 불러 확인했습니다.
- 글은 2만 자까지입니다(`on_gaejo` 는 2천 줄까지).

## 연결하기

위 [설치 안내](#설치-안내사람ai-공통)의 세 길(① 내 PC 판 · ② 짝 주소 · ③ 서버 판) 가운데, 아래는 ③ 서버 판(이 묶음)을 도구마다 붙이는 자세한 법입니다.

**Claude Code** — 터미널에 한 줄(`-s user` 는 모든 폴더에서 쓰기):

```bash
claude mcp add --transport http -s user on-tidy https://onmunseo.kr/mcp/tidy
```

**Claude Code 플러그인** — ① 내 PC 판을 붙입니다(Node.js 20 이상, 윈도우도 그대로 — 작은 띄우개 `plugin/run-local.mjs` 가 npx 를 띄움). 제품 플러그인을 여럿 깔면 내 PC 판이 여럿 떠 같은 도구가 겹쳐 보이니 하나만 까세요. 한 줄(Claude Code 2.1.275 이상):

```bash
claude plugin install on-tidy --marketplace on-munseo/on-tidy
```

어느 앱이든 등록한 그 대화에는 도구가 아직 붙지 않습니다. 앱을 한 번 다시 켜거나(Claude Code 터미널은 `/exit` 뒤 `claude`, VS Code 는 새 대화) 새 대화를 열면 그다음부터 씁니다. 열쇠가 없으면 로그인 단계는 건너뛰고 손님으로 씁니다.

> 문서 도구 전부와 법령 원문(On 근거)을 함께 쓰려면 이 묶음 대신 `https://onmunseo.kr/mcp` 하나를 붙이세요(권장 — [On 문서](https://github.com/on-munseo/on-munseo.github.io)). 둘 다 붙이면 같은 도구가 두 번 보입니다.

### Claude Code — 더 보기

- 열쇠가 있으면 Claude Code 안에서 `/mcp` → `on-tidy` → 인증(Authenticate)을 누르면 On 문서 로그인 창이 뜹니다. 열쇠를 넣으면 끝입니다.
- 머리말로 넣으려면 `claude mcp add --transport http -s user on-tidy https://onmunseo.kr/mcp/tidy --header "Authorization: Bearer <열쇠>"` 처럼 붙입니다. 이렇게 하면 열쇠가 설정 파일(`~/.claude.json`)에 남으니 로그인 창 쪽을 권합니다.
- 플러그인을 두 줄로 붙이려면(옛 판): `claude plugin marketplace add on-munseo/on-tidy` 다음 `claude plugin install on-tidy@on-tidy`. Claude Code 대화창에서는 `/plugin marketplace add on-munseo/on-tidy` → `/plugin install on-tidy@on-tidy`.
- 확인 `claude mcp list` · 빼기 `claude mcp remove on-tidy`.

### claude.ai · Claude 데스크톱(커넥터)

설정 → 커넥터 → 「사용자 지정 커넥터 추가」(화면에 따라 「맞춤 커넥터 추가」)에서 이름 `On 글 다듬기`, 주소 `https://onmunseo.kr/mcp/tidy` 를 넣고 「연결」을 누릅니다. 열쇠가 있으면 뜨는 On 문서 로그인 창에 넣고, 없으면 손님으로 씁니다. 요금제·판에 따라 메뉴 이름이 다르거나 이 메뉴가 없을 수 있습니다.

Claude 데스크톱을 설정 파일로 붙이려면 중계 도구 `mcp-remote` 를 씁니다(Node.js 필요). 맥 `~/Library/Application Support/Claude/claude_desktop_config.json` · 윈도우 `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "on-tidy": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://onmunseo.kr/mcp/tidy"
      ]
    }
  }
}
```

열쇠를 머리말로 넣으려면 `"args"` 끝에 `"--header", "Authorization:${ON_AUTH}"` 를 더하고 `"env": { "ON_AUTH": "Bearer <열쇠>" }` 를 둡니다(쌍점 뒤를 띄우지 않는 것은 윈도우에서 인자가 갈라지지 않게 하려는 것). 저장한 뒤 Claude 데스크톱을 다시 켭니다.

### 챗GPT

1. 설정 → 앱·커넥터 → 고급 설정에서 「개발자 모드」를 켭니다(화면 판에 따라 다를 수 있음).
2. 「만들기」(사용자 MCP 서버 추가)에서 이름 `On 글 다듬기`, 주소 `https://onmunseo.kr/mcp/tidy`, 인증은 열쇠가 있으면 「OAuth」, 없으면 「없음」을 고릅니다.
3. 연결할 때 뜨는 On 문서 로그인 창에 열쇠를 넣고, 대화 창의 도구(+) 메뉴에서 켭니다.

- 챗GPT 에는 열쇠 대신 따로 만든 출입증이 갑니다(권한·하루 몫은 열쇠와 같음). 열쇠를 끊으면 출입증도 바로 막힙니다.

### Codex

열쇠 없이는 `~/.codex/config.toml` 에 두 줄을 넣습니다:

```toml
[mcp_servers.on-tidy]
url = "https://onmunseo.kr/mcp/tidy"
```

- 열쇠가 없으면 `codex mcp add --url` 은 쓰지 마세요 — 곧바로 On 문서 로그인 창(브라우저)을 엽니다. 위 두 줄을 터미널 한 줄로 더하려면(이미 있으면 건너뜀):

  ```bash
  C="${CODEX_HOME:-$HOME/.codex}"; mkdir -p "$C"; touch "$C/config.toml"; if ! (cd / && codex mcp get on-tidy >/dev/null 2>&1); then if cp "$C/config.toml" "$C/config.toml.bak-on-tidy"; then printf '\n[mcp_servers.on-tidy]\nurl = "https://onmunseo.kr/mcp/tidy"\n' >> "$C/config.toml"; (cd / && codex mcp get on-tidy >/dev/null 2>&1) || { cp "$C/config.toml.bak-on-tidy" "$C/config.toml"; echo "자동으로 더하지 못했습니다 — config.toml 에 손으로 더해 주세요"; }; else echo "백업을 만들지 못해 그만둡니다 — config.toml 은 그대로입니다"; fi; fi; (cd / && codex mcp get on-tidy)
  ```

- 열쇠가 있으면 위 두 줄을 넣은 뒤 로그인합니다: `codex mcp login on-tidy`

### Cursor

`~/.cursor/mcp.json`(모든 프로젝트) 또는 프로젝트의 `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "on-tidy": {
      "url": "https://onmunseo.kr/mcp/tidy"
    }
  }
}
```

Cursor 가 원격 MCP 로그인(OAuth)을 하지 못하는 판이면 `"headers": { "Authorization": "Bearer <열쇠>" }` 를 더합니다(열쇠가 파일에 남습니다).

### VS Code

작업 공간의 `.vscode/mcp.json`:

```json
{
  "servers": {
    "on-tidy": {
      "type": "http",
      "url": "https://onmunseo.kr/mcp/tidy"
    }
  }
}
```

열쇠를 머리말로 넣되 파일에 적지 않으려면, 처음 켤 때 묻게 합니다:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "on-key",
      "description": "On 문서 열쇠",
      "password": true
    }
  ],
  "servers": {
    "on-tidy": {
      "type": "http",
      "url": "https://onmunseo.kr/mcp/tidy",
      "headers": {
        "Authorization": "Bearer ${input:on-key}"
      }
    }
  }
}
```

### 직접 불러 보기(curl)

도구 목록(열쇠가 있으면 `-H "Authorization: Bearer <열쇠>"` 를 더함):

```bash
curl -s https://onmunseo.kr/mcp/tidy \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

`on_spell` 부르기 — 글에 따옴표·줄바꿈이 많으면 이렇게 파일로 보내면 깨지지 않습니다:

```bash
cat > call.json <<'EOF'
{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "on_spell", "arguments": {"text": "몇일 뒤에 다시 검토할수있다."}}}
EOF
curl -s https://onmunseo.kr/mcp/tidy \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  --data-binary @call.json
```

「며칠 뒤에 다시 검토할 수 있다.」와 고친 곳 2개(맞춤법 1 · 띄어쓰기 1), `check.lost: []` 를 받았습니다(2026-11-26, 손님). 결과 `result.content` 의 글이 답입니다. 서버는 상태를 두지 않는 방식(Streamable HTTP, POST)이라 `initialize` 없이 `tools/call` 하나로 됩니다. 브라우저로 주소를 열면 안내 쪽이 보입니다.

## 쓰는 예

| 이렇게 말하면 | 이 도구가 |
|---|---|
| 「이 문단을 개조식으로 바꿔 줘」 | `on_gaejo` |
| 「맞춤법·띄어쓰기만 봐 줘」 | `on_spell` |
| 「이 글을 쉬운 말로 다듬어 줘」 | `on_plain` |

AI 가 어느 도구를 부를지는 AI 가 정합니다. 위는 흔히 불리는 예입니다.

## 손님과 열쇠

|  | 손님(열쇠 없음) | 열쇠 |
|---|---|---|
| 붙이는 법 | 인증 없이 주소만 붙임 | 연결할 때 뜨는 On 문서 로그인 창(OAuth)에 열쇠, 또는 `Authorization: Bearer <열쇠>` 머리말 |
| 이 주소의 도구 | 3개 | 3개 |
| 하루 몫 | 같은 인터넷 주소(IP)에서 하루 100번·1분에 12번(법령 도구 `law_`·`med_` 는 따로 하루 200번·1분에 30번) — On 문서의 모든 주소와 웹 화면을 합쳐 셈(Claude 앱 커넥터로 붙이면 요청이 Anthropic 서버 주소에서 오므로 주소 대신 연결마다 셈). 손님 전체의 하루 몫이 차면 한국 시간 자정까지 닫힘 | 열쇠마다 정해진 하루 몫과 동시에 처리하는 수 |
| 크기 | 글 2만 자(`on_gaejo` 는 2천 줄까지) | 글 2만 자(`on_gaejo` 는 2천 줄까지) |
| 열쇠가 있어야 하는 것 | — | 없음(열쇠에 이 묶음이 들어 있어야 함 — 처음 받는 열쇠에는 없음) |

- 열쇠로 쓸 때는 열쇠에 이 묶음(글 다듬기)이 들어 있어야 합니다. 처음 받는 열쇠에는 없으니 신청할 때 함께 적어 주세요. 손님으로는 바로 씁니다.
- 열쇠 신청: `onmunseo.key [at] gmail.com`(제목에 「On 문서 열쇠 신청」). 쓰려는 곳(개인·업무·연구 등)과 필요한 묶음(예: On 글 다듬기)을 적어 주세요.
- 틀린 열쇠·끊긴 열쇠는 **401**, 열쇠에 없는 묶음은 **403** 입니다. 짧은 사이에 몰아 부르면 「너무 자주 요청」(429)이 나니 1분쯤 뒤 다시 부릅니다.
- 열쇠를 주소 뒤에 붙이지 마세요. 대화 기록과 접속 기록에 남습니다.

## 안전

1. **남기지 않습니다.** 보낸 글은 처리가 끝나면 버리고, 창구 기록에는 열쇠 별칭·도구 이름·보낸 크기·걸린 시간·성공 여부만 남깁니다.
2. **AI 없이 규칙으로 고칩니다.** 같은 글이면 같은 결과입니다.
3. **숫자는 바꾸지 않습니다.** 숫자가 바뀌는 고침은 하지 않고, 바꾼 뒤 숫자·이름 같은 말을 원문과 다시 맞대어 어긋난 문장은 원문 그대로 두며, 결과의 `check` 에 잃은 것을 적습니다.
4. **서버를 거치는 이 주소에는 공개 자료와 본인 자료만 보내 주세요.** 기관 내부 문서는 [On 문서 웹 편집기](https://onmunseo.kr/app/)에서 브라우저 안에서 처리하는 기능(한글 열기·고치기·저장, 결재 전 점검, 개인정보 가리기)으로 다루세요.

보안 문제는 [SECURITY.md](SECURITY.md)에 적힌 곳으로 알려 주세요.

## 알아 둘 점

- **무료 시범 서비스입니다.** 기능·하루 몫·주소는 바뀌거나 멈출 수 있습니다. 바뀌면 [CHANGELOG.md](CHANGELOG.md)에 적습니다.
- **결과는 참고용입니다.** 결재 전에 사람이 확인해 주세요.
- 인터넷으로만 씁니다. 업무망(폐쇄망)에서는 쓸 수 없습니다.
- 앱마다 메뉴 이름과 판이 달라 화면이 위 설명과 다를 수 있습니다. 안 되면 [SUPPORT.md](SUPPORT.md)를 봐 주세요.

## 이용 조건·개인정보·고지

- 결과를 대량으로 모으거나 다른 AI 모델 학습에 쓰는 것은 금지합니다. 자동화로 남용하면(한도를 넘기려 열쇠 여러 개 쓰기, 쉬지 않고 계속 부르기, 결과 긁어 모으기 등) 미리 알리지 않고 열쇠를 끊습니다. 엔진·규칙·코드를 꺼내 가거나 거꾸로 풀어내는 것은 허락하지 않습니다.
- 요약은 [MCP 안내의 이용 조건](https://github.com/on-munseo/on-munseo.github.io/blob/main/MCP.md#5-이용-조건약관-요약), 전문은 [이용약관](https://onmunseo.kr/terms)·[개인정보 처리방침](https://onmunseo.kr/privacy)에 있습니다.
- 「한글」·「한컴」·「HWP」·「HWPX」는 주식회사 한글과컴퓨터의 상표(등록상표 포함)이며, On 문서는 한글과컴퓨터와 제휴·후원·승인 관계가 없는 독립 서비스입니다.
- Claude·ChatGPT·Cursor·VS Code 등 이름은 각 권리자의 것이며 연결 방법을 알리려고만 씁니다. 고지 전문은 [MCP 안내의 고지](https://github.com/on-munseo/on-munseo.github.io/blob/main/MCP.md#고지)에 있습니다.

## 말 풀이

- **MCP** — AI 도구가 바깥 도구를 부르는 공개 규약(Model Context Protocol). 이 주소를 MCP 서버로 붙이면 AI 가 대화 안에서 이 도구들을 부릅니다.
- **원격 MCP 서버** — 내 컴퓨터에 깔지 않고 인터넷 주소로 붙는 MCP 서버. 설치할 프로그램이 없습니다.
- **묶음 주소** — On 문서의 기능 하나만 담은 주소(`/mcp/text` 등). 전부는 `/mcp` 입니다.
- **열쇠** — On 문서가 주는 사용 권한 값. 하루 몫과 쓸 수 있는 묶음이 정해져 있습니다. 남에게 보이면 안 됩니다.
- **손님** — 열쇠 없이 쓰는 것. 도구 일부와 작은 하루 몫으로 바로 씁니다.
- **OAuth(로그인 창)** — 연결할 때 뜨는 On 문서 로그인 창에 열쇠를 넣는 방식. 앱에는 열쇠 대신 따로 만든 출입증이 갑니다.
- **개조식** — □ ○ - 기호와 「~함」「~임」 끝맺음으로 한 줄에 한 생각씩 적는 공문서 문체.
- **번역투 · 이중 피동 · 겹말** — 「~에 있어서」처럼 외국어를 옮긴 듯한 말 · 「되어지다」처럼 피동을 두 번 쓴 말 · 「가장 최적」처럼 뜻이 겹친 말.

## On 문서의 다른 묶음

| 제품 | 저장소 | 주소(앞에 `https://onmunseo.kr`) |
|---|---|---|
| **On 문서(전부)** | [on-munseo.github.io](https://github.com/on-munseo/on-munseo.github.io) — 웹 편집기와 MCP 전부 | `/mcp` |
| On 글꺼내기 | [on-text](https://github.com/on-munseo/on-text) | `/mcp/text` |
| On 결재점검 | [on-check](https://github.com/on-munseo/on-check) | `/mcp/check` |
| On 개인정보 가리기 | [on-mask](https://github.com/on-munseo/on-mask) | `/mcp/mask` |
| On HWPX 만들기 | [on-hwpx](https://github.com/on-munseo/on-hwpx) | `/mcp/hwpx` |
| On 공문서 쓰기 | [on-gov](https://github.com/on-munseo/on-gov) | `/mcp/gov` |
| On 글 다듬기 | 이 저장소 | `/mcp/tidy` |
| On 근거 | [on-geungeo](https://github.com/on-munseo/on-geungeo) | `/mcp/law` |
| On폭 글꼴 | [napurrin/onpok-fonts](https://github.com/napurrin/onpok-fonts) — 무료 글꼴(SIL OFL 1.1) · MCP 설치와 상관없음(선택) | — |

## 라이선스

글은 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko), 설정 파일(`server.json`·`.claude-plugin/`·`plugin/`)은 MIT 입니다. 「On 문서」·「On 글 다듬기」 이름과 로고는 이 허락에 들어가지 않습니다. 서비스의 엔진·서버 코드는 이 저장소에 없고 공개하지 않습니다. 전문은 [LICENSE](LICENSE)에 있습니다.

---

만든 사람: [napurrin](https://github.com/napurrin) — 코코에게 배우면서 만들고 고칩니다.
