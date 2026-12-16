# 완전한 로컬 파이프라인 실행하기 (Running a Fully Local Pipeline) {: #running-a-fully-local-pipeline }

텍스트용 로컬 LLM과 이미지 및 비디오용 Diffusion Library를 사용하여 모든 모델이 자신의 머신에서 실행되는 워크플로우를 구축할 수 있습니다. 이렇게 하면 프롬프트, 생성된 이미지, 워크플로우가 모두 해당 머신에만 머무릅니다. 이 페이지에서는 설정 과정을 순서대로 안내하고 각 단계를 자세히 다루는 페이지로 연결합니다.

## 온라인으로 유지되는 항목 (What stays online) {: #what-stays-online }

Griptape Nodes는 실행되는 동안 라이선스 세션이 필요합니다. 시작할 때 Griptape Cloud 또는 스튜디오의 [Admin Server](../enterprise/admin_server.md)에서 세션을 받아 주기적으로 갱신합니다. 워크플로우 콘텐츠는 해당 교환에 전혀 포함되지 않습니다. [Griptape Cloud와 통신하는 항목](../architecture.md#what-talks-to-griptape-cloud)에서 통신하는 모든 항목을 확인할 수 있습니다.

초기 설정에도 인터넷이 필요합니다. 라이브러리, Python 패키지, 각 모델을 설치하는 것은 모두 다운로드 작업입니다. 이러한 항목들이 머신에 준비되면 [설정 후 네트워크 차단하기](#cut-the-network-after-setup)에 설명된 대로 추가 다운로드를 차단할 수 있습니다.

## 1. 머신에서 에디터 실행하기 (1. Run the editor on your machine) {: #1-run-the-editor-on-your-machine }

Griptape Nodes Desktop을 사용하는 경우 이 단계는 이미 완료된 것입니다. 데스크톱 앱은 머신에서 에디터를 실행하고 엔진에 직접 연결합니다.

`gtn`으로 엔진을 실행하는 경우 [로컬에서 에디터 실행하기](local_editor.md)를 따르세요. 그렇지 않으면 에디터가 `nodes.griptape.ai`에서 로드되고 이벤트가 Griptape Cloud를 통과합니다.

## 2. 로컬 LLM 설정하기 (2. Set up a local LLM) {: #2-set-up-a-local-llm }

[Ollama](agent/providers/ollama.md) 또는 [LM Studio](agent/providers/lm_studio.md)를 설치하고 그 안에서 모델을 다운로드한 다음, **Settings → Agent Settings** 아래에 프로바이더로 추가하세요. 두 페이지 모두 자세한 과정을 안내합니다.

에이전트 사이드바는 처음에 메시지를 호스팅된 모델로 보내는 Griptape Cloud로 설정되어 있습니다. 메시지를 로컬에 유지하려면 **Model** 드롭다운의 Ollama 또는 LM Studio 프로바이더 아래에서 모델을 선택하세요. 워크플로우에서도 Agent 노드의 `provider` 파라미터를 동일한 방식으로 설정합니다.

## 3. Diffusion Library 설치하기 (3. Install the Diffusion Library) {: #3-install-the-diffusion-library }

[Diffusion Library](../libraries/diffusers/index.md)는 Hugging Face Diffusers를 사용하여 이미지 및 비디오 모델을 실행합니다. NVIDIA 그래픽 카드(CUDA) 또는 Apple Silicon Mac(MPS)이 필요합니다.

1. **Manage → Library Management**를 엽니다.
1. **Add Library**를 클릭하고 `https://github.com/griptape-ai/griptape-nodes-library-diffusers`를 붙여넣습니다.
1. **Install**을 클릭합니다.

첫 설치 시에는 PyTorch와 라이브러리의 나머지 의존성을 다운로드하므로 시간이 다소 걸립니다.

## 4. 첫 번째 이미지 만들기 (4. Make your first image) {: #4-make-your-first-image }

**Text2Image** 템플릿을 엽니다. 모델이 디스크에 준비될 때까지 Build Pipeline 노드에 **Open Model Manager to Download** 버튼이 표시됩니다. 버튼을 클릭하고 다운로드가 완료될 때까지 기다린 후 프롬프트를 입력하고 워크플로우를 실행하세요. [Text2Image](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/workflows/Text2Image.md)에서 각 노드를 자세히 설명합니다.

FLUX.1 dev 같은 일부 모델은 접근이 제한(gated)되어 있습니다. Model Manager가 이러한 모델을 다운로드하려면 먼저 Hugging Face에서 약관에 동의하고 `HF_TOKEN`을 추가해야 합니다. 자세한 내용은 [Hugging Face와 Diffusers](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/guides/hugging-face-and-diffusers.md)를 참조하세요.

## 5. 그래픽 카드에 맞게 모델 조정하기 (5. Fit the model to your graphics card) {: #5-fit-the-model-to-your-graphics-card }

이미지 및 비디오 모델은 크기가 크며, 가장 흔한 실패 원인은 그래픽 카드 메모리 부족입니다. [Estimate Pipeline Memory](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/nodes/PipelineMemoryEstimateNode.md) 노드는 실행을 시작하기 전에 필요한 메모리 양을 알려줍니다.

모델이 메모리에 맞지 않는 경우 Build Pipeline에는 양자화(quantization), fp8 캐스팅, CPU 오프로드(offload) 등 속도나 품질을 메모리와 맞바꾸는 설정이 있습니다. 어떤 설정이 효과적인지는 하드웨어에 따라 다르며 NVIDIA 카드와 Mac은 다르게 동작합니다. [메모리 설정](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/guides/how-pipelines-work.md#memory-settings)에서 각 설정을 설명하고 두 환경 모두에 대한 시작점을 제공합니다. 또한 동일한 세션에서 Advanced Media Library를 함께 사용할 때 메모리가 부족해질 수 있는 이유도 설명합니다.

## 설정 후 네트워크 차단하기 (Cut the network after setup) {: #cut-the-network-after-setup }

모델 다운로드가 완료되면 Griptape Nodes를 시작하기 전에 `HF_HUB_OFFLINE=1`을 설정하세요. 캐시된 모델은 계속 작동하며 Hugging Face에서 추가로 가져오는 항목은 없습니다. 이 설정이 켜져 있는 동안에는 Model Manager에서 검색하거나 다운로드할 수 없습니다. 그 외에 변경되는 사항은 [다운로드 차단하기](integrations/hugging_face.md#block-downloads)에서 다루며, 네트워크 드라이브에 모델을 보관하는 방법은 [공유 또는 관리형 캐시 사용하기](integrations/hugging_face.md#use-a-shared-or-managed-cache)에서 다룹니다.

인터넷 연결이 전혀 없는 머신의 경우 [오프라인 및 프록시 설치](../offline_and_proxy_installs.md#without-internet-access)에서 라이브러리, 패키지, 모델을 가져오는 방법을 설명합니다.

## 워크플로우를 로컬로 유지하기 (Keeping a workflow local) {: #keeping-a-workflow-local }

워크플로우가 로컬로 유지되는 정도는 사용하는 노드에 달려 있습니다. OpenAI나 Griptape Cloud처럼 호스팅된 프로바이더를 호출하는 노드는 에디터가 어디서 실행되든 관계없이 입력을 해당 프로바이더로 보냅니다. 이미지와 비디오에는 Diffusion Library 노드를 사용하고, 텍스트에는 Ollama 또는 LM Studio로 설정된 Agent 노드를 사용하세요.

Build Pipeline은 Diffusers 형식의 Hugging Face 저장소에서만 모델을 로드하므로 모델 사이트에서 받은 단일 `.safetensors` 체크포인트는 전체 모델로 로드되지 않습니다. [Hugging Face와 Diffusers](https://github.com/griptape-ai/griptape-nodes-library-diffusers/blob/main/docs/guides/hugging-face-and-diffusers.md#how-the-two-fit-together)에서 해당 형식과 대안을 설명합니다.
