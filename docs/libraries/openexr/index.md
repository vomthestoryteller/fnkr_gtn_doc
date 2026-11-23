# OpenEXR 라이브러리 (OpenEXR Library) {: #openexr-library }

VFX 및 HDR 파이프라인을 위한 전문가급 [OpenEXR](https://openexr.com/) 지원 라이브러리입니다.
EXR 파일과 프레임 시퀀스를 읽어 구조를 검사하고, 개별 파트 또는 수동으로 조합한 채널을 볼 수 있는 이미지로 표시하며, 시퀀스를 미리보기 비디오로 인코딩하고, 이미지 또는 채널 데이터를 다시 EXR로 저장할 수 있습니다.

- **리포지토리**: [griptape-ai/griptape-nodes-library-openexr](https://github.com/griptape-ai/griptape-nodes-library-openexr)
- **요구 사항**: Griptape Nodes 엔진 0.104.0 이상 (색상 관리 표시를 위해 [OpenColorIO 라이브러리](../opencolorio/index.md)와 선택적으로 연동)
- **노드 카테고리**: 노드 선택기 내 `EXR`

## 설치 방법 {: #installation }

에디터에서 **Manage → Library Management**를 열고 **Add Library**를 클릭한 후 다음 URL을 붙여넣습니다:

```text
https://github.com/griptape-ai/griptape-nodes-library-openexr
```

또는 CLI를 통해 설치할 수 있습니다:

```bash
gtn libraries download https://github.com/griptape-ai/griptape-nodes-library-openexr
```

일반적인 설치, 업데이트 및 문제 해결 도움말은 [라이브러리 가이드](../../guides/libraries.md)를 참조하세요.

## 제공 노드 {: #nodes }

| 노드 | 설명 |
| --- | --- |
| [Read EXR](read_exr.md) | EXR 파일 또는 시퀀스의 한 프레임을 읽어 볼 수 있는 이미지와 파트 및 채널 디스크립터를 하나의 노드로 출력 |
| [Load EXR](load_exr.md) | EXR 파일을 로드하고 전체 구조(파트, 채널, 헤더 속성)를 타입화된 출력으로 표시 — 기본적으로 헤더만 읽으므로 대용량 멀티파트 렌더에서도 빠름 |
| [Load EXR Sequence](load_exr_sequence.md) | EXR 시퀀스의 모든 프레임 헤더를 스캔하여 `ForEach` 루프에 바로 사용할 수 있는 정렬된 파트 디스크립터 목록을 출력 |
| [Display EXR Part](display_exr_part.md) | EXR 파트를 노출 및 디스플레이 변환(또는 OCIO 색상 관리)을 적용하여 8비트 RGB/RGBA PNG로 렌더링 |
| [Display EXR Channel](display_exr_channel.md) | 1~4개의 개별 EXR 채널을 8비트 표시 이미지로 결합하며, 배경 위에 선택적으로 알파 합성 수행 |
| [Save EXR](save_exr.md) | 8비트 이미지 또는 EXR 채널 아티팩트로부터 압축, 픽셀 타입, 헤더 메타데이터 제어 기능을 갖춘 단일 파트 EXR을 저장 |
| [EXR Sequence to Preview](exr_sequence_to_preview.md) | EXR 프레임 시퀀스를 노출 및 디스플레이 변환(또는 OCIO 색상 관리)을 적용하여 MP4 또는 MOV 미리보기 비디오로 인코딩 |

## 빠른 시작 (Quick start) {: #quick-start }

```text
Read EXR → (이미지 출력)
         ↘ part → Display EXR Part
         ↘ channels → Get From List → Display EXR Channel / Save EXR
```

1. **Read EXR** 노드를 추가하고 `path`에 `.exr` 파일 또는 `render.####.exr` 같은 프레임 패턴을 지정합니다. 선택한 파트, 레이어, 프레임의 볼 수 있는 PNG를 출력합니다.
1. 전체 헤더 정보가 필요하거나 여러 파트를 한 번에 다루려면 **Load EXR**을 사용하고, 그 파트 출력을 **Display EXR Part**에 (또는 개별 채널을 **Display EXR Channel**에) 연결하세요.
1. **Save EXR**을 사용하여 이미지 또는 채널 데이터를 다시 EXR로 출력합니다.

프레임 시퀀스의 경우, **Load EXR Sequence**는 프레임별 작업을 위한 `ForEach` 루프에 입력을 제공하고, **EXR Sequence to Preview**는 전체 시퀀스를 비디오로 인코딩합니다.

EXR 파일은 파일 브라우저처럼 에디터가 아티팩트 미리보기를 표시하는 모든 곳에서 자동 생성된 미리보기 썸네일도 제공합니다.

## OpenColorIO 연동 {: #opencolorio-integration }

Read EXR, Display EXR Part, Display EXR Channel, EXR Sequence to Preview는 두 가지 색상 모드를 지원합니다:

- **`basic`** — 노출 + 로컬 디스플레이 변환이며, `tone_mapping`으로 선택합니다:
    - `sRGB` (기본값) — sRGB 전달 함수.
    - `rec709` — BT.709 OETF.
    - `rec1886` — BT.1886 (감마 2.4).
    - `raw` — 전달 함수 없이 [0, 1] 범위로 클램핑.
- **`ocio`** — 연결된 `OCIOColorParamsArtifact` ([OpenColorIO 라이브러리](../opencolorio/index.md)에서 제공)가 OCIO 디스플레이-뷰 변환을 구동합니다.

`basic` 변환은 Nuke 기본 설정의 뷰와 일치하며, 해당 뷰어처럼 1.0을 초과하는 씬 값을 클리핑합니다. 톤 매핑된 뷰가 필요하면 `ocio` 모드를 사용하세요.

OpenColorIO 라이브러리가 설치되어 있으면 이 노드들은 자동으로 `ocio` 모드를 기본값으로 사용하며, 그렇지 않으면 `basic`으로 기본 설정됩니다. OCIO 종속성은 선택 사항이며, OCIO 없이도 모든 기능이 정상 작동합니다.

### 색상 프로파일 임베드 (Embedding a color profile) {: #embedding-a-color-profile }

프로파일이 없으면 뷰어는 모든 PNG를 sRGB로 읽으므로, `rec709`와 `rec1886`은 인코딩된 의도와 다르게 화면에 표시됩니다. Read EXR, Display EXR Part, Display EXR Channel에서 `embed_color_profile`(기본값 꺼짐, `basic` 모드 전용)을 켜면 변환을 명시하는 ICC 프로파일이 기록되어 Photoshop이나 브라우저 같은 색상 관리 애플리케이션이 올바르게 표시합니다. EXR Sequence to Preview에는 이런 스위치가 없습니다. 비디오는 ICC 프로파일을 담을 수 없으므로 `basic` 모드에서는 대신 비디오의 색상 전달 특성(color transfer characteristics)을 태그합니다.

### `filmic` 또는 `linear`로 저장된 워크플로우 {: #workflows-saved-with-filmic-or-linear }

라이브러리 v0.3.0에서 `filmic`과 `linear` 선택지가 교체되었습니다. `basic` 모드에서 여전히 이 값을 사용하는 워크플로우는 대체 값을 알려주는 메시지와 함께 실패합니다: `sRGB`, 인코딩되지 않은 선형 출력을 위한 `raw`, 또는 실제 톤 매핑된 뷰 변환을 위한 `ocio` 모드.

## 라이브러리 설정 (Library settings) {: #library-settings }

설정은 엔진 구성의 `openexr` 카테고리 아래에 있습니다.

| 설정 항목 | 기본값 | 설명 |
| --- | --- | --- |
| `openexr.header_only` | `true` | `true`인 경우 **Load EXR**은 파일 헤더만 읽습니다 (빠름). 픽셀 데이터를 메모리에 로드하는 대신 채널별 정확한 픽셀 타입을 읽으려면 `false`로 설정하세요. Read EXR과 Load EXR Sequence는 이 설정을 무시합니다. |
| `openexr.viewer_executable` | `""` | 외부 HDR 뷰어 실행 파일의 전체 경로 (예: `/usr/bin/djv` 또는 Nuke 바이너리). 비어 있으면 OS 기본 파일 연결 프로그램이 사용됩니다. |
| `openexr.viewer_args` | `""` | 파일 경로 앞에 뷰어로 전달되는 추가 명령줄 인수 (예: `--hdr --linear`). 쉘 스타일 따옴표 규칙으로 파싱됩니다. |

Read EXR, Load EXR, Display EXR Part, Display EXR Channel에는 구성된 뷰어(또는 OS 기본값)에서 소스 EXR을 여는 **Open in external viewer** 버튼이 있습니다. 뷰어는 비동기(fire-and-forget) 방식으로 실행되므로 버튼을 클릭해도 캔버스가 멈추지 않습니다.

## 지원 및 문의 {: #support }

버그를 발견했거나 기능 요청이 있으신가요?
[이슈를 등록해 주세요](https://github.com/griptape-ai/griptape-nodes-library-openexr/issues).
