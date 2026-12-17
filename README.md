---
license: mit
tags:
  - voice-cloning
  - deepfake-detection
  - speech-synthesis
  - gpt-sovits
  - rvc
language:
  - zh
---

# XiJinping-RVC-GPT-SoVITS-TTS

习近平语音克隆模型 — GPT-SoVITS V2ProPlus + RVC v2

公开仓库 · **防御性研究用途 / Defensive research use only**

## 简介

本仓库发布“习近平”音色的语音克隆模型，同时提供 GPT-SoVITS V2ProPlus 与 RVC v2 两套权重，以及可直接装入 GSV Mobile 3.2.1 的 `.gsvm` 声音包。用途限定在**深度伪造检测、语音身份鉴别、反欺诈与内容安全研究**等防御性方向。

## 证据与文档

- [MODEL_EVALUATION.md](MODEL_EVALUATION.md) — 质量验收框架与证据现状（当前 L2 → L3）
- [TRAINING_REPORT.md](TRAINING_REPORT.md) — 训练报告（配置、数据、轮次、已知问题）
- [EVALUATION_REPORT.md](EVALUATION_REPORT.md) — 评测报告（已测指标与待补指标）
- [REPRODUCIBILITY.md](REPRODUCIBILITY.md) — 可复现性报告（SHA256、环境、推理步骤）

## 训练条件

| 项目 | 值 |
| --- | --- |
| 训练框架 | GPT-SoVITS v2（V2ProPlus 权重）；RVC v2 |
| 训练硬件 | 单卡 RTX 4090D 24 GB（训练占用 5–8 GB）；RVC 阶段用 A800 80 GB |
| 训练环境 | torch 2.1.2+cu121、transformers 4.49.0、x_transformers 1.38.0、librosa 0.10.2 |
| 训练数据 | 公开讲话录音，VAD 切分，funasr paraformer-zh 自动标注 |
| 数据规模 | v3 切分 1517 段（对照音色 1909 段） |
| 交付权重 | GPT `wen3-e16.ckpt`（16 epoch）；SoVITS `Xi_e12_s2292.pth`（e12 / step 2292） |
| 采样率 | GPT-SoVITS 32 kHz 特征；RVC 48 kHz |
| 声纹实测 | 开发期 resemblyzer 余弦 0.8206（v1），同人真实录音组内基线 0.8962 |

## 用途与限制

- 禁止用于冒充他人、诈骗、伪造言论、制造或传播虚假信息，或任何违法用途。
- 用本模型合成的音频属于深度合成内容，对外发布时按《互联网信息服务深度合成管理规定》等法规显著标识。
- 训练素材来自公开讲话与影视录音；音色对应真实人物，仓库维护者不代表其本人或相关权利人。权利人提出异议即刻下架。

## 许可

代码、文档与模型权重以 MIT License 发布，全文见 [LICENSE](LICENSE)。上述「用途与限制」为使用声明，不构成 MIT 许可的附加条款。

## 文件分布

- GitHub（本仓库）：说明文档、试听 WAV、`SHA256SUMS.txt`；`.pth` / `.ckpt` 权重以 Git LFS 存放，克隆后执行 `git lfs pull`。
- Hugging Face：<https://huggingface.co/0720xxz/XiJinping-RVC-GPT-SoVITS-TTS> —— 完整文件（含 Android 的 `.gsvm` 大文件）。

## 电脑端（GPT-SoVITS V2ProPlus）

| 声音 | GPT 权重 | SoVITS 权重 |
| --- | --- | --- |
| 习近平 | `wen3-e16.ckpt` | `Xi_e12_s2292.pth` |

在 GPT-SoVITS 中按行加载两个权重，运行环境需另装。

## 安卓端（GSV Mobile 3.2.1）

| 声音 | CPU 声音包 | NPU 声音附件 |
| --- | --- | --- |
| 习近平 | `Xi_e12.gsvm` | `Xi_e12.qnn.gsvm` |

NPU 另需两套声音共用的 `Dplus_e16-pipeline.qnn.gsvm`，见 Hugging Face 仓库。先加载 CPU 声音包；用 NPU 时在 QNN 入口导入管道文件与对应声音附件。

## 试听与语速

从 0.75 倍开始听：`Xi_e12-75.wav`，再对比 0.70 / 0.80 / 0.85。其余 WAV 为测试样本。

语速设置见 `GSV-SPEED.txt`；当前 QNN 模式仅支持 1.0 倍合成。

## 文件清单

见 `SHA256SUMS.txt`。原始交付索引见 `GSV-INDEX.md`。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ghstats.0720xxz.com/x/vnum?theme=dark&v=6" />
    <source media="(prefers-color-scheme: light)" srcset="https://ghstats.0720xxz.com/x/vnum?theme=light&v=6" />
    <img src="https://ghstats.0720xxz.com/x/vnum?theme=dark&v=6" alt="访客" />
  </picture>
</div>
