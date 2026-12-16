# GPT-SoVITS V2 Pro Plus 文件索引

Windows 交付目录为 `C:\Users\Administrator\Desktop\GSV-V2ProPlus\`。以下文件均与本说明同级。试听为 AI 合成音频。

## 电脑端

在 GPT-SoVITS 中按行加载两个权重。目录中仅提供模型文件，运行环境需另装。

| 声音 | GPT 权重 | SoVITS 权重 |
| --- | --- | --- |
| 习近平 | `wen3-e16.ckpt` | `Xi_e12_s2292.pth` |
| 邓小平（电视剧版） | `drama-e16.ckpt` | `Dplus_e16_s368.pth` |

## 安卓端 GSV Mobile 3.2.1

| 声音 | CPU 声音包 | NPU 声音附件 |
| --- | --- | --- |
| 习近平 | `Xi_e12.gsvm` | `Xi_e12.qnn.gsvm` |
| 邓小平（电视剧版） | `Dplus_e16.gsvm` | `Dplus_e16.qnn.gsvm` |

先加载对应的 CPU 声音包。使用 NPU 时，在 QNN 入口导入两套声音共用的 `Dplus_e16-pipeline.qnn.gsvm` 和对应声音附件。手机 NPU 尚未实测。

## 试听与语速

- 习近平可从 [0.75 倍](Xi_e12-75.wav) 开始听，再对比 [0.70 倍](Xi_e12-70.wav)、[0.80 倍](Xi_e12-80.wav)、[0.85 倍](Xi_e12-85.wav)。
- 邓小平（电视剧版）选用 [0.85 倍](Dplus_e16-85.wav)。
- 其他 WAV 为测试样本。忽略未传完的 `Dbase_e16-42.wav.part`。
- 语速设置以 `GSV-SPEED.txt` 为准。当前 QNN 模式仅支持 1.0 倍合成。需要慢速时用 CPU 合成，或在播放时调速。
- 旧版说明见 `GSV-README.txt` 和 `GSV-FINAL-085.txt`。

## AutoDL 源文件

| 内容 | 服务器绝对路径 |
| --- | --- |
| 电脑端四个权重副本及 SHA256SUMS | `/root/autodl-tmp/mobile/pp/PC-ready-5XTM/` |
| SoVITS 训练权重 | `/root/autodl-tmp/mobile/pp/weights/` |
| 习近平 GPT 权重 | `/root/autodl-tmp/gpt_sovits/GPT_SoVITS/GPT_weights_v2/wen3-e16.ckpt` |
| 电视剧版 GPT 权重 | `/root/drama4/drama-e16.ckpt` |
| 安卓模型包与传输记录 delivered | `/root/autodl-tmp/mobile/GPT-SoViTs-android-3.2.1/` |
| 语速试听 | `/root/autodl-tmp/mobile/pp/review/` |

## 电脑端权重 SHA256

Windows 收件时已逐一校验。可在交付目录用 PowerShell 运行 `Get-FileHash -Path *.ckpt,*.pth -Algorithm SHA256` 复核。

```text
fe96c6052076d6c79d1fa067fac785f531fe9e1f3ef1694e1dfaaad70514343d  Dplus_e16_s368.pth
d650cf5e95422bd4f7833d3adb2878c9e498f5d236547cc0b0be90d39bc64388  Xi_e12_s2292.pth
45078f5e841fc13122e0172bba505d0c8508f4e89e419e2ca97a8d6ac335a9b2  drama-e16.ckpt
53086d64556eaa6cd2c367c5b81893062f0bd66775964fe7f5749d23d08a6a70  wen3-e16.ckpt
```
