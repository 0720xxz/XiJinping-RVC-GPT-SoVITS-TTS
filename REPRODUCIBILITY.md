# Reproducibility Report — 可复现性报告

## 1. 权重完整性

仓库内 `SHA256SUMS.txt` 覆盖全部文本与试听文件（含 LFS 指针以外的实际文件哈希）。四个主权重的 SHA256：

```text
45078f5e841fc13122e0172bba505d0c8508f4e89e419e2ca97a8d6ac335a9b2  drama-e16.ckpt
fe96c6052076d6c79d1fa067fac785f531fe9e1f3ef1694e1dfaaad70514343d  Dplus_e16_s368.pth
53086d64556eaa6cd2c367c5b81893062f0bd66775964fe7f5749d23d08a6a70  wen3-e16.ckpt
d650cf5e95422bd4f7833d3adb2878c9e498f5d236547cc0b0be90d39bc64388  Xi_e12_s2292.pth
```

大文件（`.gsvm`）在 Hugging Face 仓库，GitHub 仓库通过 Git LFS 保存 `.pth` / `.ckpt`。

## 2. 训练与推理环境

| 组件 | 版本 |
| --- | --- |
| Python | 3.10 |
| 框架 | GPT-SoVITS v2（V2ProPlus 权重） |
| torch | 2.1.2+cu121 |
| torchaudio | 2.1.2 |
| transformers | 4.49.0 |
| x_transformers | 1.38.0 |
| numpy | 1.26.3 |
| scipy | 1.13.1 |
| pandas | 2.3.3 |
| librosa | 0.10.2 |
| gradio | 4.44.1 |
| onnxruntime | 1.23.2 |
| 其它 | jieba_fast 0.53、kaldi-native-fbank、resampy 0.4.3、fast_langdetect、split_lang、robust_downloader、fasttext、pytorch-lightning、accelerate、peft、rotary_embedding_torch、faiss-cpu |
| 训练 GPU | RTX 4090D 24 GB（RVC 阶段 A800 80 GB） |

> 以上版本来自开发记录，**未生成 requirements lock 文件**。

## 3. 推理步骤

```python
from GPT_SoVITS.inference_webui import change_gpt_weights, change_sovits_weights, get_tts_wav

change_gpt_weights(gpt_path=".../GPT_weights_v2/drama-e16.ckpt")
change_sovits_weights(sovits_path=".../Dplus_e16_s368.pth")

get_tts_wav(ref_wav_path=..., prompt_text=..., prompt_language="Chinese",
            text=..., text_language="Chinese",
            top_k=10, top_p=0.6, temperature=0.3, speed=0.85)
```

- 语言参数在 v2 下必须传 `"Chinese"`，不是 `all_zh`。
- 安卓端使用 GSV Mobile 3.2.1：先加载 CPU 声音包 `.gsvm`，用 NPU 时在 QNN 入口导入共用 `Dplus_e16-pipeline.qnn.gsvm` 与对应声音附件。

## 4. 复现实验记录

| 版本 | 数据量（段） | 轮次（s2 / s1） | 邓小平 cos | 习近平 cos |
| --- | --- | --- | --- | --- |
| v1 | 575 / 309 | 12 / 15 | 0.8543 | 0.8206 |
| v2 | 921 / 573 | 20 / 30 | 0.8381 | 0.8171 |
| v3 | 1909 / 1517 | 40 / 60 | 0.8529 | 训练中 |

## 5. 已知问题

- s2 `savee()` 缺 `save_weight_dir` 报 AttributeError，`SoVITS_weights_v2/` 无输出。
- fp16 下 RVC 习近平音色训练 NaN，UVR5 分离 fp16 也 NaN，须 fp32。
- UVR5 分离对邓小平素材损伤大（cos 0.752），不采用。
- QNN / NPU 模式未在手机端实测。

## 6. 数据来源与授权

训练素材为公开讲话与影视录音，本仓库不持有其版权；音色对应真实人物。仅限防御性研究用途；权利人提出异议即刻下架。

## 7. 待补

- [ ] requirements 锁定文件
- [ ] 完整从安装到推理的操作记录
- [ ] 独立复现实验报告
- [ ] 训练日志归档
