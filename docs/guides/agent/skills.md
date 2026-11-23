# 스킬 (Skills) {: #skills }

스킬은 에이전트에게 추가 지침이나 도메인 지식을 제공하는 마크다운 파일입니다. 시작 시 자동으로 로드되고 실행할 때마다 다시 로드되므로, 엔진을 재시작하지 않고도 수정한 내용이 즉시 적용됩니다.

Griptape Nodes에는 워크플로우 구축 및 실행을 위한 기본 스킬이 내장되어 있습니다. 이와 함께 사용자 정의 스킬을 추가할 수 있습니다.

## 스킬 파일 위치

워크스페이스 디렉터리 내에 `.agents/skills/` 폴더를 생성하고, 각 스킬마다 개별 폴더를 만든 후 내부에 `SKILL.md` 파일을 배치합니다:

```
<workspace_directory>/
└── .agents/
    └── skills/
        ├── my-skill/
        │   └── SKILL.md
        └── another-skill/
            └── SKILL.md
```

기본 워크스페이스 디렉터리는 엔진을 실행한 위치 내부의 `GriptapeNodes/`입니다. 정확한 경로는 **Settings → File System → Workspace Directory**에서 확인할 수 있습니다.

## 스킬 파일 형식

각 `SKILL.md`는 YAML 프론트매터 블록이 포함된 마크다운 파일입니다:

```markdown
---
name: my-skill-name
description: What this skill does and when the agent should use it.
---

# Skill title

Instructions, reference material, or domain knowledge the agent should apply
when this skill is relevant. Write in plain English — the agent reads this as
part of its context.
```

`name`은 스킬의 폴더 이름과 일치해야 하며, `description`은 에이전트가 스킬을 언제 사용해야 하는지 알려줍니다. 본문은 코드 스니펫, 단계별 지침, 참조 표 등 필요에 따라 자유롭게 작성할 수 있습니다.

`SKILL.md`의 프론트매터(frontmatter)에 오류가 있으면 에이전트는 해당 스킬을 제외하고, 파일을 지정하는 경고를 로그에 기록합니다. 다른 스킬은 그대로 로드됩니다.

스킬을 폴더에 두되 에이전트에게는 제공하지 않으려면 프론트매터에 `disable-model-invocation: true`를 추가하세요. 에이전트는 다른 스킬을 사용하는 동안 해당 스킬의 파일을 여전히 읽을 수 있으므로, 스킬을 비공개로 유지하려면 폴더 밖으로 옮기세요.

## 함께 제공하는 파일 (Bundled files) {: #bundled-files }

스킬 폴더에는 `SKILL.md` 외에도 참조 문서, 템플릿, 데이터 파일 등을 둘 수 있습니다. 스킬의 지침에서 해당 파일을 언급하세요:

```
my-skill/
├── SKILL.md
└── references/
    └── color-palette.md
```

에이전트는 스킬을 사용할 때 스킬 폴더의 위치를 알게 되며, 스크립트, 이미지, PDF를 포함한 폴더 안의 파일을 살펴보고 읽을 수 있습니다. 파일은 `references/color-palette.md`처럼 스킬 폴더 내부 경로로 지정하세요. 에이전트는 파일을 읽기만 할 수 있으며 변경할 수는 없습니다.

파일이 스킬 폴더 내부를 가리키는 한 심볼릭 링크일 수 있습니다. 에이전트는 폴더 밖을 가리키는 링크를 볼 수 없으므로, 스킬이 컴퓨터의 다른 파일을 읽을 수는 없습니다. 스킬 폴더 자체는 심볼릭 링크일 수 있습니다.

## 지원되지 않는 항목 (What isn't supported) {: #what-isnt-supported }

Griptape Nodes는 [Agent Skills 사양](https://agentskills.io/specification)을 따르며 다음 예외가 있습니다:

- 에이전트는 스킬의 스크립트를 읽을 수는 있지만 실행할 수는 없습니다. 지침에 "`scripts/extract.py`를 실행하세요"라고 적힌 스킬은 동작하지 않습니다.
- 에이전트는 이미지와 PDF는 읽을 수 있지만, 그 외의 바이너리 파일은 읽을 수 없습니다.
- `allowed-tools`, `model`처럼 스킬의 실행 방식을 바꾸는 프론트매터 필드는 무시됩니다. 엔진은 스킬과 해당 필드를 지정하는 경고를 로그에 기록합니다.
- 1,024자를 초과하는 `description`도 로드되지만, 로그에 경고가 기록됩니다.
- `license`, `compatibility`, `metadata`는 허용되지만 검사하거나 사용하지 않습니다.

## 예제: 사내 스타일 가이드

```markdown
---
name: writing-style
description: Apply our house style when drafting or editing text.
---

# Writing Style Guide

- Use sentence case for headings, not title case.
- Prefer active voice.
- Avoid jargon; explain technical terms on first use.
- Maximum sentence length: 25 words.
```

## 핫 리로드 (Hot reload) {: #hot-reload }

!!! tip "팁"

    스킬은 자동으로 감지되므로 엔진을 재시작할 필요가 없습니다. `.agents/skills/` 아래에 새 스킬 폴더를 추가하면 다음에 보내는 메시지부터 바로 적용됩니다.

## 관련 문서

- [Agent Skills 문서](https://agentskills.io/home) — 스킬 형식 및 기능에 대한 전체 참조 문서
