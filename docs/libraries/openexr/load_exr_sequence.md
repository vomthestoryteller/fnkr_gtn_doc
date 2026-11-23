# Load EXR Sequence

**EXR 시퀀스의 모든 프레임을 스캔하여 픽셀 데이터를 읽지 않고 정렬된 파트 디스크립터 목록을 출력합니다.**

카테고리: `EXR`

## 개요 (TL;DR)

- `Sequence`(**Scan Sequence** 또는 **Scan Split Sequence**에서 전달)를 받아 프레임 번호 순으로 정렬된 프레임당 하나의 `EXRPartArtifact`를 출력합니다.
- [Display EXR Part](display_exr_part.md) 같은 프레임별 작업을 위해 **ForEach Start** 루프에 바로 연결됩니다.
- 헤더 전용: `openexr.header_only` 설정과 관계없이 항상 프레임 헤더만 읽습니다. 다운스트림 노드가 픽셀을 직접 읽습니다.
- 모든 프레임에서 동일한 파트(`part_index`)를 읽습니다.

## 일반적인 워크플로우 위치

```text
Scan Sequence → [Load EXR Sequence] → ForEach Start → Display EXR Part → ForEach End
```

## 노드 미리보기

<!-- TODO: add ../assets/load-exr-sequence.png screenshot -->

## 입력 (Inputs) {: #inputs }

| 이름 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| `sequence` | `Sequence` | 예 | **Scan Sequence**에서 전달받은 EXR 프레임 시퀀스입니다. |

## 파라미터 (Parameters) {: #parameters }

| 이름 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `part_index` | `int` | `0` | 모든 프레임에서 스캔할, 0부터 시작하는 EXR 파트 인덱스입니다. |
| `on_mismatch` | `skip \| fail` | `skip` | 프레임 스캔에 실패하거나 시퀀스의 해상도 및 채널 레이아웃과 일치하지 않을 때의 동작입니다. `skip`은 해당 프레임을 제외하고, `fail`은 전체 실행을 실패시킵니다. |

### 고급 (Advanced) *(기본적으로 접혀 있음)*

| 이름 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `threads` | `int` | `4` | 동시에 실행되는 헤더 스캔 워커의 수입니다 (1–16). |

## 출력 (Outputs) {: #outputs }

| 이름 | 타입 | 설명 |
| --- | --- | --- |
| `parts` | `list[EXRPartArtifact]` | 스캔된 프레임당 하나의 디스크립터이며 프레임 번호 순으로 정렬됩니다. `skip` 사용 시 `frame_count`보다 짧을 수 있습니다. |
| `frame_count` | `int` | 시퀀스의 프레임 개수입니다. |

## 팁 및 주의사항

- **목록 위치는 프레임 번호가 아닙니다.** 각 아티팩트의 `frame_number` 필드에 실제 시퀀스 프레임 번호가 들어 있으며, `skip` 사용 시 제외된 프레임이 있어도 목록에는 빈 자리가 생기지 않습니다.
- **가장 일반적인 레이아웃이 기준이 됩니다.** 프레임은 성공적으로 스캔된 대부분의 프레임이 공유하는 해상도 및 채널 레이아웃과 비교됩니다. 따라서 슬레이트 프레임 같은 예외 프레임이 제외됩니다 (`fail`인 경우에는 오류로 보고됩니다). 스캔된 프레임의 절반을 넘는 레이아웃이 없으면 노드가 실패합니다. 스캔에 실패한 프레임은 이 다수결에 포함되지 않습니다.
- **실행당 하나의 파트만 처리합니다.** 멀티파트 프레임의 경우 필요한 `part_index`마다 노드를 하나씩 추가하세요.

## 관련 항목

- [Read EXR](read_exr.md) — 시퀀스의 한 프레임을 직접 렌더링합니다.
- [EXR Sequence to Preview](exr_sequence_to_preview.md) — 전체 시퀀스를 비디오로 인코딩합니다.
- [Display EXR Part](display_exr_part.md) — 루프 안에서 각 프레임의 파트를 렌더링합니다.
