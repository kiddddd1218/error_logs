# Fish Audio S2-Pro 跨语言中文口音（L2）音频试听样本

用本地 `Fish Audio S2-Pro`（中文参考音色 `zh_m1` / `zh_f1` / `zh_south`）合成的 **日语 / 泰语 L2 口音 + 英文技术词 + 数字** 试点样本（共精选 10 条，16 kHz 单声道 WAV）。

> 直接点击下方「音频」列中的 `.wav` 链接即可在 GitHub 页面下载/播放，或克隆后打开同目录 [index.html](index.html) 网页一键试听。

## 日语 L2 样本（5 条 — 10/10 可用，直接复现 `known238:ja` 错误分布）

| ID | 音频 | 中文参考声线 | 口音标签 | 时长 | Whisper 自动语种 / 得分 | 目标文本（REF） | Whisper `v4` 识别结果 |
|---|---|---|---|---:|---|---|---|
| `ja_01` | [ja_01.wav](wav/ja_01.wav) | `zh_m1` | 无 | 7.6s | `ja` / `86.54` | 音声認識モデルには PyTorch、TensorRT、CUDA、および Kubernetes が広く利用されています。 | インシングモデルには P-Torch、TensorT、CudaおよびKubernetesが広く利用されています。 |
| `ja_02` | [ja_02.wav](wav/ja_02.wav) | `zh_f1` | 无 | 12.3s | `ja` / `94.55` | 合格率は 84.5% から 91.8% に上昇し、認証コード 008429 と注文番号 20261105004821 を確認してください。 | 復興流は 84.5%から 91.8% に上昇し、認証コード 008429 と注文番号 20261105 004821 を確認してください。 |
| `ja_06` | [ja_06.wav](wav/ja_06.wav) | `zh_south` | `[with strong accent]` | 9.3s | `ja` / `71.15` | 音声認識モデルには PyTorch、TensorRT、CUDA、および Kubernetes が広く利用されています。 | 印象種モデルには P-Touch、1030、Kuda、およびKubernetesが広く利用されています。 |
| `ja_08` | [ja_08.wav](wav/ja_08.wav) | `zh_f1` | `[with strong accent]` | 6.5s | `ja` / `73.77` | オープンソース基盤には Docker、FastAPI、Redis、PostgreSQL、および GitHub Actions が含まれます。 | OpenSource基盤には Docker、Fast API、Radis、PostGraySkill、およびGitHub Actionsが含まれます。 |
| `ja_09` | [ja_09.wav](wav/ja_09.wav) | `zh_south` | `[with strong accent]` | 11.1s | `ja` / `80.39` | 連絡先の電話番号は 13910445566 で、テスト用メールアドレスは support_02@demo.org です。 | 連絡先の電話番号は 13910445566で、テスト用メールアドレスは SupportOyo。 |

## 泰语 L2 样本（4 条成功 + 1 条数字失败对照）

前 4 条（`th_01 / th_03 / th_06 / th_10`）是真实可懂的中文口音泰语：强行指定泰语解码可得 **`73–90`** 分，但 Whisper 自动语种判定全误判为 `en`（复现 `known238:th` 难点）。最后一条 `th_09` 故意保留作失败对照——当泰语文本中直接写阿拉伯数字且参考声线为中文时，S2-Pro 会把手机号按中文“幺三九…”读出，因此在规模化合成前会先把泰语文本中的数字转为泰语读音词再喂给 TTS（训练标签仍保留阿拉伯数字）。

| ID | 音频 | 中文参考声线 | 口音标签 | 时长 | Auto-LID → 强制泰语得分 | 目标文本（REF） | Whisper 强制泰语解码（FIX） |
|---|---|---|---|---:|---|---|---|
| `th_01` | [th_01.wav](wav/th_01.wav) | `zh_f1` | 无 | 5.6s | `en (26.98)` → **`80.95`** | โมเดลประมวลผลเสียงใช้ PyTorch, TensorRT, CUDA และ Kubernetes ในระบบจริง | โมเดลประมวิต์ผลเส้น ใช้ Ptorch, TensureT, CUDA และ Kubernetes ในละปกจริง |
| `th_03` | [th_03.wav](wav/th_03.wav) | `zh_m1` | 无 | 7.3s | `en (52.11)` → **`73.24`** | โครงการโอเพนซอร์สประกอบด้วย Docker, FastAPI, Redis, PostgreSQL และ GitHub Actions | ครองคันต์ Open Source ประกอบ ด้วย Docker, FastAPI, Redis, Postgres และ GitHub Actions |
| `th_06` | [th_06.wav](wav/th_06.wav) | `zh_m1` | `[with strong accent]` | 8.0s | `en (36.51)` → **`85.71`** | โมเดลประมวลผลเสียงใช้ PyTorch, TensorRT, CUDA และ Kubernetes ในระบบจริง | โมเดลประมวลโพงเสียงชาย Ptorch, Tensor, CUDA และ Kubernetes ในระบบจริง |
| `th_10` | [th_10.wav](wav/th_10.wav) | `zh_f1` | `[with strong accent]` | 6.8s | `en (6.10)` → **`90.24`** | ระบบ AI Agent จะแยกแยะคำสั่งของผู้ใช้แล้วเรียกใช้เครื่องมือและโมเดลเฉพาะทางอัตโนมัติ | Lobo AI Agent จะแย่แย่คำสั่งของผู้ใช้แล้วเรียกใช้เคลื่องมือและโมเดลเฉพาะทางอตโนมัติ |
| `th_09` *(对照)* | [th_09.wav](wav/th_09.wav) | `zh_m1` | `[with strong accent]` | 12.1s | `th (-2.99)` *(数字读成中文)* | หมายเลขโทรศัพท์ติดต่อคือ 13910445566 และอีเมลทดสอบคือ support_02@demo.org | ไม่เลย โทรศัพท์ ตุดต่อคือ ยาวสามจียาวหลิงซีซีอาวอาวเรียวเรียว... |
