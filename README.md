# hack-vibe-skills

Domain expertise skills for Claude, such as design and development. Every skill and plugin lives in this one repository and one marketplace, grouped by domain. Add the marketplace once, then install one item, one domain, or everything; what you do not install does not run.

## Install

```
/plugin marketplace add hack-vibe-x/hack-vibe-skills
```

Then pick one:

| To install | Command |
|---|---|
| One item | `/plugin install hack-vibe-skills-<name>@hack-vibe-skills` |
| One domain | `/plugin install hack-vibe-skills-<domain>@hack-vibe-skills` |
| Everything | `/plugin install hack-vibe-skills-all@hack-vibe-skills` |

Run `/plugin` to browse the list. To get new items and versions later: `/plugin marketplace update hack-vibe-skills`. A bundle installs the items it lists; removing a bundle leaves them installed, and `claude plugin prune` removes the ones no longer needed.

## Plugins

| Plugin | What it does |
|---|---|
| [hack-vibe-skills-anti-ai-slop](skills/design/anti-ai-slop/) | Checks a design, page, UI or UI copy against 60 signals that make work look AI-generated, with severity levels and a fix list. |
| [hack-vibe-skills-design](bundles/design/) | Installs every design skill in hack-vibe-skills. |
| [hack-vibe-skills-all](bundles/all/) | Installs every skill in hack-vibe-skills. |

Each item's README covers its use and what it creates on your computer.

## What is in it

| Path | Contents |
|---|---|
| `.claude-plugin/marketplace.json` | The marketplace: one entry per item and bundle |
| `skills/<domain>/<name>/` | A skill with no hooks: `SKILL.md`, README, LICENSE, and NOTICE |
| `plugins/<domain>/<name>/` | A plugin that needs hooks or agents: its manifest, skills, README, LICENSE, and NOTICE |
| `bundles/<domain>/`, `bundles/all/` | Bundles with no content of their own; they install a domain or everything |

## What it creates

| Where | What | Remove |
|---|---|---|
| Nothing | The marketplace itself creates nothing. See each item's README | |

## License

Apache License 2.0. See `LICENSE` and `NOTICE`.

---

# 한국어

디자인, 개발 같은 분야의 도메인 전문 지식을 담은 Claude 스킬 모음입니다. 모든 스킬과 플러그인이 이 저장소 하나, 마켓플레이스 하나에 분야별로 들어 있습니다. 마켓플레이스를 한 번 추가하고, 항목 하나, 분야 하나, 또는 전체를 골라 설치합니다. 설치하지 않은 것은 동작하지 않습니다.

## 설치

```
/plugin marketplace add hack-vibe-x/hack-vibe-skills
```

그다음 하나를 고릅니다.

| 설치할 것 | 명령 |
|---|---|
| 항목 하나 | `/plugin install hack-vibe-skills-<이름>@hack-vibe-skills` |
| 분야 하나 | `/plugin install hack-vibe-skills-<분야>@hack-vibe-skills` |
| 전체 | `/plugin install hack-vibe-skills-all@hack-vibe-skills` |

`/plugin`을 부르면 목록을 보고 고를 수 있습니다. 새 항목과 새 버전은 `/plugin marketplace update hack-vibe-skills`로 받습니다. 묶음은 자기 목록의 항목을 함께 설치합니다. 묶음을 지워도 항목은 남고, 더 필요 없는 것은 `claude plugin prune`으로 지웁니다.

## 플러그인

| 플러그인 | 하는 일 |
|---|---|
| [hack-vibe-skills-anti-ai-slop](skills/design/anti-ai-slop/) | 디자인, 페이지, UI, UI 문구가 AI가 만든 티가 나는지 60개 신호로 점검하고, 심각도와 고칠 순서를 알려 줍니다. |
| [hack-vibe-skills-design](bundles/design/) | hack-vibe-skills의 design 분야 스킬을 모두 설치합니다. |
| [hack-vibe-skills-all](bundles/all/) | hack-vibe-skills의 스킬을 모두 설치합니다. |

쓰는 법과 컴퓨터에 만드는 것은 항목마다 README에 있습니다.

## 들어 있는 것

| 위치 | 내용 |
|---|---|
| `.claude-plugin/marketplace.json` | 마켓플레이스. 항목과 묶음마다 한 줄 |
| `skills/<분야>/<이름>/` | 훅이 없는 스킬: `SKILL.md`, README, LICENSE, NOTICE |
| `plugins/<분야>/<이름>/` | 훅이나 에이전트가 필요한 플러그인: 정보 파일, 스킬, README, LICENSE, NOTICE |
| `bundles/<분야>/`, `bundles/all/` | 내용이 없는 묶음. 분야 하나 또는 전체를 설치합니다 |

## 만드는 것

| 위치 | 내용 | 지우는 법 |
|---|---|---|
| 없음 | 마켓플레이스 자체는 아무것도 만들지 않습니다. 항목마다 README를 보세요 | |

## 라이선스

Apache License 2.0입니다. `LICENSE`와 `NOTICE`를 보세요.
