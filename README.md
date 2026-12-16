# xjp-voice — 习近平 GPT-SoVITS V2ProPlus 语音权重

公开仓库 · **防御性研究用途 / Defensive research use only**

## 用途与限制

本仓库保存 AI 合成语音模型权重，用于**深度伪造检测、语音身份鉴别、反欺诈与内容安全研究**等防御性目的。

- 禁止用于冒充他人、诈骗、伪造言论、制造或传播虚假信息，或任何违法用途。
- 用本模型合成的音频属于深度合成内容，对外发布时按《互联网信息服务深度合成管理规定》等法规显著标识。
- 训练素材来自公开讲话与影视录音；音色对应真实人物，仓库维护者不代表其本人或相关权利人。权利人提出异议即刻下架。

## 文件分布

- GitHub（本仓库）：说明文档、试听 WAV、`SHA256SUMS.txt`；`.pth` / `.ckpt` 权重以 Git LFS 存放，克隆后执行 `git lfs pull`。
- Hugging Face 私有仓库：<https://huggingface.co/0720xxz/rcv-xijinping-voice-clone> —— 完整文件（含 Android 的 `.gsvm` 大文件）。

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
