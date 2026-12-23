# Awesome-FullDuplexSDM [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/Ruiqi-Yan/Awesome-FullDuplexSDM)
A curated list of full-duplex spoken dialogue models.  
<img height=30 src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png"/> Welcome to PR if you want to add some resources.

### Legend

**Type** — what the entry actually gives you:

| Type | Meaning |
|:--|:--|
| **End-to-end** | A standalone full-duplex model: audio in, audio out, duplex behaviour learned inside the model. `(omni)` means it also takes vision. |
| **Cascaded** | A complete system assembled from separate parts (streaming ASR + LLM + TTS + a duplex controller). |
| **Component** | One piece of the puzzle — turn detection, semantic VAD, streaming TTS, retrieval, dialogue management. Needs a host system. |
| **Method** | A training recipe, reward model, or data scheme rather than a deployable system. |
| **Framework** | Engineering scaffolding for building/serving duplex systems. |

**Open** — what has been released:

| Open | Meaning |
|:--|:--|
| **Code + weights** | Public repo *and* released checkpoints. |
| **Code** | Public repo, no checkpoints released (or none linked). |
| **API / closed** | Usable as a product or API; nothing released. |
| **—** | Paper or tech report only. |
| **?** | Could not verify. |

**Year** is the year of first public release (arXiv v1, blog post, or repo). Entries without a dated paper are marked with the year they appeared publicly.


## Datasets
| Title | Year | Open | Relevant&nbsp;Resources |
|:--|:-:|:-:|:-:|
| **EmiliaDuplex: A Large-Scale Multilingual Full-Duplex Speech Dialogue Dataset** | 2026 | Data | [arXiv](https://arxiv.org/abs/2612.13684)/[Huggingface](https://huggingface.co/datasets/AmphionLive/EmiliaDuplex) |
| **otoSpeech-full-duplex-turn-104h: Full-Duplex Conversational Speech with Turn-Taking Annotations** | 2026 | Data | [Huggingface](https://huggingface.co/datasets/otoearth/otoSpeech-full-duplex-turn-104h)/[TurnBench](https://turnbench.sesame.com/)/[Catalog](https://www.fullduplex.ai/datasets/otospeech-fd-turn-104h) |
| **otoSpeech-full-duplex-task-oriented-20h: Full-Duplex Task-Oriented Conversations** | 2026 | Data | [Huggingface](https://huggingface.co/datasets/otoearth/otoSpeech-full-duplex-task-oriented-20h)/[Catalog](https://www.fullduplex.ai/datasets/otospeech-fd-task-20h) |
| **otoSpeech-full-duplex-280h: Full-Duplex Conversational Speech Dataset** | 2026 | Data | [Huggingface](https://huggingface.co/datasets/otoearth/otoSpeech-full-duplex-280h)/[Catalog](https://www.fullduplex.ai/datasets/otospeech-fd-280h) |
| **MultiTalk: Scaling Full-Duplex Speech Models to Long, Multi-Party, Bilingual Conversation** | 2026 | Data | [arXiv](https://arxiv.org/abs/2609.36903)/[Huggingface](https://huggingface.co/MultiTalk) |
| **DuplexDrama: A Synthesized Dialogue Dataset with Scenarios, Full-Duplex Behaviors, Expressive Speech, and Sound Events** | 2026 | Data | [arXiv](https://arxiv.org/abs/2609.12872)/[Demo](https://dunjie5465.github.io/duplexdrama-demo/) |
| **ConversationalVoice: Full-Duplex Speech Data from Real Conversations** | 2026 | Code | [arXiv](https://arxiv.org/abs/2609.08147)/[Github](https://github.com/avera-labs/ConversationalVoice)/[Demo](https://avera-labs.github.io/ConversationalVoice/) |
| **DuplexGen: Adaptive Synthesis of Human-AI Turn-Taking Dialogues** | 2026 | Data + code | [arXiv](https://arxiv.org/abs/2607.26178)/[Github](https://github.com/duplexgen/duplexgen-code)/[Huggingface](https://huggingface.co/DuplexGen)/[Demo](https://duplexgen.github.io/) |
| **DuplexChat: Constructing Speaker-Separated Full-Duplex Dialogue Speech at Scale for Spoken Dialogue Language Modeling** | 2026 | Data + code | [arXiv](https://arxiv.org/abs/2607.04941)/[Github](https://github.com/sarulab-speech/DuplexChat)/[Huggingface](https://huggingface.co/datasets/sarulab-speech/DuplexChat) |
| **SOMMELIER: Scalable Open Multi-turn Audio Pre-processing for Full-duplex Speech Language Models** | 2026 | Code (pipeline) | [arXiv](https://arxiv.org/abs/2603.25750)/[Demo](https://kyudan1.github.io/sommelier.github.io//)/[Github](https://github.com/naver-ai/sommelier)/[Blog](https://clova.ai/en/tech-blog/conversation-doesnt-wait-its-turn-sommelier-a-data-pipeline-for-real-time-conversational-voice-ai) |
| **SmoothConv & DuplexConv: Large-Scale Chinese Full-Duplex Speech Datasets for Conversational AI** | 2026 | Data + code | [Github](https://github.com/qualialabsAI/SmoothConv-DuplexConv)/[Demo](https://qualialabsai.github.io/SmoothConv-DuplexConv)/[Huggingface](https://huggingface.co/datasets/qualialabsAI) |
| **TURNS-2K** | 2025 | Data | [Github](https://github.com/latishab/turnsense)/[Huggingface](https://huggingface.co/datasets/latishab/turns-2k) |
| **Open-Source Full-Duplex Conversational Datasets for Natural and Interactive Speech Synthesis (MagicHub)** | 2025 | Data | [arXiv](https://arxiv.org/abs/2509.04093)/[Huggingface](https://huggingface.co/MagicHub) |
| **Seamless Interaction: Dyadic Audiovisual Motion Modeling and Large-Scale Dataset** | 2025 | Data + code | [arXiv](https://arxiv.org/abs/2506.22554)/[Github](https://github.com/facebookresearch/seamless-interaction)/[Huggingface](https://huggingface.co/datasets/facebook/seamless-interaction) |



## Models
| Title | Year | Type | Open | Relevant&nbsp;Resources |
|:--|:-:|:--|:-:|:-:|
| **Rush-Omni-2B** | 2026 | End-to-end (omni) | Code + weights | [Github](https://github.com/Shiyao-Huang/rush)/[Huggingface](https://huggingface.co/swmt/Rush-2B)/[Demo](https://huggingface.co/spaces/swmt/rush) |
| **AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2612.13684)/[Github](https://github.com/AmphionTeam/AmphionLive)/[Huggingface](https://huggingface.co/AmphionLive)/[Demo](https://amphionlive.github.io) |
| **Gemini 4 Live** | 2026 | End-to-end (omni) | API / closed | [Official Blog](https://blog.google/technology/ai/gemini-4-live/) |
| **Haru (Haru-4B & Haru-122B-A10B-Preview)** | 2026 | End-to-end | Code + weights | [Github](https://github.com/higurashi-ai/Haru)/[Huggingface](https://huggingface.co/collections/higurashi-ai/haru) |
| **Sophon-Realtime v2** | 2026 | End-to-end | Code + weights | [Github](https://github.com/adventists-ai/sophon-realtime)/[Huggingface](https://huggingface.co/adventists-ai/Sophon-Realtime-v2-29B)/[Demo](https://huggingface.co/spaces/adventists-ai/Sophon-Realtime-v2) |
| **RightNow Duplex (duplex-v0)** | 2026 | End-to-end | Code + weights | [Huggingface](https://huggingface.co/RightNowAI/duplex-v0) |
| **caramel-1** | 2026 | End-to-end | Code + weights | [Github](https://github.com/naklecha/caramel-1)/[Huggingface](https://huggingface.co/naklecha/caramel-1) |
| **GPT-Live / GPT-Live-1.1** | 2026 | End-to-end | API / closed | [Official Blog](https://openai.com/index/introducing-gpt-live/) |
| **MAI Realtime 1** | 2026 | End-to-end | API / closed | [Official Blog](https://microsoft.ai/news/introducing-mai-realtime-1/) |
| **Nuplex 1.0** | 2026 | End-to-end (omni) | API / closed | [Official Blog](https://nuancelabs.ai/blog/meet-emma-the-first-nuplex-persona) |
| **Duopra: From Full-Duplex Conversation to Full-Duplex Agency** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2611.25773)/[Github](https://github.com/cyChen2003/duopra)/[Huggingface](https://huggingface.co/Chechen123/Duopra)/[Demo](https://cychen2003.github.io/duopra/) |
| **Duo: A Reciprocal World Model for Full-Duplex Interaction** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2611.15131)/[Github](https://github.com/inclusionAI/Duo)/[Huggingface](https://huggingface.co/collections/inclusionAI/duo-v1)/[Demo](https://duo-v1.github.io/) |
| **Sophon-Realtime v1** | 2026 | Cascaded | Code + weights | [Github](https://github.com/adventists-ai/sophon-realtime)/[HF-Tag](https://huggingface.co/adventists-ai/Sophon-Realtime-32B-Tag)/[HF-Flash](https://huggingface.co/adventists-ai/Sophon-Realtime-32B-Flash) |
| **Decode Before You Hear: Speculative Listening for Chunk-Interleaved Full-Duplex Speech Language Models** | 2026 | Method | To be released | [arXiv](https://arxiv.org/abs/2611.06982)/[Github](https://github.com/petrichor20211/Speculative-Listening) |
| **Awaken: Efficient Full-Duplex Adaptation with Capability Retention** | 2026 | End-to-end | Code + weights | [Github](https://github.com/avera-labs/AwakenFullDuplex)/[Huggingface](https://huggingface.co/openmartdev/awaken-full-duplex)/[Demo](https://avera-labs.github.io/AwakenFullDuplex/) |
| **MuDuSi: A Multi-Agent Acoustic Simulator for Full-Duplex Speech Language Models** | 2026 | Framework | Code | [Github](https://github.com/KyuDan1/MuDuSi)/[Report](https://kyudan1.github.io/MuDuSi/paper/)/[Demo](https://kyudan1.github.io/MuDuSi/) |
| **NemotronLabs VoiceChat: An Open Full-duplex Speech-to-Speech Model with Tool Calling Capabilities** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2609.21967)/[Github](https://github.com/NVIDIA-NeMo/Speech/tree/nemotron-labs-voicechat)/[Huggingface](https://huggingface.co/nvidia/NVIDIA-NemotronLabs-VoiceChat-11B) |
| **Voice-Light: A Full-Duplex Cascaded Voice Agent with Causal Turn-Taking and Speculative Generation** | 2026 | Cascaded | Code + weights | [arXiv](https://arxiv.org/abs/2609.20995)/[Github](https://github.com/BertilBraun/Voice-Light)/[Demo](https://voice.bertil-braun.de) |
| **Jev-Interaction: System-One-Controlled Full-Duplex Voice Interaction** | 2026 | Cascaded | Code | [Github](https://github.com/native-bond-lab/Jev-Interaction)/[Demo](https://pupunpu-jev-interaction.hf.space/)/[PyPI](https://pypi.org/project/jev-interaction/) |
| **What Did I Just Say? Self-Listening for Full-Duplex Speech Models** | 2026 | Method | To be released | [arXiv](https://arxiv.org/abs/2609.05592)/[Github](https://github.com/FreedomIntelligence/LoopSpeech) |
| **Multi-Faceted Interactivity Alignment in Full-Duplex Speech Models** | 2026 | Method | Weights | [arXiv](https://arxiv.org/abs/2606.11167)/[Huggingface](https://huggingface.co/collections/kyutai/interactivity-alignment) |
| **MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction** | 2026 | End-to-end (omni) | Code + weights | [arXiv](https://arxiv.org/abs/2604.27393)/[Github](https://github.com/OpenBMB/MiniCPM-V)/[Huggingface](https://huggingface.co/openbmb/MiniCPM-o-4_5)/[Demo](https://openbmb.github.io/minicpm-o-4_5-omni/) |
| **Human-1 by Josh Talks: A Full-Duplex Conversational Modeling Framework in Hindi using Real-World Conversations** | 2026 | End-to-end | Weights | [arXiv](https://arxiv.org/abs/2604.23295)/[Huggingface](https://huggingface.co/VoiceArena/Human-1)/[Demo](https://ai.joshtalks.com/research/human-1) |
| **Raon-SpeechChat** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2605.23912)/[Github](https://github.com/krafton-ai/Raon-Speech)/[Huggingface](https://huggingface.co/KRAFTON/Raon-SpeechChat-9B) |
| **DuplexCascade: Full-Duplex Speech-to-Speech Dialogue with VAD-Free Cascaded ASR-LLM-TTS Pipeline and Micro-Turn Optimization** | 2026 | Cascaded | Code + weights | [arXiv](https://arxiv.org/abs/2603.09180)/[Github](https://github.com/sbintuitions/DuplexCascade)/[Huggingface](https://huggingface.co/sbintuitions/DuplexCascade) |
| **F-Actor: Controllable Conversational Behaviour in Full-Duplex Models** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2601.11329)/[Github](https://github.com/MaikeZuefle/f-actor)/[Huggingface](https://huggingface.co/maikezu/f-actor) |
| **Alba: LFM3-Audio-2B fine-tuned for full duplex on a 4 GB laptop GPU, with frozen tests and a failure analysis** | 2026 | End-to-end | Code + weights | [Github](https://github.com/Echolonius/alba-duplex-research) |
| **Dessa** | 2026 | End-to-end | - | [Demo](https://block.xyz/dessa) |
| **Integrate the Reward, Don't Sample It: Window Likelihood for Interruptions and Backchannels in Full-Duplex Speech Models** | 2026 | Method | — | [arXiv](https://arxiv.org/abs/2610.35581) |
| **Diagnosing and Mitigating Long-Session Degradation in Full-Duplex Speech Models** | 2026 | Method | Code | [arXiv](https://arxiv.org/abs/2610.34991)/[Github](https://github.com/KIMJUNHO333/dmlsd-fdsm-code)/[Demo](https://kimjunho333.github.io/dmlsd-fdsm/) |
| **Why Full-Duplex Speech Models Collapse in Long Conversations** | 2026 | Method | — | [arXiv](https://arxiv.org/abs/2610.32349) |
| **ELLSA 2: Full-Duplex Interaction with Speech, Expressions and Gestures** | 2026 | End-to-end (omni) | Code | [arXiv](https://arxiv.org/abs/2610.21452)/[Github](https://github.com/bytedance/SALMONN/tree/ELLSA2) |
| **Diffuplex: Full-duplex Spoken Language Modeling with Discrete Diffusion** | 2026 | End-to-end | To be released | [arXiv](https://arxiv.org/abs/2610.17780)/[Demo](https://cchen1436.github.io/diffuplex-website/) |
| **D2: High-Capability Full-Duplex Spoken Language Models from Half-Duplex Backbones** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2610.17124)/[Github](https://github.com/penguinfish1688/D2-dialogue-to-duplex)/[Huggingface](https://huggingface.co/penguinfish1688/dialogue-to-duplex)/[Demo](https://d2-duplex-demo.github.io/) |
| **RUBATO: Decoupled Clocks Allow Full-Duplex Models to Think as Fast as They Can** | 2026 | Method | — | [arXiv](https://arxiv.org/abs/2610.14299) |
| **SteerablePlex: Can We Steer Full-Duplex Models?** | 2026 | Method | — | [arXiv](https://arxiv.org/abs/2610.12201) |
| **DuplexAgent-RSI: Recursive Harness Improvement for Full-Duplex Voice Agent Collaboration** | 2026 | Framework | — | [arXiv](https://arxiv.org/abs/2610.11299) |
| **DuplexJev: Batched Speech Decisions Without Decoding** | 2026 | Component | Code + weights | [arXiv](https://arxiv.org/abs/2610.02638)/[Github](https://github.com/adventists-ai/duplexjev)/[Huggingface](https://huggingface.co/adventists-ai)/[Demo](https://adventists-ai.github.io/duplexjev/) |
| **CharDuplex: Building Character-Consistent Full-Duplex Spoken Dialogue Models** | 2026 | End-to-end | — | [arXiv](https://arxiv.org/abs/2609.34461) |
| **Context Spanning: A Communication Framework for Full-Duplex Speech Models and External LLM Backends** | 2026 | Component — retrieval | Code + weights | [arXiv](https://arxiv.org/abs/2609.33443)/[Github](https://github.com/mindlogic-ai/Context-Spanning)/[Huggingface](https://huggingface.co/mindlogicinc/context-spanning-7b) |
| **Realtime-Venus: A full-duplex interaction system with asynchronous delegation** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2609.13814)/[Github](https://github.com/inclusionAI/Realtime-Venus)/[Huggingface](https://huggingface.co/inclusionAI/Realtime-Venus)/[Demo](https://realtime-venus.github.io/) |
| **SteerDuplex: Steerable Duplex Speech Dialogue Models** | 2026 | End-to-end | To be released | [arXiv](https://arxiv.org/abs/2609.12623)/[Github](https://github.com/Utkarsh4430/SteerDuplex) |
| **Omni Interaction Agent Technical Report** | 2026 | Cascaded | Code + weights | [arXiv](https://arxiv.org/abs/2609.08977)/[Github](https://github.com/Omni-Interaction-Gander/Omni-Interaction-Agent)/[Huggingface](https://huggingface.co/Gander-Omni/Gander)/[Demo](https://omni-interaction-gander.github.io/Omni-Interaction-Agent) |
| **X2-Turn: Frame-Synchronous Dual-Head Modeling for Joint Streaming ASR and Turn State Prediction** | 2026 | Component — semantic VAD | Code + weights | [arXiv](https://arxiv.org/abs/2608.10878)/[Github](https://github.com/X-Square-Robot/X2-Turn)/[Huggingface](https://huggingface.co/x-square-robot/X2-Turn-4B-0812) |
| **JoyAI-Talker: Full-Duplex Speech Interactive Large Model Built for Empathetic Voice Agents** | 2026 | Cascaded | — | [arXiv](https://arxiv.org/abs/2608.01119) |
| **Qwen Audio Agent** | 2026 | Cascaded | Code | [Github](https://github.com/QwenAudio/qwen-audio-agent) |
| **Dual-Axis Generative Reward Model Toward Semantic and Turn-taking Robustness in Interactive Spoken Dialogue Models** | 2026 | Method | Code | [arXiv](https://arxiv.org/abs/2604.14920)/[Github](https://github.com/MM-Speech/DualAxisRM) |
| **DuplexOmni: Real-Time Listening, Seeing, Thinking, and Speaking for Full-Duplex Interaction** | 2026 | End-to-end (omni) | Code | [arXiv](https://arxiv.org/abs/2606.09186)/[Github](https://github.com/MuyeHuang/DuplexOmni) |
| **DuplexPO: Decoupling Conversational Dynamics in Full-Duplex Spoken Models through Reinforcement Learning** | 2026 | Method | Code | [arXiv](https://arxiv.org/abs/2607.07148)/[Github](https://github.com/LiYuxin44/DuplexPO_official) |
| **Hierarchical Acoustic-Semantic Modeling: Modality Separation and Semantic Coherence for Full-Duplex SLMs** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2607.06540)/[Github](https://github.com/HITsz-TMG/Lychee-FD)/[Huggingface](https://huggingface.co/HIT-TMG/Lychee-FD)/[Demo](https://hitsz-tmg.github.io/Lychee-FD/lychee-fd-showcase/) |
| **Moshi-Face: Integrating Facial Generation into Full-Duplex Spoken Dialogue Systems** | 2026 | End-to-end (omni) | — | [arXiv](https://arxiv.org/abs/2606.21970) |
| **BayLing-Duplex: Native Full-Duplex Speech Dialogue with a Single Autoregressive LLM** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2606.14528)/[Github](https://github.com/BayLing-Models/BayLing-Duplex)/[Huggingface](https://huggingface.co/BayLing-Models/BayLing-Duplex) |
| **DyaPlex: Full-Duplex Speech-Motion Model for Dyadic Interaction** | 2026 | End-to-end (omni) | — | [arXiv](https://arxiv.org/abs/2606.03874) |
| **TurnSense and TurnSense 1.1: Three-Class Semantic Turn Detection for Chinese and English Speech Interaction** | 2026 | Component — turn detection | Code + weights | [Github](https://github.com/Bairong-Xdynamics/TurnSense)/[Huggingface](https://huggingface.co/brgroup/TurnSense) |
| **DuplexSLA: A Full-Duplex Spoken Language Model with Synchronized Speech, Language, and Action** | 2026 | End-to-end | To be released | [arXiv](https://arxiv.org/abs/2605.20755)/[Github](https://github.com/hyzhang24/DuplexSLA)/[Demo](https://hyzhang24.github.io/DuplexSLA/) |
| **X-Talk: On the Underestimated Potential of Modular Speech-to-Speech Dialogue System** | 2025 | Cascaded | Code | [arXiv](https://arxiv.org/abs/2512.18706)/[Github](https://github.com/xcc-zach/xtalk)/[Demo](https://xtalk.sjtuxlance.com/) |
| **Unmute** | 2025 | Cascaded | Code + weights | [arXiv](https://arxiv.org/abs/2509.08753)/[Github](https://github.com/kyutai-labs/unmute)/[Demo](https://unmute.sh/) |
| **Reinforcement Learning Enhanced Full-Duplex Spoken Dialogue Language Models for Conversational Interactions** | 2026 | Method | — | [paper](https://openreview.net/pdf?id=QbLbXz8Idp) |
| **MoshiRAG: Asynchronous Knowledge Retrieval for Full-Duplex Speech Language Models** | 2026 | Component — retrieval | Code + weights | [arXiv](https://arxiv.org/abs/2604.12928)/[Github](https://github.com/kyutai-labs/moshi-rag)/[Huggingface](https://hf.co/collections/kyutai/moshirag-release) |
| **Seeduplex: Native Full-Duplex Speech LLM** | 2026 | End-to-end | API / closed | [Release](https://seed.bytedance.com/en/blog/introducing-seed-full-duplex-speech-llm-attentive-listening-robust-interference-suppression-enabling-more-natural-interaction)/[Blog](https://seed.bytedance.com/en/seeduplex) |
| **FastTurn: Unifying Acoustic and Streaming Semantic Cues for Low-Latency and Robust Turn Detection** | 2026 | Component — turn detection | — | [arXiv](https://arxiv.org/abs/2604.01897) |
| **JAL-Turn: Joint Acoustic-Linguistic Modeling for Real-Time and Robust Turn-Taking Detection in Full-Duplex Spoken Dialogue Systems** | 2026 | Component — turn detection | — | [arXiv](https://arxiv.org/abs/2603.26515) |
| **TurnGuide: Enhancing Meaningful Full Duplex Spoken Interactions via Dynamic Turn-Level Text-Speech Interleaving** | 2025 | Method | Code | [arXiv](https://arxiv.org/abs/2508.07375)/[Github](https://github.com/dreamtheater123/TurnGuide)/[Demo](https://dreamtheater123.github.io/TurnGuide-Demo/) |
| **Qwen3.5-Omni** | 2026 | End-to-end (omni) | API / closed | [Official Blog](https://qwen.ai/blog?id=qwen3.5-omni) |
| **Covo-Audio** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2602.09823)/[Github](https://github.com/Tencent/Covo-Audio)/[Huggingface](https://huggingface.co/tencent/Covo-Audio-Chat) |
| **SoulX-Duplug: Plug-and-Play Streaming State Prediction Module for Realtime Full-Duplex Speech Conversation** | 2026 | Component — semantic VAD | Code + weights | [arXiv](https://arxiv.org/abs/2603.14877)/[Github](https://github.com/Soul-AILab/SoulX-Duplug)/[Huggingface](https://huggingface.co/Soul-AILab/SoulX-Duplug-0.6B)/[Demo](https://soulx-duplug.sjtuxlance.com/) |
| **PHOENIX-VAD: STREAMING SEMANTIC ENDPOINT DETECTION FOR FULL-DUPLEX SPEECH INTERACTION** | 2025 | Component — VAD/endpointing | — | [arXiv](https://arxiv.org/abs/2509.20410) |
| **Turnsense: A Lightweight End-of-Utterance Detection Model** | 2025 | Component — turn detection | Code + weights | [Github](https://github.com/latishab/turnsense)/[Huggingface](https://huggingface.co/latishab/turnsense) |
| **EASY TURN: INTEGRATING ACOUSTIC AND LINGUISTIC MODALITIES FOR ROBUST TURN-TAKING IN FULL-DUPLEX SPOKEN DIALOGUE SYSTEMS** | 2025 | Component — turn detection | Code | [arXiv](https://arxiv.org/abs/2509.23938)/[Github](https://github.com/ASLP-lab/Easy-Turn)/[Demo](https://aslp-lab.github.io/Easy-Turn/) |
| **Fun-Audio-Chat** | 2025 | End-to-end | Code | [arXiv](https://arxiv.org/pdf/2512.20156)/[Github](https://github.com/FunAudioLLM/Fun-Audio-Chat)/[Demo](https://funaudiollm.github.io/funaudiochat) |
| **FireRedChat: A Pluggable, Full-Duplex Voice Interaction System with Cascaded and Semi-Cascaded Implementations** | 2025 | Cascaded | Code | [arXiv](https://arxiv.org/pdf/2509.06502)/[Github](https://github.com/FireRedTeam/FireRedChat)/[Demo](https://fireredteam.github.io/demos/firered_chat/) |
| **PERSONAPLEX: VOICE AND ROLE CONTROL FOR FULL DUPLEX CONVERSATIONAL SPEECH MODELS** | 2026 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2602.06053)/[Github](https://github.com/NVIDIA/personaplex)/[Huggingface](https://huggingface.co/nvidia/personaplex-7b-v1)/[Demo](https://research.nvidia.com/labs/adlr/personaplex/) |
| **VITA: Towards Open-Source Interactive Omni Multimodal LLM** | 2024 | End-to-end (omni) | Code + weights | [arXiv](https://arxiv.org/abs/2408.05211)/[Github](https://github.com/VITA-MLLM/VITA)/[Demo](https://vita-home.github.io/) |
| **A Full-duplex Speech Dialogue Scheme Based On Large Language Models** | 2024 | End-to-end | — | [arXiv](https://arxiv.org/abs/2405.19487) |
| **Freeze-Omni: A Smart and Low Latency Speech-to-speech Dialogue Model with Frozen LLM** | 2024 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2411.00774)/[Github](https://github.com/VITA-MLLM/Freeze-Omni) |
| **Moshi: a speech-text foundation model for real-time dialogue** | 2024 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2410.00037)/[Github](https://github.com/kyutai-labs/moshi) |
| **FlexDuo: A Pluggable System for Enabling Full-Duplex Capabilities in Speech Dialogue Systems** | 2025 | Component — duplex control | — | [arXiv](https://arxiv.org/abs/2502.13472) |
| **MinMo: A Multimodal Large Language Model for Seamless Voice Interaction** | 2025 | End-to-end | — | [arXiv](https://arxiv.org/abs/2501.06282)/[Demo](https://funaudiollm.github.io/minmo/) |
| **SoulX-DuoVoice** | 2025 | End-to-end | ? | [Unofficial Intro](https://zhuanlan.zhihu.com/p/1926352123244832218) |
| **SALMONN-omni: A Standalone Speech LLM without Codec Injection for Full-duplex Conversation** | 2025 | End-to-end | Code | [arXiv](https://arxiv.org/abs/2505.17060)/[Github](https://github.com/bytedance/SALMONN) |
| **CleanS2S: Single-file Framework for Proactive Speech-to-Speech Interaction** | 2025 | Framework | Code | [arXiv](https://arxiv.org/abs/2506.01268)/[Github](https://github.com/opendilab/CleanS2S) |
| **Mini-Omni2: Towards Open-source GPT-4o with Vision, Speech and Duplex Capabilities** | 2024 | End-to-end (omni) | Code + weights | [arXiv](https://arxiv.org/abs/2410.11190)/[Github](https://github.com/gpt-omni/mini-omni2) |
| **Real-Time Textless Dialogue Generation** | 2025 | End-to-end | Code | [arXiv](https://arxiv.org/abs/2501.04877)/[Github](https://github.com/mailong25/rts2s-dg)/[Demo](https://mailong25.github.io/rts2s-dg/) |
| **Language Model Can Listen While Speaking** | 2024 | End-to-end | — | [arXiv](https://arxiv.org/abs/2408.02622)/[Demo](https://ziyang.tech/LSLM/) |
| **Parrot: Seamless Spoken Dialogue Interaction with Double-Channel Large Language Models** | 2024 | End-to-end | — | [Paper](https://openreview.net/pdf?id=73EDGbG6mB) |
| **Beyond Turn-Based Interfaces: Synchronous LLMs as Full-Duplex Dialogue Agents** | 2024 | End-to-end | — | [arXiv](https://arxiv.org/abs/2409.15594)/[Demo](https://syncllm.cs.washington.edu/) |
| **LLM-Enhanced Dialogue Management for Full-Duplex Spoken Dialogue Systems** | 2025 | Component — dialogue mgmt | — | [arXiv](https://arxiv.org/abs/2502.14145) |
| **Duplex Conversation: Towards Human-like Interaction in Spoken Dialogue Systems** | 2022 | Cascaded | — | [arXiv](https://arxiv.org/abs/2205.15060) |
| **Generative Spoken Dialogue Language Modeling** | 2022 | End-to-end | Code + weights | [arXiv](https://arxiv.org/abs/2203.16502)/[Github](https://github.com/facebookresearch/fairseq/tree/main/examples/textless_nlp/dgslm)/[Demo](https://speechbot.github.io/dgslm/) |
| **Duplex Conversation in Outbound Agent System** | 2021 | Cascaded | — | [Paper](https://www.isca-archive.org/interspeech_2021/jin21b_interspeech.html) |
| **OmniFlatten: An End-to-end GPT Model for Seamless Voice Conversation** | 2024 | End-to-end | — | [arXiv](https://arxiv.org/abs/2410.17799)/[Demo](https://omniflatten.github.io/) |
| **DuplexMamba: Enhancing Real-time Speech Conversations with Duplex and Streaming Capabilities** | 2025 | End-to-end | Code | [arXiv](https://arxiv.org/abs/2502.11123)/[Github](https://github.com/khfs/DuplexMamba) |
| **Beyond the Turn-Based Game: Enabling Real-Time Conversations with Duplex Models** | 2024 | Method | Code + data | [arXiv](https://arxiv.org/abs/2406.15718)/[Github](https://github.com/thunlp/duplex-model)/[HuggingFace](https://huggingface.co/datasets/xinrongzhang2022/Duplex-UltraChat) |
| **KAME: Tandem Architecture for Enhancing Knowledge in Real-Time Speech-to-Speech Conversational AI** | 2025 | Component — retrieval | Code + weights | [arXiv](https://arxiv.org/abs/2510.02327)/[Github](https://github.com/SakanaAI/kame)/[HuggingFace](https://huggingface.co/SakanaAI/kame) |
| **VoXtream: Full-Stream Text-to-Speech with Extremely Low Latency** | 2025 | Component — streaming TTS | Code | [arXiv](https://arxiv.org/pdf/2509.15969)/[Github](https://github.com/herimor/voxtream)/[Demo](https://herimor.github.io/voxtream/) |
| **VoXtream2: Full-stream TTS with dynamic speaking rate control** | 2026 | Component — streaming TTS | Code | [arXiv](https://arxiv.org/abs/2603.13518)/[Github](https://github.com/herimor/voxtream)/[Demo](https://herimor.github.io/voxtream2/) |



## Benchmark
| Title | Year | Relevant&nbsp;Resources |
|:--|:-:|:-:|
| **AICC Bench: Do Full-Duplex Assistants Search When Needed and Deliver Correct Answers in Time?** | 2026 | [arXiv](https://arxiv.org/abs/2612.30293)/[Dataset](https://huggingface.co/datasets/sungguk/aicc-bench)/[Demo](https://sunggukcha.github.io/aicc-bench/) |
| **AV-DuplexBench: Benchmarking Interaction Dynamics in Full-Duplex Audio-Visual Dialogue** | 2026 | [arXiv](https://arxiv.org/abs/2612.11004)/[Github](https://github.com/SeerRay-Lab/AV-DuplexBench) |
| **Joi-Bench-Task: Benchmarking Task Coordination in Full-duplex Voice Agents through Interactive Simulation** | 2026 | [arXiv](https://arxiv.org/abs/2611.12118) |
| **InteractionBench: Measuring Timing, Task Accuracy, Whisper and Volume, and Grounding in Real-Time Voice Systems** | 2026 | [arXiv](https://arxiv.org/abs/2611.02430)/[Github](https://github.com/avera-labs/InteractionBench)/[Demo](https://avera-labs.github.io/InteractionBench/) |
| **FD-LHB: Why Full-Duplex Speech Models Collapse in Long Conversations** | 2026 | [arXiv](https://arxiv.org/abs/2610.32349) |
| **DuplexLedger: Benchmarking Transactional Memory in Full-Duplex Speech Agents** | 2026 | [arXiv](https://arxiv.org/abs/2610.27581)/[Github](https://github.com/lyx-researcher/DuplexLedger)/[Dataset](https://huggingface.co/datasets/dontdef/DuplexLedger) |
| **DyaFDB: Conversation Is a Two-Body Problem: Dyadic Evaluation of Full-Duplex Dialogue Models** | 2026 | [arXiv](https://arxiv.org/abs/2610.08125) |
| **LateIntent-Bench: When Intent Arrives Late: A Benchmark for Full-Duplex Speech Models under Delayed Intent Revelation** | 2026 | [arXiv](https://arxiv.org/abs/2610.00272) |
| **DuplexAct-Bench: Broadening Full-Duplex Speech Evaluation toward Proactive Interaction across Diverse Behavioral Requirements** | 2026 | [arXiv](https://arxiv.org/abs/2609.39446)/[Demo](https://alitaxky.icu/DuplexAct-Bench/) |
| **APEX-Voice: Can Voice Agents Complete Professional Workflows Through Full-Duplex Interaction** | 2026 | [arXiv](https://arxiv.org/abs/2609.34973)/[Github](https://github.com/apex-voice/code)/[Dataset](https://huggingface.co/datasets/puneetUMD/APEX-Voice) |
| **Duplex-MPE: Benchmarking Multi-Party Interaction in Full-Duplex Dialogue** | 2026 | [arXiv](https://arxiv.org/abs/2609.31948)/[Demo](https://step-out.github.io/Duplex-MPE-Page/)/[Dataset](https://huggingface.co/datasets/ChengqianMa/Duplex-MPE) |
| **DuplexSpeechBench-IFEval: Evaluating Implicit Instruction Following in Full-Duplex Voice Agents** | 2026 | [arXiv](https://arxiv.org/abs/2609.03423)/[Dataset](https://huggingface.co/datasets/puneetUMD/DSB-IFEval) |
| **DuplexWorld: Can voice agents help you get through the day?** | 2026 | [arXiv](https://arxiv.org/abs/2608.10716)/[Demo](https://duplexworld.github.io) |
| **M3-DuplexBench: A Multi-Turn, Multilingual, Multidomain Benchmark for Full-Duplex Spoken Dialogue Models** | 2026 | [arXiv](https://arxiv.org/abs/2607.29125)/[Github](https://github.com/nttcslab-sp/m3-duplexbench) |
| **VideoFDB: Evaluating Full-Duplex Vision-Speech Capabilities in Conversational Agents** | 2026 | [arXiv](https://arxiv.org/abs/2605.30256)/[Demo](https://research.nvidia.com/labs/amri/projects/video-fdb/)/[Dataset](https://huggingface.co/datasets/nvidia/video-full-duplex-benchmark) |
| **Omni-DuplexEval: Evaluating Real-time Duplex Omni-modal Interaction** | 2026 | [arXiv](https://arxiv.org/abs/2605.17360)/[Github](https://github.com/OpenBMB/Omni-DuplexEval)/[Dataset](https://huggingface.co/datasets/Hothan/Omni-DuplexEval) |
| **SocialOmni: Benchmarking Audio-Visual Social Interactivity in Omni Models** (offline turn-entry evaluation) | 2026 | [arXiv](https://arxiv.org/abs/2603.16859v4)/[Dataset](https://huggingface.co/datasets/alexisty/SocialOmni)/[Github](https://github.com/MAC-AutoML/SocialOmni) |
| **τ-Voice: Benchmarking Full-Duplex Voice Agents on Real-World Domains** | 2026 | [arXiv](https://arxiv.org/abs/2603.13686)/[Github](https://github.com/sierra-research/tau2-bench) |
| **TurnNat: Automatic Evaluation of Turn-Taking Naturalness in Dyadic Spoken Dialogue** | 2026 | [arXiv](https://arxiv.org/abs/2607.01345)/[Github](https://github.com/TedZhangHao/turn-taking-naturalness) |
| **TurnBench: A Multi-Domain Benchmark for Turn-Taking Dynamics in Spoken Dialogue** | 2026 | [arXiv](https://arxiv.org/abs/2608.25218)/[Demo](https://turnbench.sesame.com/)/[Dataset](https://turnbench.sesame.com/conversations)/[Github](https://github.com/SesameAILabs/turnbench) |
| **Game-Time: Evaluating Temporal Dynamics in Spoken Language Models** | 2025 | [arXiv](https://arxiv.org/abs/2509.26388)/[Demo](https://ga642381.github.io/Game-Time)/[Dataset](https://huggingface.co/datasets/gametime-benchmark/gametime) |
| **Semantic-Aware Interruption Detection in Spoken Dialogue Systems: Benchmark, Metric, and Model** | 2026 | [arXiv](https://arxiv.org/abs/2603.24144)/[Github](https://github.com/xkx-hub/SID-bench) |
| **Full-Duplex Interaction in Spoken Dialogue Systems: A Comprehensive Study from the ICASSP 2026 HumDial Challenge** | 2026 | [arXiv](https://arxiv.org/abs/2604.21406)/[Github](https://github.com/ASLP-lab/HumDial-FDBench)/[Dataset](https://huggingface.co/datasets/ASLP-lab/HumDial-FDBench) |
| **Full-Duplex-Bench-v3: Benchmarking Tool Use for Full-Duplex Voice Agents Under Real-World Disfluency** | 2026 | [arXiv](https://arxiv.org/abs/2604.04847)/[Github](https://github.com/DanielLin94144/Full-Duplex-Bench)/[Demo](https://daniellin94144.github.io/FDB-v3-demo) |
| **Full-Duplex-Bench-v2: A Multi-Turn Evaluation Framework for Duplex Dialogue Systems with an Automated Examiner** | 2025 | [arXiv](https://arxiv.org/abs/2510.07838)/[Github](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| **FULL-DUPLEX-BENCH V1.5: Evaluating Overlap Handling for Full-Duplex Speech Models** | 2025 | [arXiv](https://arxiv.org/abs/2507.23159)/[Github](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| **Full-Duplex-Bench: A Benchmark to Evaluate Full-duplex Spoken Dialogue Models on Turn-taking Capabilities** | 2025 | [arXiv](https://arxiv.org/abs/2503.04721)/[Github](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| **MTR-DuplexBench: Towards a Comprehensive Evaluation of Multi-Round Conversations for Full-Duplex Speech Language Models** | 2025 | [arXiv](https://arxiv.org/abs/2511.10262)/[Github](https://github.com/ZhangHe0918/MTR-DuplexBench)/[Dataset](https://huggingface.co/datasets/Jeff0918/MTR-DuplexBench) |
| **FD-Bench: A Full-Duplex Benchmarking Pipeline Designed for Full Duplex Spoken Dialogue Systems** | 2025 | [arXiv](https://arxiv.org/abs/2507.19040)/[Github](https://github.com/pengyizhou/FD-Bench)/[Dataset](https://huggingface.co/collections/pengyizhou/fd-bench-audio-68674bd6de6feea91ba3ce37) |
| **Talking Turns: Benchmarking Audio Foundation Models on Turn-Taking Dynamics** | 2025 | [arXiv](https://arxiv.org/abs/2503.01174) |



## Survey
| Title | Year | Relevant&nbsp;Resources |
|:--|:-:|:-:|
| **A Survey of Full-Duplex Spoken Dialogue Systems: Architectural Hierarchy, Interaction Ontology, and Decision State Machine** | 2026 | [arXiv](https://arxiv.org/abs/2606.19453)/[Github](https://github.com/DuplexLM/DuplexSurvey) |
| **From Turn-Taking to Synchronous Dialogue: A Survey of Full-Duplex Spoken Language Models** | 2025 | [arXiv](https://arxiv.org/abs/2509.14515)/[Github](https://github.com/elpsykongloo/FD-SLMs) |


