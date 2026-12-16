# 에셋 및 출력 (Assets and Outputs) {: #assets-and-outputs }

워크플로우의 노드가 이미지, 비디오, 오디오 클립 또는 기타 파일을 생성할 때, 해당 파일은 디스크의 특정 위치에 저장되고 에디터에서 접근할 수 있어야 미리보기 및 다운로드가 가능합니다. 이 페이지에서는 생성된 파일이 기본적으로 어디에 저장되는지, 이를 어떻게 변경하는지, 그리고 파일이 처음에 워크플로우로 어떻게 유입되는지(업로드, 드래그 앤 드롭)에 대해 설명합니다.

## 생성된 파일이 저장되는 위치

노드는 하드코딩된 위치에 파일을 직접 쓰지 않습니다. 모든 저장은 **프로젝트(project)**를 거칩니다. 프로젝트는 이름이 지정된 디렉터리 세트(`inputs`, `outputs`, `temp` 등)와 특정 종류의 파일이 어느 디렉터리에 어떤 이름으로 저장될지를 결정하는 **시츄에이션(situations)**이라는 파일 저장 시나리오 세트를 정의합니다. 기본 프로젝트 설정에서는 다음과 같이 작동합니다:

- 노드의 렌더링된 출력(이미지, 렌더링된 비디오, 생성된 오디오)은 [`save_node_output`](projects/situations.md#save_node_output) 시츄에이션을 통해 프로젝트의 `outputs` 디렉터리에 저장됩니다.
- 에디터로 드래그하거나 프로젝트 외부에서 복사한 파일은 [`copy_external_file`](projects/situations.md#copy_external_file) 시츄에이션을 통해 `inputs` 디렉터리에 저장됩니다.
- 노드가 처리 중에 작성하고 이후 정리하는 임시 스크래치 파일은 `temp`로 이동합니다.
- 에디터가 사용자를 위해 생성하는 썸네일 및 미리보기 이미지는 숨겨진 `.griptape-nodes-previews` / `.griptape-nodes-thumbnails` 폴더로 이동합니다.

이러한 경로 중 어떤 것도 엔진에 고정되어 있지 않습니다. 이 경로들은 프로젝트에서 제공되며, 프로젝트 파일은 이 중 어느 것이든 다른 위치(공유 드라이브, 다른 하위 폴더, 플랫폼별 경로)로 지정하거나 해당 이름의 파일이 이미 존재할 때 수행할 작업을 변경할 수 있습니다. 이름이 지정된 디렉터리의 전체 목록은 [디렉터리](projects/directories.md)를, 각 파일 종류가 따르는 저장 규칙은 [시츄에이션](projects/situations.md)을, 이 모든 것을 커스터마이징하는 방법은 [프로젝트](projects/index.md)를 참조하세요.

<!-- screenshot (#5166): the default project's folder layout in a file manager, with inputs and outputs visible -->

## 썸네일 정밀도 (Thumbnail precision) {: #thumbnail-precision }

엔진은 시작할 때 표준 썸네일 백엔드를 선택하고 INFO 수준으로 그 이름을 로그에 기록합니다. OpenImageIO가 설치되어 있으면 이를 사용하고 그렇지 않으면 Pillow를 사용하며, 선택된 백엔드는 재시작할 때까지 고정됩니다. OpenImageIO를 활성화하려면 `griptape-nodes-engine[openimageio]`를 설치하세요. 앱 패키징은 별도로 업데이트되므로 해당 extra가 설치되는지 여부는 앱의 의존성 선언에 따라 결정됩니다.

OpenImageIO를 사용하면 표준 썸네일 생성기가 PNG 미리보기에서 16비트 원본 정밀도를 유지합니다. JPEG 및 WebP 미리보기는 8비트 채널을 사용합니다. 미리보기 형식이 원본의 비트 깊이를 유지할 수 있는지 결정합니다. 일반 PNG 저장을 포함하여 PNG 워크플로우 메타데이터는 픽셀을 다시 인코딩하지 않고 추가됩니다. 원본 파일은 변경되지 않습니다.

표준 썸네일은 엔진의 일반 파일 읽기 작업을 통해 원본 바이트를 읽습니다. OpenImageIO는 디코딩 및 인코딩을 위해 프로젝트의 `temp` 디렉터리 내 비공개 하위 디렉터리로 이를 복사하며, Pillow는 메모리에서 디코딩 및 인코딩합니다. 원본 및 미리보기 스크래치 파일은 렌더링 후 제거되며, 미리보기 바이트는 엔진의 일반 파일 쓰기 작업을 통해 저장됩니다.

표준 썸네일과 OpenImageIO 둥근 모서리 미리보기는 픽셀을 디코딩하기 전에 저장된 원본 크기를 확인합니다. `max_thumbnail_source_pixels`의 기본값은 이전 Pillow 거부 임계값과 일치하는 `178956970`입니다. 이 설정은 두 백엔드 모두에 대해 한도를 낮출 수 있습니다. Pillow는 자체 픽셀 상한도 적용하므로, 이 설정을 해당 상한보다 높이려면 OpenImageIO가 필요합니다. 해당 백엔드를 선택하려면 `griptape-nodes-engine[openimageio]`를 설치하고 엔진을 재시작하세요. 머신에 충분한 메모리가 있는 경우에만 설정을 높이세요. 이 한도는 데이터 윈도우 픽셀 수를 계산하며, 인코딩된 원본 바이트, 채널 수, 비트 깊이 또는 총 처리 메모리를 제한하지 않습니다. 원본 바이트는 이 확인 전에 이미 버퍼링됩니다.

`auto_inject_workflow_metadata`가 활성화된 경우 PNG 썸네일에는 워크플로우 메타데이터가 포함됩니다. 원본 PNG 텍스트는 이전 썸네일 동작과 동일하게 기본적으로 버려집니다. 아티스트 노트 및 원본 워크플로우 필드를 포함한 원본 텍스트를 유지하려면 `preserve_source_metadata_in_thumbnails`를 `true`로 설정하세요. 유지된 텍스트는 PNG 텍스트 크기 제한 내에서 긴 값에 대해 압축을 사용하며 유니코드가 보존됩니다. 현재 워크플로우 메타데이터는 일치하는 키를 대체하고 원본 전용 필드는 그대로 남아, 미리보기에 원본과 현재 프로비넌스가 모두 포함될 수 있습니다. 이 설정은 표준 PNG 썸네일의 PNG 원본 텍스트에만 적용되며 `auto_inject_workflow_metadata`와는 독립적입니다. OpenImageIO가 이미지는 디코딩할 수 있지만 원본 텍스트가 손상된 경우에도 썸네일은 렌더링됩니다. 원본 텍스트 보존이 활성화된 경우 엔진이 경고를 기록합니다. 일반 PNG 저장은 기존 메타데이터 정책을 유지합니다. 썸네일 쓰기는 인코딩 및 코덱 검증이 성공한 후에만 이전 미리보기를 대체하므로, 쓰기에 실패하더라도 이전 미리보기를 계속 사용할 수 있습니다.

투명 이미지의 크기를 조정할 때는 알파 가중치가 적용된 색상을 사용하므로, 완전히 투명한 픽셀에 숨겨진 색상이 보이는 가장자리에 어둡거나 색이 있는 테두리(fringe)를 추가하지 않습니다.

그레이스케일 이미지에도 WebP 및 JPEG 미리보기가 생성됩니다. WebP는 그레이스케일 투명도를 유지하며, JPEG는 새 배경에 합성하지 않고 스트레이트 색상을 복원한 후 투명도를 제거합니다. PNG는 그레이스케일 채널과 투명도를 유지합니다. OpenImageIO는 불투명도에 선언된 알파 채널을 사용하고 색상 채널이 있을 때 깊이(depth) 채널을 생략합니다. 추가 채널은 원본 파일에 그대로 남습니다.

<a id="generator-level-format-support"></a>

### 표준 썸네일 원본 형식 (Standard thumbnail source formats) {: #standard-thumbnail-source-formats }

OpenImageIO가 설치된 경우 해당 확장자용 리더(reader)가 설치되어 있으면 `GeneratePreviewRequest` 및 `GeneratePreviewFromDefaultsRequest`가 OpenEXR, Radiance HDR, DPX 및 PFM과 같은 형식에서 표준 썸네일을 생성할 수 있습니다. 내장 `Image` 프로바이더와 `OpenImageIOThumbnailGenerator`에 대한 직접 호출은 명시적인 원본 확장자 목록을 공유합니다. 확장자는 해당 리더가 설치된 경우에만 지원 대상으로 광고됩니다. Pillow 표준 썸네일은 계속해서 PNG, JPEG, GIF, BMP, WebP, TIFF 및 TGA를 지원합니다.

OpenImageIO 프로바이더는 첫 번째 이미지 헤더에서 원본 메타데이터를 읽습니다. 미리보기 메타데이터는 크롭된 EXR의 디스플레이 윈도우 크기를 보고하고 이미지 방향(orientation)을 반영합니다. 또한 OpenImageIO의 색 공간(colour-space) 태그를 보고하며 태그가 없을 때는 `Unknown`을 보고합니다. 프로젝트 디렉터리 라우팅은 기존 형식 지원을 유지합니다.

EXR처럼 OpenImageIO에 의해 추가된 형식의 경우, 전용 프로바이더가 등록되어 있으면 자동 미리보기 및 메타데이터가 해당 프로바이더를 사용합니다. `Image` 프로바이더에 대한 명시적 요청은 여전히 OpenImageIO를 사용합니다. 원본 메타데이터 백엔드가 변경된 경우 재생성을 허용하는 다음 요청에서 캐시된 미리보기가 다시 생성됩니다. 후속 작업은 [#6180](https://github.com/griptape-ai/griptape-nodes-engine/issues/6180)에서 추적됩니다.

OpenImageIO 표준 썸네일 및 둥근 모서리 미리보기의 경우 EXR 출력은 크롭된 렌더 배치와 비율을 유지하면서 디스플레이 윈도우를 표시합니다. 오버스캔(overscan)은 제외됩니다. 전체 이미지가 디스플레이 윈도우 바깥에 있는 경우를 포함하여 누락된 픽셀은 원본 채널에 따라 검은색 또는 투명하게 표시됩니다. EXR 및 HDR과 같은 씬 리니어(scene-linear) 원본은 내장 색상 구성을 사용하여 sRGB로 변환됩니다. 카메라 로그 DPX와 같이 지원되지 않는 색 공간은 픽셀 값을 유지하고 경고를 생성합니다. 원본 파일은 변경되지 않습니다.

OpenImageIO 표준 썸네일 및 둥근 모서리 미리보기는 투명 BMP 및 ICO 이미지와 DXT2 또는 DXT4 DDS 텍스처의 원본 색상을 유지합니다. PNG와 WebP는 투명도를 유지합니다. 표준 JPEG 썸네일은 투명도를 제거하고, 둥근 모서리 JPEG 미리보기는 흰색 배경에 합성합니다. 애니메이션 WebP의 경우 두 생성기 모두 투명 영역을 포함하여 전체 캔버스에 나타나는 첫 번째 프레임을 사용합니다.

### 둥근 모서리 이미지 미리보기 생성 (Rounded Image Preview Generation) {: #rounded-image-preview-generation }

내장 `Image` 프로바이더는 OpenImageIO가 설치되어 있을 때 둥근 모서리 미리보기에 이를 사용합니다. 둥근 모서리 미리보기는 해당 리더가 설치된 경우 OpenEXR, Radiance HDR 및 DPX를 포함하여 OpenImageIO 표준 썸네일과 동일한 원본 형식을 읽을 수 있습니다. OpenImageIO가 없으면 둥근 모서리 미리보기는 계속해서 Pillow를 사용합니다.

OpenImageIO는 PNG 및 WebP 둥근 모서리 미리보기에서 원본 투명도를 보존하고 PNG를 작성할 때 16비트 원본에서 16비트 정밀도를 유지합니다. 알파 채널만 포함된 OpenEXR 파일은 파일의 투명도가 적용된 검은색으로 렌더링됩니다. JPEG 미리보기는 흰색 배경에 합성됩니다. 투명도 옆의 밝은 가장자리 크기가 조정될 때 JPEG 배경은 흰색으로 유지됩니다. OpenImageIO 둥근 모서리 JPEG 미리보기의 유효하지 않은 부동 소수점 샘플은 렌더링 전에 0으로 처리됩니다. 미리보기 생성기 이름, 설정 및 캐시 동작은 동일하게 유지됩니다. 캐시된 미리보기는 다시 생성될 때까지 기존 모양을 유지합니다.

OpenImageIO 둥근 모서리 미리보기는 원본 텍스트, EXIF, GPS 및 XMP를 생략합니다. 현재 워크플로우 메타데이터는 `auto_inject_workflow_metadata`에 따라 계속 추가됩니다.

OpenImageIO 표준 및 둥근 모서리 PNG 미리보기는 호환되는 임베드된 ICC 프로파일과 해당 색상 값을 유지합니다. JPEG 및 WebP 미리보기는 프로파일된 색상을 sRGB로 변환합니다. 미리보기가 프로파일을 사용할 수 없는 경우 엔진은 경고를 기록하고 원본 색 공간 태그 또는 일반적인 기본값을 사용하여 렌더링합니다.

### 알려진 OpenImageIO 미리보기 제한 사항 (Known OpenImageIO preview limitations) {: #known-openimageio-preview-limitations }

표준 썸네일 및 둥근 모서리 미리보기는 스트레이트 알파 JPEG 2000(`.jp2`) 이미지와 일부 DDS, SGI 및 RLA 이미지의 부분적으로 투명한 영역에서 물 빠진(washed-out) 색상을 표시할 수 있습니다. OpenImageIO 3.2.2는 이러한 파일이 알파와 함께 색상을 저장하는 방식을 안정적으로 보고하지 않습니다. 미리보기는 해당 레이아웃에 대해 기존 해석을 유지합니다. 원본 파일은 변경되지 않습니다.

## 에디터가 파일을 미리보고 다운로드하는 방식 {: #how-the-editor-previews-and-downloads-files }

엔진이 파일을 표시하거나 다운로드할 수 있도록 해야 할 때, 브라우저에 원시 파일 시스템 경로를 직접 전달하지 않고 URL을 생성합니다. 작업 공간(workspace) 내부 파일의 경우, 대개 로컬 정적 파일 서버로 향하는 직접 URL(기본값: `http://localhost:8124/workspace/...`)이 됩니다. 그 외의 모든 항목(작업 공간 외부 경로, `file://` 경로, `{outputs}/render.png`와 같은 매크로 경로)의 경우, 엔진은 요청 시 수명이 짧은 사전 서명된(presigned) 다운로드 URL을 생성합니다. 어느 방식이든 메커니즘은 동일합니다. 에디터가 URL을 요청하면 엔진이 파일이 실제로 존재하는 위치에 대해 이를 확인(resolve)하고, 브라우저는 해당 URL을 사용하여 파일을 가져오거나 다운로드합니다. 이러한 URL은 사용자가 직접 관리하지 않습니다. 필요할 때 요청에 따라 생성되며 세션 외부에서 공유되거나 오래 유지되도록 설계되지 않았습니다.

파일을 직접 디코딩하는 엔진 API 클라이언트의 경우 `ReadFileRequest(return_raw_bytes=True)`가 텍스트 인코딩 없이 MIME 메타데이터와 함께 원본 바이트를 반환합니다. 텍스트 디코딩과 썸네일 변환을 건너뛰며, `return_raw_bytes`를 생략하면 기존 읽기 동작이 유지됩니다.

작업 공간에 `staticfiles` 폴더가 보일 수도 있습니다(정확한 이름은 `static_files_directory` 설정에 따라 지정됨). 이는 대부분의 노드가 더 이상 사용하지 않는 이전 저장 경로에 속하지만(대신 위에서 설명한 프로젝트 시스템 디렉터리를 통해 저장됨), 엔진의 정적 파일 API를 통해 저장된 파일은 여전히 해당 위치에 저장됩니다.

## 워크플로우로 파일 업로드하기

외부 파일(참조 사진, 소스 비디오, 오디오 클립)을 워크플로우로 가져오는 것은 반대 방향으로 동일하게 작동합니다. 노드로 파일을 드래그하거나 노드의 파일 선택기를 사용하면 에디터가 해당 파일을 프로젝트로 업로드합니다. 파일이 저장되는 위치는 프로젝트의 [`copy_external_file`](projects/situations.md#copy_external_file) 시츄에이션에 의해 결정됩니다. 기본 프로젝트에서는 `inputs` 디렉터리로 지정되며, 파일 확장자가 인식되면 파일 유형별 하위 폴더(`images`, `videos`, `audio`, `text`)로 그룹화됩니다. 동일한 이름의 파일이 이미 있는 경우 새 업로드 파일은 덮어쓰는 대신 번호가 붙은 접미사(`photo_001.png`)를 받습니다.

<!-- screenshot (#5166): dragging a file onto a node's file parameter, showing the drop target highlighted -->

내부적으로 이것은 브라우저가 파일 시스템과 직접 통신하는 대신 2단계 핸드오프로 이루어집니다. 에디터가 엔진에 업로드 URL을 요청한 다음, 해당 URL로 파일의 바이트를 PUT 요청으로 전송합니다.

## 관련 페이지

- [디렉터리](projects/directories.md) — 이름이 지정된 디렉터리(`inputs`, `outputs`, `temp` 등)의 전체 목록 및 경로 커스터마이징 방법.
- [시츄에이션](projects/situations.md) — 노드가 작성하는 모든 파일 종류 이면의 저장 규칙(파일이 이동하는 위치, 이름 충돌 시 동작).
- [시퀀스](projects/sequences.md) — 번호가 매겨진 출력 파일 디렉터리(`render.0001.exr`, `render.0002.exr`, …)를 단일 순서 세트로 다시 읽기.
- [매크로](projects/macros.md) — 저장 위치를 커스터마이징하려는 경우 시츄에이션이 파일 경로를 작성하는 데 사용하는 경로 템플릿 구문(`{outputs}/{file_name_base}.{file_extension}`).
- [설정 레퍼런스](../reference/configuration_reference.md) — 정확한 설정값(`static_files_directory`, `workspace_directory` 등), 기본값 및 환경 변수 오버라이드.
