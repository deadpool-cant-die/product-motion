# Product Motion

Codex와 Claude Code에서 쓰는 한국어 스킬입니다. 계속 개선 중입니다.

제품의 어떤 순간을 보여줄지 함께 정하고, **움직이는 HTML 시안 3개**를 브라우저에서 직접 비교합니다. 마음에 드는 구도와 움직임을 섞거나, 이전 시안을 남겨 두고 새 방향으로 다시 만들 수 있습니다.

## 진행 순서

```mermaid
flowchart TD
    A["① 대상과 애니메이션 유형 선택"] --> B["② 시작 장면과 결과를 대본으로 비교"]
    B --> C["③ 레퍼런스를 보고 구도와 분위기 선택"]
    C --> D["④ 속도와 재생 방식 결정"]
    D --> E["⑤ HTML 시안 A · B · C 재생 및 비교"]
    E --> F{"어느 쪽이 좋나요?"}
    F -->|선택| G["선택안 검증 · 요청한 범위까지 반영"]
    F -->|조합 또는 수정| H["좋은 부분을 살려 수정"]
    F -->|전부 다시| I["새 레퍼런스로 다른 방향 3개 제작"]
    H --> E
    I --> E
```

한 번에 1~3개씩 묻고 이미 정한 내용은 건너뜁니다. 시안만 요청하면 기존 페이지는 그대로 둡니다. 최종 선택을 맡기지 않았다면 사용자가 고를 때까지 기다립니다.

## 설치와 실행

두 도구 모두 같은 [스킬 지침](SKILL.md)을 사용합니다. 사용할 도구에 맞춰 설치하고 새 세션을 여세요.

| 도구 | 호출 | 기본 설치 폴더 |
| --- | --- | --- |
| Codex | `$product-motion` | `~/.codex/skills/product-motion` |
| Claude Code | `/product-motion` | `~/.claude/skills/product-motion` |

### Codex

Codex에서 아래와 같이 요청하세요. 이미 같은 이름의 스킬이 있다면 먼저 기존 내용을 확인하세요.

```text
$skill-installer https://github.com/deadpool-cant-die/product-motion 의 루트에 있는 스킬을 product-motion 이름으로 설치해 줘.
```

터미널에서 기본 설치 위치에 직접 설치해도 됩니다. 대상 폴더가 이미 있으면 중단합니다.

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/deadpool-cant-die/product-motion.git "${CODEX_HOME:-$HOME/.codex}/skills/product-motion"
```

### Claude Code

터미널에서 개인 스킬 폴더에 설치합니다. Claude Code 터미널에서 실행하세요.

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/deadpool-cant-die/product-motion.git ~/.claude/skills/product-motion
```

Claude Code에서 작업할 프로젝트를 열고 다음처럼 입력하세요.

```text
/product-motion 여행객용 메뉴판 번역 앱의 첫 화면을 만들자. 우선 움직이는 HTML 시안만 보여줘.
```

## 첫 요청 예시

Codex에서는 아래처럼 요청합니다. Claude Code에서는 첫 단어만 `/product-motion`으로 바꾸세요.

```text
$product-motion 여행객용 메뉴판 번역 앱의 첫 화면을 만들자.
카메라를 비추면 외국어 메뉴가 바로 읽히는 느낌을 줘.
우선 움직이는 HTML 시안만 보여줘.
```

예를 들어 같은 메뉴판으로 다음 세 가지를 비교할 수 있습니다.

| 시안 | 보이는 장면 |
| --- | --- |
| A · 한 줄씩 | 카메라가 읽은 순서대로 음식 이름이 번역됩니다. |
| B · 한 번에 | 인식한 메뉴를 강조한 뒤 가격은 그대로 두고 모든 이름을 바꿉니다. |
| C · 직접 체험 | 방문자가 언어를 고르면 메뉴판의 글자가 바뀝니다. |

“B의 구도에 A의 움직임을 넣어 줘”, “첫 줄을 더 오래 보여 줘”, “다 별로야. 새 방향으로 다시”처럼 피드백을 주세요. 새 차수는 이전 HTML과 비교할 수 있게 따로 저장합니다.

## 삭제

위 표에서 사용하는 도구의 `product-motion` 폴더만 스킬 경로 밖으로 옮긴 뒤 새 세션을 여세요. 직접 만든 시안은 프로젝트에 남습니다.
