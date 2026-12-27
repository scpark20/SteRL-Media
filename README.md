<p align="center"><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html"><img src="images/cover.png" width="100%" alt="Media Generation에 적용된 강화학습 기법 총정리 교과서"></a></p>

<p align="center">
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html"><img src="images/btn_book.png" height="44" alt="책 읽기"></a>
</p>

# Media Generation에 적용된 강화학습 기법 총정리 교과서

그림, 말소리, 음악, 영상을 만드는 model을 강화학습으로 더 잘하게 만드는 방법을 한 권에 모았습니다. DDPO와 Flow-GRPO, DiffusionNFT, DRaFT, Diffusion-DPO부터 TTS의 GRPO, 영상과 소리를 함께 만드는 model까지 다룹니다. 방법마다 이야기, 식의 유도, tensor shape를 적은 수도코드, 장단점이 있고, 작은 생성 model로 직접 돌려 비교했습니다.

> 페이지 주소: **<https://scpark20.github.io/SteRL-Media/media_rl_book.html>**

## 차례

장이나 절을 누르면 책의 그 자리가 바로 열립니다.

<table>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c1">1. Media generation을 강화학습으로 보기</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s1.1">1.1 Media generation이 하는 일</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s1.2">1.2 noise를 걷어 내는 model: flow matching</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s1.3">1.3 만드는 일을 강화학습의 말로</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s1.4">1.4 이 책의 작은 생성 model</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s1.5">1.5 고치는 길 여섯 갈래</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c2">2. 점수를 만든다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.1">2.1 사람의 비교로 배우는 reward model</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.2">2.2 소리와 영상의 점수</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.3">2.3 규칙과 VLM으로 매기는 점수</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.4">2.4 Reward hacking과 다양성</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c3">3. 점수만큼 확률을 고친다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.1">3.1 RWR과 RAFT</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.2">3.2 DDPO</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.3">3.3 DPOK</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.4">3.4 Flow에 noise 섞기</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.5">3.5 Flow-GRPO와 DanceGRPO</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.6">3.6 GRPO를 고친 판</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c4">4. 확률 없이 배운다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.1">4.1 DiffusionNFT</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.2">4.2 AWM</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.3">4.3 On-policy distillation</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c5">5. 점수의 기울기를 흘려보낸다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.1">5.1 ReFL</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.2">5.2 DRaFT와 AlignProp</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.3">5.3 DiffRO</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c6">6. 둘을 비교해 배운다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.1">6.1 Diffusion-DPO</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.2">6.2 Flow-DPO와 영상의 DPO</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.3">6.3 Diffusion-KTO</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.4">6.4 소리의 DPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c7">7. Token과 여러 미디어</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.1">7.1 그림 token의 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.2">7.2 TTS의 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.3">7.3 음악</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.4">7.4 영상과 소리를 함께</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.5">7.5 배우지 않고 고르기</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#c8">8. 총정리</a></h3>
<p><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s8.1">8.1 한눈에</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s8.2">8.2 작은 model의 성적</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s8.3">8.3 어떤 model이 무엇을 썼나</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s8.4">8.4 무엇을 고를까</a><br>
<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s8.5">8.5 공부하는 순서</a></p>
</td>
</tr>
</table>

## 작은 생성 model로 돌려 본 정답률과 다양성

글대로 도형을 그리는 작은 model로 직접 돌려 잰 값입니다. 3번의 평균입니다. 다양성은 맞는 그림 아홉 장을 고르게 만들수록 큽니다. 큰 model에서의 순위가 아닙니다.

<a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s8.2"><picture><source media="(prefers-color-scheme: dark)" srcset="images/result_dark.png"><img src="images/result_light.png" width="100%" alt="방법마다 배운 뒤의 정답률과 다양성"></picture></a>

## 다루는 방법

| 절 | 방법 | 한 줄로 | 논문 | 코드 | 작은 model의 정답률 |
|---|---|---|---|---|---:|
| [2.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.1) | **Reward model** | 사람의 비교를 배워 그림과 영상에 점수를 매긴다 | [ImageReward](https://arxiv.org/abs/2304.05977)<br>[HPSv3](https://arxiv.org/abs/2508.03789)<br>[VideoReward](https://arxiv.org/abs/2501.13918) | [VideoAlign](https://github.com/KlingAIResearch/VideoAlign/blob/219ab9db64c045e5181a2202d11f686439351292/trainer.py#L440-L451) |  |
| [2.4](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.4) | **Reward hacking 막기** | 점수의 허점을 파고들지 못하게 처음 model에 묶어 둔다 | [GARDO](https://arxiv.org/abs/2512.24138) |  |  |
| [3.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.1) | **RWR, RAFT** | 만든 것 가운데 좋은 것을 더 크게 따라 배운다 | [RWR](https://arxiv.org/abs/2302.12192)<br>[RAFT](https://arxiv.org/abs/2304.06767) |  | RWR + W2 68%<br>RAFT + W2 70% |
| [3.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.2) | **DDPO** | noise를 걷는 걸음을 action으로 보고 PPO를 쓴다 | [DDPO](https://arxiv.org/abs/2305.13301) | [ddpo-pytorch](https://github.com/kvablack/ddpo-pytorch/blob/1958463f020112c9a7bc85768d296daacc2e1b4b/scripts/train.py#L539-L551) | 49% |
| [3.3](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.3) | **DPOK** | 처음 model에서 멀어지는 만큼 KL로 벌을 준다 | [DPOK](https://arxiv.org/abs/2305.16381) |  | 65% |
| [3.5](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.5) | **Flow-GRPO, DanceGRPO** | flow에 noise를 섞고 같은 글의 그림끼리 비교한다 | [Flow-GRPO](https://arxiv.org/abs/2505.05470)<br>[DanceGRPO](https://arxiv.org/abs/2505.07818) | [flow_grpo](https://github.com/yifan123/flow_grpo/blob/879042cf5707f8b90daa98d147d7deac2317c5da/scripts/train_sd3.py#L886-L902) | GRPO 51%<br>GRPO + KL 64% |
| [3.6](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.6) | **MixGRPO** | 몇 걸음에만 noise를 섞는다 | [MixGRPO](https://arxiv.org/abs/2507.21802) |  | 67% |
| [4.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.1) | **DiffusionNFT** | 확률 없이 좋은 쪽으로 가고 나쁜 쪽에서 멀어진다 | [DiffusionNFT](https://arxiv.org/abs/2509.16117) | [DiffusionNFT](https://github.com/NVlabs/DiffusionNFT/blob/cbb14f84b8312b620390dfcbe2fab69c1383b104/scripts/train_nft_sd3.py#L934-L960) | NFT 98%<br>NFT + W2 96% |
| [4.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.2) | **AWM** | flow matching loss에 advantage를 곱한다 | [AWM](https://arxiv.org/abs/2509.25050) | [advantage_weighted_matching](https://github.com/scxue/advantage_weighted_matching/blob/5513aef7f4d9a12617f550b79dcdbdab18d9e8d5/advantage_weighted_matching/scripts/train_sd3_awm.py#L307-L1543) | 91% |
| [4.3](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.3) | **On-policy distillation** | 한 가지씩 잘하는 teacher를 student 하나로 모은다 | [Flow-OPD](https://arxiv.org/abs/2605.08063) |  |  |
| [5.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.1) | **ReFL** | 마지막 한 걸음만 점수의 기울기로 고친다 | [ImageReward](https://arxiv.org/abs/2304.05977) | [ImageReward](https://github.com/zai-org/ImageReward/blob/78f8051059b34fef8e0032ccb40561c23a2ddbbb/ImageReward/ReFL.py#L717-L756) |  |
| [5.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.2) | **DRaFT, AlignProp** | 점수의 기울기를 여러 걸음 거슬러 보낸다 | [DRaFT](https://arxiv.org/abs/2309.17400)<br>[AlignProp](https://arxiv.org/abs/2310.03739) | [AlignProp](https://github.com/mihirp1998/AlignProp/blob/5e950b3f16ded622df15f4bea2eec93f88962f2b/sd_pipeline.py#L200-L238) | DRaFT + W2 53%<br>AlignProp + W2 28% |
| [5.3](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.3) | **DiffRO** | 소리 token을 고르는 일을 미분되게 바꾼다 | [CosyVoice 3](https://arxiv.org/abs/2505.17589) |  |  |
| [6.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.1) | **Diffusion-DPO** | 둘을 비교한 결과로 바로 배운다 | [Diffusion-DPO](https://arxiv.org/abs/2311.12908) | [DiffusionDPO](https://github.com/SalesforceAIResearch/DiffusionDPO/blob/94b27400071d6b86e5cc3d11d94b9648c99c40b1/train.py#L1125-L1145) | 57% |
| [6.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.2) | **Flow-DPO, online DPO** | 영상의 짝으로 배우고, 짝을 새로 만들어 간다 | [Flow-DPO](https://arxiv.org/abs/2501.13918) |  | 52% |
| [6.3](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.3) | **Diffusion-KTO** | 짝 없이 좋아요와 싫어요로 배운다 | [Diffusion-KTO](https://arxiv.org/abs/2404.04465) |  | 67% |
| [6.4](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.4) | **소리의 DPO** | 소리 token과 소리 latent를 짝으로 고친다 | [Tango 2](https://arxiv.org/abs/2404.09956) | [CosyVoice](https://github.com/QwenAudio/CosyVoice/blob/06becc8476ae40d1cb9afe8143e7311e650a301c/cosyvoice/utils/losses.py#L42-L53) |  |
| [7.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.1) | **그림 token의 GRPO** | token을 하나씩 쓰는 그림 model을 가르친다 | [T2I-R1](https://arxiv.org/abs/2505.00703) |  |  |
| [7.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.2) | **TTS의 GRPO** | 받아쓰기와 억양을 함께 점수로 준다 |  | [CosyVoice](https://github.com/QwenAudio/CosyVoice/blob/06becc8476ae40d1cb9afe8143e7311e650a301c/examples/grpo/cosyvoice2/token2wav_asr_server.py#L213-L232) |  |
| [7.3](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.3) | **음악** | 사람이 고른 음악으로 reward model을 배운다 | [MusicRL](https://arxiv.org/abs/2402.04229) |  |  |
| [7.4](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.4) | **영상과 소리를 함께** | 점수마다 맡은 갈래에 나눠 준다 | [OmniNFT](https://arxiv.org/abs/2605.12480) |  |  |
| [7.5](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.5) | **Best-of-N** | 배우지 않고 여럿 만들어 고른다 |  |  |  |

## 어떤 model이 무엇을 썼나

논문과 기술 보고서에 적힌 것만 옮겼습니다.

| Model | 방법 | 무엇을 했나 |
|---|---|---|
| [HunyuanImage 3.0](https://arxiv.org/abs/2509.23951)<br>그림 | DPO, MixGRPO, SRPO | 차례로 이어 썼다 |
| [LongCat-Image](https://arxiv.org/abs/2512.07584)<br>그림 | DPO, GRPO, MPO | DPO로 크게 고친 뒤 GRPO나 MPO로 다듬었다 |
| [DeepGen 1.0](https://arxiv.org/abs/2602.12205)<br>그림 | MR-GRPO | 점수마다 따로 A를 셈해 더했다 |
| [Step-Video-T2V](https://arxiv.org/abs/2502.10248)<br>영상 | DPO | 사람이 고른 짝으로 뭉개짐을 줄이고 화질을 올렸다 |
| [Seedance 1.0](https://arxiv.org/abs/2506.09113)<br>영상 | 점수의 기울기 | reward model 셋의 점수를 한꺼번에 올렸다. 글을 풀어 쓰는 LLM은 DPO |
| [LongCat-Video](https://arxiv.org/abs/2510.22200)<br>영상 | GRPO | 여러 점수를 함께 썼다 |
| [HunyuanVideo 1.5](https://arxiv.org/abs/2511.18870)<br>영상 | DPO, MixGRPO 방식의 online RL | 글에서 만드는 것은 DPO 뒤에 online, 그림에서 만드는 것은 online |
| [CosyVoice 3](https://arxiv.org/abs/2505.17589)<br>소리 | DiffRO | 받아쓰기와 감정을 맞히는 model의 기울기 |
| [GLM-TTS](https://arxiv.org/abs/2512.14291)<br>소리 | GRPO | CER, 닮음, 감정, 웃음의 점수 |
| [Fish Audio S2](https://arxiv.org/abs/2603.08823)<br>소리 | GRPO | 뜻, 소리의 질, 닮음을 함께 매겼다 |
| [LeVo](https://arxiv.org/abs/2506.07520)<br>음악 | 여러 선호의 DPO | 가사, 글과의 맞음, 음악다움의 짝을 따로 모았다 |
| [DiffRhythm 2](https://arxiv.org/abs/2510.22950)<br>음악 | cross-pair DPO | 여러 선호를 model 하나로 함께 배웠다 |

## 동영상

그림을 누르면 재생됩니다. 모두 한국어 음성이 들어 있습니다.

<table>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/1.4_small_generator.mp4"><img src="images/1.4_small_generator.webp" alt="이 책의 작은 생성 model"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s1.4">1.4</a> 이 책의 작은 생성 model</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/2.4_reward_hacking.mp4"><img src="images/2.4_reward_hacking.webp" alt="Reward hacking과 다양성"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.4">2.4</a> Reward hacking과 다양성</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/3.6_flow_grpo.mp4"><img src="images/3.6_flow_grpo.webp" alt="Flow-GRPO와 MixGRPO"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.6">3.6</a> Flow-GRPO와 MixGRPO</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/4.3_nft_opd.mp4"><img src="images/4.3_nft_opd.webp" alt="DiffusionNFT와 on-policy distillation"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.3">4.3</a> DiffusionNFT와 on-policy distillation</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/5.3_reward_gradient.mp4"><img src="images/5.3_reward_gradient.webp" alt="DRaFT, AlignProp, DiffRO"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.3">5.3</a> DRaFT, AlignProp, DiffRO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/6.4_dpo_kto.mp4"><img src="images/6.4_dpo_kto.webp" alt="DPO, online DPO, KTO"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.4">6.4</a> DPO, online DPO, KTO</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/7.5_tts_av_bon.mp4"><img src="images/7.5_tts_av_bon.webp" alt="TTS, 영상과 소리, Best-of-N"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.5">7.5</a> TTS, 영상과 소리, Best-of-N</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-Media/videos/8.4_which_media.mp4"><img src="images/8.4_which_media.webp" alt="무엇을 고를까"></a><br><a href="https://scpark20.github.io/SteRL-Media/media_rl_book.html#s8.4">8.4</a> 무엇을 고를까</td>
</tr>
</table>

## 내려받아 보기

```bash
git clone https://github.com/scpark20/SteRL-Media.git
```

`media_rl_book.html`을 브라우저로 엽니다. 글꼴과 수식은 파일 안에 있고 동영상은 `videos/`에서 읽으므로 인터넷 없이도 보입니다.

## 코드의 출처와 라이선스

책의 코드는 아래 저장소에서 가져왔습니다. 저작권 표시와 라이선스 전문은 책 맨 아래에 있습니다.

| 저장소 | 쓰인 절 |
|---|---|
| [KlingAIResearch/VideoAlign](https://github.com/KlingAIResearch/VideoAlign) | [2.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s2.1) |
| [kvablack/ddpo-pytorch](https://github.com/kvablack/ddpo-pytorch) | [3.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.2) |
| [yifan123/flow_grpo](https://github.com/yifan123/flow_grpo) | [3.4](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.4), [3.5](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s3.5) |
| [NVlabs/DiffusionNFT](https://github.com/NVlabs/DiffusionNFT) | [4.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.1) |
| [scxue/advantage_weighted_matching](https://github.com/scxue/advantage_weighted_matching) | [4.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s4.2) |
| [zai-org/ImageReward](https://github.com/zai-org/ImageReward) | [5.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.1) |
| [mihirp1998/AlignProp](https://github.com/mihirp1998/AlignProp) | [5.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s5.2) |
| [SalesforceAIResearch/DiffusionDPO](https://github.com/SalesforceAIResearch/DiffusionDPO) | [6.1](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.1) |
| [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice) | [6.4](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s6.4), [7.2](https://scpark20.github.io/SteRL-Media/media_rl_book.html#s7.2) |


## SteRL 시리즈

| 책 | 내용 | 저장소 |
|---|---|---|
| [강화학습 총정리 교과서](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html) | 아래 네 권을 한 권으로 엮은 책 | [SteRL-AllinOne](https://github.com/scpark20/SteRL-AllinOne) |
| [밑바닥부터 시작하는 강화학습](https://scpark20.github.io/SteRL/rl_book.html) | 강화학습의 기초. Bandit부터 PPO, SAC, DreamerV3까지 | [SteRL](https://github.com/scpark20/SteRL) |
| [VLA에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html) | 로봇을 움직이는 VLA에 쓰인 강화학습 | [SteRL-VLA](https://github.com/scpark20/SteRL-VLA) |
| [LLM에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html) | LLM에 쓰인 강화학습 | [SteRL-LLM](https://github.com/scpark20/SteRL-LLM) |
| [Media Generation에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-Media/media_rl_book.html) | 그림, 소리, 영상을 만드는 model에 쓰인 강화학습 | 이 저장소 |
