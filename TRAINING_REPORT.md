# Training Report — 训练报告

> 数据来源：开发过程记录（HANDOVER.md、README.md）、交付权重命名、GSV 说明文件。未在仓库中的证据已标注。

## 1. 训练配置

| 项目 | 值 |
| --- | --- |
| 训练框架 | GPT-SoVITS v2（V2ProPlus 权重格式） |
| RVC 框架 | RVC v2（mcmack 兼容包） |
| 训练硬件 | RTX 4090D 24 GB 单卡（训练占用 5–8 GB） |
| RVC 硬件 | A800 80 GB，单卡 |
| 训练环境 | torch 2.1.2+cu121、torchaudio 2.1.2、transformers 4.49.0、x_transformers 1.38.0、librosa 0.10.2 |
| 采样率 | GPT-SoVITS 32 kHz 特征；RVC 48 kHz |
| 音高提取 | rmvpe |
| RVC 参数 | 500 epochs、batch 24、N_P 16、48k、v2 |
| 交付权重 | GPT e16（16 epoch）；SoVITS e16/s368、e12/s2292 |
| 声纹目标 | resemblyzer 余弦 ≥ 0.90（未达成，实测 0.8543 / 0.8206） |

## 2. 数据集

### 原始素材

| 音色 | 早期切片 | 补充 | v3 有效切片 |
| --- | --- | --- | --- |
| 邓小平（电视剧版） | 637 段 40k | +1680 段 32k | 1909 段 |
| 习近平 | 318 段 | +1790 段 32k | 1517 段 |

### 数据处理

- 来源：公开讲话录音与影视录音；B 站 yt-dlp 补充下载（7 / 6 个 m4a）。
- 切分：VAD（fsmn-vad）分段，短于 3 秒的碎片丢弃。
- 标注：funasr paraformer-zh + fsmn-vad + ct-punc 自动 ASR。
- 训练列表：deng3.list 1909 行、wen3.list 1517 行。

### 划分

- 本仓库**未记录** train / val / test 划分方式，也未见同一录音跨集合泄漏检查。
- 开发期声纹评测使用了参考音频（如 10_4.wav），属人工抽样，并非固定测试集。

## 3. 训练轮次与收敛记录

| 版本 | 数据量（段） | 轮次（s2 / s1） | 邓小平 | 习近平 |
| --- | --- | --- | --- | --- |
| RVC | 637 / 318 | 400 / 600 | 0.7456 | 0.5858（NULL） |
| GPT-SoVITS v1 | 575 / 309 | 12 / 15 | 0.8543 | 0.8206 |
| GPT-SoVITS v2 | 921 / 573 | 20 / 30 | 0.8381 | 0.8171 |
| GPT-SoVITS v3 | 1909 / 1517 | 40 / 60 | 0.8529 | 训练中 |
| 组内基线（真实录音） | — | — | 0.8977 | 0.8962 |

- 交付权重 `drama-e16.ckpt` / `wen3-e16.ckpt` 为 GPT 第 16 轮。
- `Dplus_e16_s368.pth` 为 SoVITS e16 / step 368；`Xi_e12_s2292.pth` 为 SoVITS e12 / step 2292。
- 未见逐 epoch loss 日志、学习率、batch size、优化器与训练起止时间记录（AutoDL 实例已释放，日志未归档）。

## 4. 已知问题

- s2 `savee()` 因配置缺 `save_weight_dir` 报 AttributeError，`SoVITS_weights_v2/` 无输出，推理需走 `logs_s2_v2` 的 G 权重。
- fp16 下 RVC 习近平音色训练全程 NaN；UVR5 分离 fp16 也 NaN，转 fp32 后恢复。
- UVR5 分离对邓小平素材损伤大（cos 0.752），不采用。
- QNN / NPU 模式未在手机端实测。

## 5. 待补

- [ ] 每 epoch 训练 loss 曲线
- [ ] checkpoint 选择依据
- [ ] 训练起止时间
- [ ] 数据集总时长与时长分布
- [ ] 标注错误率
- [ ] train/val/test 划分与泄漏检查

## 6. 数据来源与授权

训练素材为公开讲话与影视录音，本仓库不持有其版权；音色对应真实人物，仓库维护者不代表其本人或相关权利人。仅限防御性研究用途；权利人提出异议即刻下架。
