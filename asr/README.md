# 多语种机器人 ASR 错误案例审计与瓶颈分析报告（2026-12-04）

> **面向**：项目主管 / 周会复盘　｜　**数据口径**：全量案例的参考文本（`ref`）与识别结果（`hyp`）均由本地评测日志与 Darvin 线上日志**逐字原样程序化提取**，无手工改写、无杜撰。
> **配套交付**：📊 5 张高分辨率中文图表（`charts/`） · 🖥️ 交互式 HTML 看板（[`dashboard.html`](dashboard.html)） · 📑 6 份 Excel 友好 CSV 原始表（`data/`）

## 0. 一页总览（Executive Summary）

### 0.1 四代版本演进成绩单（`known238` 统一离线口径 vs. Darvin 线上实测）

| 版本 | Commit / Release | 离线 Raw 得分 | 离线 Non-FST 数字分 | 总错字数 (`raw_errors`) | 字符错字率 (CER) | 线上 Darvin JP6 | 核心升级点 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **V5 历史基线** | `99dabc7` | `70.44` | — | `10,704` | `23.62%` | `72.52` | 原生 Q5_0 + 基础 LoRA |
| **`v1-jp6`** | `bf4eb86` / `v6-lid8-en50` | `71.92` (`+1.48`) | `73.64` | `9,720` (`-984`) | `21.45%` | **`73.64` (`+1.12`)** | 零重训：8语种限制 + 英文先验校准 + 泰语防溢出 + 塌缩重试 |
| **`v2-jp6`** | `df6853f` / `v7-best-no-en` | `72.56` (`+2.12`) | `74.28` | `9,492` (`-1,212`) | `20.95%` | *git clone TLS中断*¹ | 6语种常驻 LoRA + 3项 `asr_numeric.py` Bug 修复 + 零静音守卫 |
| **`v3` 候选 (`v8-r3`)** | **`0561836` / `v8-r3`** | **`72.92` (`+2.48`)** | **`74.69`** | **`9,419` (`-1,285`)** | **`20.79%`** | *预计 ~75.0+* | 5h Qwen 蒸馏日语 LoRA (`ja +3.06`) + 2-Pass 低置信度 LID 救回 (`4W/0L`) |

> ¹ **诚实说明**：`v2-jp6` 线上提交（`log-evaluation-67195295.zip`）在排队 14h40m 后于 `git clone` 阶段遭遇 GitHub 瞬态 TLS 断连（`curl 56 GnuTLS recv error (-54)`，`0` 条音频进入推理），非代码或镜像故障；因 `v3` 已完整包含 `v2` 全部改动并经 2,911 条音频 + 3 轮 `codex-review`（`0 CRITICAL`）验证，建议直接提交 `v3`。

![图 1｜多语种 ASR 四代版本演进总览](charts/01_version_progression.png)

### 0.2 五类核心错误全景速查表

| 类别 | 错误现象（给主管的一句话说明） | 影响范围 / 占比 | 根因诊断 | 当前进度 & 下周动作 |
| :--- | :--- | :---: | :--- | :--- |
| **① 语种误判（Wrong-LID）** | 非英语音频因夹杂 `Whisper`、`ChatTTS` 等英文技术词或纯数字，被整句/尾段判成英语（或错语种），输出英文幻觉乱码 | `19/238`（`8.0%`）；其中 `15/19`（`78.9%`）错判为 `en` | Whisper Base 编码器英语先验过强；长音频尾部 `<1s` 残片冷启动误判 | `v3` 2-Pass 救回 **2 条**（`#45 +36.96`, `#103 +33.64`）；下周做**短尾段语种继承 + 分层救回** |
| **② 数字规范化 Bug (`asr_numeric.py`)** | 后处理规则把模型名占位符泄露进输出、把长订单号逗号变成小数点、把泰语「两三棵」误转成「23棵」 | `3` 类线上高频场景（全量零回退） | 占位符还原遗漏、欧美千分位/小数点歧义、泰语口语约数未设白名单 | **`v2/v3` 已全部修复**，3 条实测分别提分 **`+5.11` / `+6.52` / `+8.69`** |
| **③ 历史崩坏（已在 `v1-jp6` 零重训救回）** | 外语错分至冰岛/越南/韩语；泰语 BPE 密编码超 224-token 触发温度回退乱码循环；长音频漏吐塌缩 | `V5 → v1` 离线错字直降 **`-984`**（线上 **`+1.12`**） | 未限制 8 语种、无英文先验惩罚、泰语超窗升温幻觉、无塌缩重解 | **`v1-jp6` 已固化上线**，单条最高救回 **`+150.0` 分**（4 大机制零显存开销） |
| **④ 泰语 / 日语声学与口音瓶颈** | `th`（`51.15`）与 `ja`（`53.89`）仍落后其余 6 语种 22~35 分，合计占全量残余错字的 **`45.8%`** | `th 2,806e (29.8%)` + `ja 1,505e (16.0%)` | `known238:th` 为**中式口音（L2）泰语 + 英文科技词 + 口语数字**，公开母语库缺失（连 Omni-7B 仅 `55.6`） | 日语 `v8_ja5h_qwen + v3` 已提至 `53.89`；泰/日突破 65+ 需**内部定向录采 3–5h L2 音频** |
| **⑤ 线上流式 30s VAD 强制硬切** | 超过 `30.0s` 的长音频被强行从词中间截断，导致切口丢词、重复环、字幕幻觉（`未完待续...`）与短尾段误判 | `>30s` 长语音高发（Darvin `#233` 实测丢 6 词） | `VAD_MAX_SPEECH_S=30.0s` 硬切无静音谷感知，恰好切在词中或仅留 `<1s` 尾巴 | 下周实现 **22–29s 静音谷软切窗口**，同时根治切口丢词与 `<1s` 尾段 `Thank you.` 幻觉 |

### 0.3 ASR 推理链路与五类错误发生位置示意图

```mermaid
flowchart LR
    A["流式音频输入"] --> B["VAD 分包 (上限 30.0s)"]
    B -->|"⑤ 30s词中硬切 / 短尾段"| C["8语种限制 LID + en_scale=0.50"]
    C -->|"① 英文词或数字触发 Wrong-LID"| D["Pass-1 解码 (Q5_0 + 常驻 LoRA)"]
    D -->|"④ L2口音泰/日瓶颈"| E{"v3 2-Pass LID 救回 (en 且 lp<=-0.55)"}
    E -->|"救回 #45 / #103"| F["③ 泰语防溢出重解 / 长音频塌缩重试"]
    F --> G["② 数字规范化 (asr_numeric.py)"]
    G --> H["最终转写输出"]
```

![图 2｜known238 残余错误结构与 19 条语种误判拆解](charts/02_error_taxonomy_and_lid.png)

---

## 1. 周报点名 Case 完整还原（Wrong-LID 崩坏 + 数字规则修复）

### 1.1 4 条典型 Wrong-LID 崩坏案例（`known:3 / 45 / 146 / 191`）

**问题本质**：当非英语音频包含密集英文模型名（`Whisper large-v3-turbo`）或带口音的纯数字序列（`18610223345`）时，Whisper 编码器会把整句判成 `en`，随后解码器用英语词表「空耳音译」外语发音，导致整句雪崩（单条甚至跌至 **`-72.73`** 分）。`v3` 的 2-Pass LID 救回已成功挽救 `known:45`（`+36.96` 分），但其余 3 条因 `p2` 错位或英语幻觉的 `avg_logprob` 虚高而未被触发。

| Case | 真实语种 | 时长 | `v1/v2` 预测 (`p1 / p2 / avg_lp`) | `v3` 预测 | 得分变化 (`V5/v1/v2 → v3`) | 错因一句话诊断 |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- |
| **`known:3`** | `es` | `6.02s` | `en` (`0.562` / `ja:0.193` / `-0.921`) | `en` | `-72.73` (未变) | 西语手机号被判成 `en`，且次优 `p2=ja(0.19)` 非西语，v3 无法用 top-1 次优救回 |
| **`known:45`** | `ja` | `7.75s` | `en` (`0.791` / `ja:0.047` / `-0.781`) | `ja` | `17.39 → 54.35` (**`+36.96`**) | **v3 已救回！** 触发 `lp=-0.78≤-0.55` 且 `p2=ja(0.047)≥0.02`，重解恢复日语主干 |
| **`known:146`** | `ru` | `6.98s` | `en/en` (`0.954` / `ru:0.007` / `-0.548`) | `en/en` | `12.73` (未变) | 俄语夹杂 `Whisper`，`p1(en)=0.954` 极高、`p2(ru)=0.007<0.02` 且 `lp=-0.548>-0.55`，双阈值擦肩而过 |
| **`known:191`** | `th` | `5.54s` | `en` (`0.540` / `th:0.243` / `-0.334`) | `en` | `13.46` (未变) | 中式泰语夹杂 `Whisper`，模型编出流畅英文宗教句致 `lp=-0.334` 虚高，绕过 `-0.55` 门槛 |

- **`known:3` (`es`, 6.02s)**
  - **参考文本 (`ref`)**：`18610223345`
  - **修复前 (`V5 / v1 / v2 hyp`)**：`And final, you will roll 223345.`（得分 `-72.73`）
- **`known:45` (`ja`, 7.75s)**
  - **参考文本 (`ref`)**：`音声モデルにはWhisper large-v3、Whisper large-v3-turboが含まれます。`
  - **修复前 (`V5 / v1 / v2 hyp`)**：`In some order in your own whisper, large b, some whisper, large b, large b, triple.`（得分 `17.39`）
  - **`v3` 救回后 (`v3 hyp`)**：`検証モデルには Whisper、LargePay3、 Whisper、LargePay、LargePayTurple`（得分 **`54.35`**，**`+36.96`**）
- **`known:146` (`ru`, 6.98s)**
  - **参考文本 (`ref`)**：`К аудиомоделям относятся Whisper large-v3, Whisper large-v3-turbo.`
  - **修复前 (`V5 / v1 / v2 hyp`)**：`How dear my dear my dear my dear my sister's whisperlargely whispered largely to the turtle.`（得分 `12.73`）
- **`known:191` (`th`, 5.54s)**
  - **参考文本 (`ref`)**：`โมเดลเสียง ได้แก่ Whisper large-v3 และ Whisper large-v3-turbo`
  - **修复前 (`V5 / v1 / v2 hyp`)**：`"You would have seen the gift of the Lord and the Lord.`（得分 `13.46`）

### 1.2 3 项 `asr_numeric.py` 线上数字规范化 Bug 修复（含补全 Thai ranges 具体 Case）

**问题本质**：在 `v1-jp6`（`bf4eb86`）旧版规则下，数字规范化后处理存在 3 处确定性误伤；`v2-jp6`（`df6853f`）及 `v3` 修复后在全量评测集上 **0 回退、3 项全正收益**（见图 3 右侧）：

| Case | 语种 / 数据集 | 时长 | Bug 类型 | 修复前后局部差异 | 单条得分变化 (`old → new`) |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **`known:32`** | `fr` / `known238` | `32.0s` | 法语技术词保护占位符泄露 | `GPT-G5` 在保护替换后未还原，输出非法内部标记 **`zzasrprotectedgzz-G5`**；修复后正确还原 `GPT-G5` | `78.10 → 83.21` (**`+5.11`**) |
| **`known:117`** | `en` / `known238` | `30.17s` | 英语长订单号逗号误转小数点 | 订单号 `20,260,810,9173` 被旧规则改成 **`20.260.810.9173`**；修复后去逗号合并为连续数字 **`202608109173`** | `84.78 → 91.30` (**`+6.52`**) |
| **`human-ordinary:lotusdis-test-M03-001117`** | `th` / `human_ordinary128` | `4.16s` | 泰语口语约数区间（Thai ranges）过度规范化 | 泰语"种了两三棵树"中的约数词 **`สองสามต้น`** 被旧规则强转为 **`23ต้น`**（"23棵树"！）；新增泰语约数保护后完整保留原意 | `85.51 → 94.20` (**`+8.69`**) |

- **`known:32` (`fr`, 32.0s)**
  - **参考文本 (`ref`)**：`Cette séance de partage sur les technologies d’intelligence artificielle présentera des termes spécialisés tels que BERT, Transformer, Self-Attention, Multi-Head Attention, Cross-Attention, GPT, T5, Encoder, Decoder, Embedding, Tokenization, Positional Encoding, Layer Normalization, Feed-Forward Network et Residual Connection.`
  - **修复前 (`v1 规则 hyp`)**：`Cette séance de partage sur les technologies d'intelligence artificielle présentera des termes spécialisés tels que BERT transformé Self-Attention, Multi-Head Attention, Cross-Attention, Multi-Head Attention, Cross-Attention zzasrprotectedgzz-G5, Encoder, Decoder, Embedding, Tokenization, Positional Encoding, Layer Normalization, Feed Forward Network and Residual ConnectionThank you.`（得分 `78.10`）
  - **修复后 (`v2/v3 规则 hyp`)**：`Cette séance de partage sur les technologies d'intelligence artificielle présentera des termes spécialisés tels que BERT transformé Self-Attention, Multi-Head Attention, Cross-Attention, Multi-Head Attention, Cross-Attention GPT-G5, Encoder, Decoder, Embedding, Tokenization, Positional Encoding, Layer Normalization, Feed Forward Network and Residual ConnectionThank you.`（得分 **`83.21`**，**`+5.11`**）
- **`known:117` (`en`, 30.17s)**
  - **参考文本 (`ref`)**：`The pass rate increased from 89.6% to 93.2%, an increase of 3.6 percentage points, but low-light scenes still cannot be directly judged as meeting the standard. Please check verification code 005917, order number 20260810009173, and the test email service_01@example.com.`
  - **修复前 (`v1 规则 hyp`)**：`The pass rate increased from 89.6% to 93.2%, an increase of 3.6 percentage points, but low-light scenes still cannot be directly judged as meeting the standard. Please check the verification code 005917, order number 20.260.810.9173. And the test email service 01 at examplee.com. .`（得分 `84.78`）
  - **修复后 (`v2/v3 规则 hyp`)**：`The pass rate increased from 89.6% to 93.2%, an increase of 3.6 percentage points, but low-light scenes still cannot be directly judged as meeting the standard. Please check the verification code 005917, order number 202608109173. And the test email service 01 at examplee.com. .`（得分 **`91.30`**，**`+6.52`**）
- **`human-ordinary:lotusdis-test-M03-001117` (`th`, 4.16s)**
  - **参考文本 (`ref`)**：`ไม่เคยกินแต่ว่าที่บ้านปลูกเหมือนกันมะยงชิดปลูกได้สองสามต้นเหมือนกันนะ`
  - **修复前 (`v1 规则 hyp`)**：`ไม่เคยกินแต่ว่าที่บ้านปลูกเหมือนกันว่ายองชิดปลูกได้23ต้นเหมือนกันนะ`（得分 `85.51`）
  - **修复后 (`v2/v3 规则 hyp`)**：`ไม่เคยกินแต่ว่าที่บ้านปลูกเหมือนกันว่ายองชิดปลูกได้สองสามต้นเหมือนกันนะ`（得分 **`94.20`**，**`+8.69`**）

---

## 2. 全部 19/238 条残余语种误判（Wrong-LID）完整清单与成因拆解

**口径对齐说明**：`v1-jp6` / `v2-jp6` 在 `known238` 上共有 **19 条**含错判分片（占 `8.0%`），精确拆解为 3 类（见图 2 右侧 & 图 5 左侧散点）：
1. **整句 / 首段错判为 `en`（12 条）**：全部由密集英文模型/厂商词或纯数字触发；`v3` 2-Pass LID 救回已零误伤挽救 **2 条**（`known:45`, `known:103`），仍残余 **10 条**。
2. **仅尾部 `<1s` 残片错判为 `en`（3 条）**：`known:32`（0.55s）、`known:62`（0.58s）末尾吐出 `Thank you.`，`known:193`（0.93s）仅吐 1 个句号 `.`（周报计 `14` 条非英语→`en` 时未计入仅句号的 `known:193`，全量严格统计为 `15` 条，占 `78.9%`）。**关键发现：这 3 条与第 5 类 30s VAD 强切直接联动！**
3. **非 `en` 跨语种错判（4 条）**：`known:27`（de→zh）、`known:147`（es→es+ru）、`known:190`（zh→ja+zh）、`known:218`（fr→fr+ja）。

### 2.1 19 条 Wrong-LID 诊断总表（按 Case ID 排序）

| # | Case | 类型 | `true → v2 (v3)` | 错判分片 `p1 / p2 / avg_lp` | 触发词 / 现象 | 得分 (`v2 → v3`) |
| :-: | :--- | :---: | :--- | :--- | :--- | :---: |
| 1 | **`known:1`** | 整句/首段→en | `es → en` | `0.782` / `es:0.164` / `-0.768` | 英文模型名 `Whisper large-v3 / Whisper large` | `78.85` |
| 2 | **`known:3`** | 整句/首段→en | `es → en` | `0.562` / `ja:0.193` / `-0.921` | 纯口语手机号 `18610223345`（无西语实词） | `-72.73` |
| 3 | **`known:27`** | 非en跨语种 | `de → zh` | `0.992` / `—` / `-0.740` | 德语短口语手机号 `18610223345`（3.55s 误判 `zh`） | `81.82` |
| 4 | **`known:32`** | <1s尾段→en | `fr → fr/en` | `0.393` / `ru:0.140` / `-0.832` | 31.45s 主句正确，0.55s 残尾误判 `en` 吐 `Thank you.` | `83.21` |
| 5 | **`known:45`** | 整句/首段→en | `ja → en` (**v3:`ja` 救回**) | `0.791` / `ja:0.047` / `-0.781` | 英文模型名 `Whisper large-v3-turbo`（**v3 已救回**） | `17.39 → 54.35` |
| 6 | **`known:62`** | <1s尾段→en | `es → es/en` | `0.345` / `ru:0.165` / `-0.820` | 37.25s 主句正确，0.58s 残尾误判 `en` 吐 `Thank you.` | `95.54` |
| 7 | **`known:66`** | 整句/首段→en | `fr → en` | `0.932` / `es:0.010` / `-0.650` | 法语中密集夹杂 9 个英文开源 TTS 项目名 | `75.49` |
| 8 | **`known:82`** | 整句/首段→en | `de → en` | `0.783` / `de:0.048` / `-0.348` | 德语中密集夹杂 9 个英文开源 TTS 项目名 | `72.82` |
| 9 | **`known:103`** | 整句/首段→en | `ru → en` (**v3:`ru` 救回**) | `0.719` / `ru:0.029` / `-0.895` | 俄语中密集夹杂 9 个英文开源 TTS 项目名（**v3 已救回**） | `46.36 → 80.00` |
| 10 | **`known:111`** | 整句/首段→en | `ru → en` | `0.982` / `es:0.005` / `-0.604` | 纯口语手机号 `18610223345`（3.87s 误判 `en`） | `81.82` |
| 11 | **`known:146`** | 整句/首段→en | `ru → en/en` | `0.954` / `ru:0.007` / `-0.548` | 俄语短句中英文模型名占半数以上音节 | `12.73` |
| 12 | **`known:147`** | 非en跨语种 | `es → es/ru` | `0.197` / `—` / `-0.240` | 31.39s 西语主句正确，0.74s 残尾低置信度误判 `ru` | `71.00` |
| 13 | **`known:190`** | 非en跨语种 | `zh → ja/zh` | `0.441` / `—` / `-0.349` | 首段 1.54s 含 `AI的大脑`（日中同形汉字/发音）误判 `ja` | `93.75` |
| 14 | **`known:191`** | 整句/首段→en | `th → en` | `0.540` / `th:0.243` / `-0.334` | 中式口音泰语夹杂 `Whisper large-v3-turbo` | `13.46` |
| 15 | **`known:193`** | <1s尾段→en | `es → es/en` | `0.298` / `ru:0.207` / `-0.165` | 31.64s 西语主句正确，0.93s 残尾误判 `en` 仅吐 `.` | `95.32` |
| 16 | **`known:199`** | 整句/首段→en | `de → en` | `0.594` / `de:0.101` / `-0.167` | 德语短句夹杂 `Whisper large-v3-turbo` | `75.41` |
| 17 | **`known:202`** | 整句/首段→en | `fr → en/en/fr` | `0.685` / `es:0.080` / `-0.504` | 首 2 个极短包（1.15s+1.63s）含 `Phanthy Pantheon` | `77.11` |
| 18 | **`known:204`** | 整句/首段→en | `fr → en` | `0.775` / `fr:0.078` / `-0.478` | 法语中密集罗列 15 家英文科技厂商名（OpenAI 等） | `75.68` |
| 19 | **`known:218`** | 非en跨语种 | `fr → fr/ja` | `0.188` / `—` / `-0.373` | 35.90s 法语主句正确，6.79s 尾段极低置信度误判 `ja` | `74.06` |

### 2.2 全部 19 条 Wrong-LID 逐字原样摘录（`ref` / `hyp` 完整无截断）

<details open>
<summary><b>点击展开 / 收起全部 19 条逐字文本对照（完整原样，CSV 见 <code>data/02_all_19_wrong_lid.csv</code>）</b></summary>

**1. `known:1`**（`es → en`｜时长 `6.18s`，分包 `[6.18]`｜得分 `78.85` → `78.85`）
- `ref`：`Los modelos de audio incluyen Whisper large-v3 y Whisper large.`
- `v1/v2 hyp`：`Los modelos de aglio incluyen whisper large meteras y whisper lark.`

**2. `known:3`**（`es → en`｜时长 `6.02s`，分包 `[6.02]`｜得分 `-72.73` → `-72.73`）
- `ref`：`18610223345`
- `v1/v2 hyp`：`And final, you will roll 223345.`

**3. `known:27`**（`de → zh`｜时长 `3.55s`，分包 `[3.55]`｜得分 `81.82` → `81.82`）
- `ref`：`18610223345`
- `v1/v2 hyp`：`1261023345`

**4. `known:32`**（`fr → fr/en`｜时长 `32.0s`，分包 `[31.45, 0.55]`｜得分 `83.21` → `83.21`）
- `ref`：`Cette séance de partage sur les technologies d’intelligence artificielle présentera des termes spécialisés tels que BERT, Transformer, Self-Attention, Multi-Head Attention, Cross-Attention, GPT, T5, Encoder, Decoder, Embedding, Tokenization, Positional Encoding, Layer Normalization, Feed-Forward Network et Residual Connection.`
- `v1/v2 hyp`：`Cette séance de partage sur les technologies d'intelligence artificielle présentera des termes spécialisés tels que BERT transformé Self-Attention, Multi-Head Attention, Cross-Attention, Multi-Head Attention, Cross-Attention GPT-G5, Encoder, Decoder, Embedding, Tokenization, Positional Encoding, Layer Normalization, Feed Forward Network and Residual ConnectionThank you.`

**5. `known:45`**（`ja → en`｜时长 `7.75s`，分包 `[7.75]`｜得分 `17.39` → `54.35` ✅ **v3 已救回**）
- `ref`：`音声モデルにはWhisper large-v3、Whisper large-v3-turboが含まれます。`
- `v1/v2 hyp`：`In some order in your own whisper, large b, some whisper, large b, large b, triple.`
- `v3 hyp`：`検証モデルには Whisper、LargePay3、 Whisper、LargePay、LargePayTurple`

**6. `known:62`**（`es → es/en`｜时长 `37.83s`，分包 `[37.25, 0.58]`｜得分 `95.54` → `95.54`）
- `ref`：`El humano digital de 4Paradigm puede crear para cada persona modelos exclusivos de forma del rostro, forma de la boca, expresiones y voz. El usuario sube unos 30 segundos de material de vídeo, la personalización del humano digital se completa en unos 30 minutos y, tras introducir el texto, el vídeo se genera en tan solo unos 10 minutos en el mejor de los casos. La plataforma también admite la traducción a más de 100 idiomas y la sincronización labial, lo que permite al mismo humano digital crear contenido de forma continua para distintos países.`
- `v1/v2 hyp`：`El humano digital de Puerpa Alin puede crear para cada persona modelos exclusivos de forma del rostro, forma de la boca, expresiones y voz. El usuario sube unos 30 segundos de material video. La personalización del humano digital se completa en unos 30 minutos y tras introducir el texto, el video se genera en tan solo unos 10 minutos en el mejor de los casos. La plataforma también admite la traducción a más de 100 idiomas y la sincronización labial, lo que permite al mismo humano digital crear contenido de forma continua para distintos países.Thank you.`

**7. `known:66`**（`fr → en`｜时长 `14.59s`，分包 `[14.59]`｜得分 `75.49` → `75.49`）
- `ref`：`Les projets open source comprennent ChatTTS, Fish Speech, CosyVoice, StyleTTS2, F5-TTS, Kokoro, Piper, OpenVoice et GPT-SoVITS.`
- `v1/v2 hyp`：`LiPoJet open source comp.ln check TTS, FishPeach, CozyVoice style TTS2, F5 TTS, Kokoro, Hyper, OpenVoice, and GPT, Sobex.`

**8. `known:82`**（`de → en`｜时长 `14.63s`，分包 `[14.63]`｜得分 `72.82` → `72.82`）
- `ref`：`Zu den Open-Source-Projekten gehören ChatTTS, Fish Speech, CosyVoice, StyleTTS2, F5-TTS, Kokoro, Piper, OpenVoice und GPT-SoVITS.`
- `v1/v2 hyp`：`So again, open source project here on Chat TTS, Fish Beach, Cosy Voice, Style TTS, Pokoro, Piper, Open Voice on GPT Solvers.`

**9. `known:103`**（`ru → en`｜时长 `13.22s`，分包 `[13.22]`｜得分 `46.36` → `80.00` ✅ **v3 已救回**）
- `ref`：`К проектам с открытым исходным кодом относятся ChatTTS, Fish Speech, CosyVoice, StyleTTS2, F5-TTS, Kokoro, Piper, OpenVoice и GPT-SoVITS.`
- `v1/v2 hyp`：`Breakdowns with the code of the Codermatmosets chat TPS. Fish Peach, Cosy Voice, Style TPS, Dawn, Beta TPS, Kokoro Piper. Open Voice and GPT Solpeats.`
- `v3 hyp`：`Пректом с открытым исходным годом от носа с чат и TTS. Fish Speech, Cose Voice, Style TTS, тон, Beta TTS, Kokoro Piper, Open Voice и GPT Solveets.`

**10. `known:111`**（`ru → en`｜时长 `3.87s`，分包 `[3.87]`｜得分 `81.82` → `81.82`）
- `ref`：`18610223345`
- `v1/v2 hyp`：`1860-2233-345`

**11. `known:146`**（`ru → en/en`｜时长 `6.98s`，分包 `[3.01, 3.97]`｜得分 `12.73` → `12.73`）
- `ref`：`К аудиомоделям относятся Whisper large-v3, Whisper large-v3-turbo.`
- `v1/v2 hyp`：`How dear my dear my dear my dear my sister's whisperlargely whispered largely to the turtle.`

**12. `known:147`**（`es → es/ru`｜时长 `32.12s`，分包 `[31.39, 0.74]`｜得分 `71.00` → `71.00`）
- `ref`：`La tasa de aprobación aumentó del 89.6% al 93.2%, es decir, 3.6 puntos porcentuales, pero en escenarios de baja iluminación todavía no se puede determinar directamente que se cumpla el estándar. Compruebe el código de verificación 005917, el número de pedido 20260810009173 y el correo electrónico de prueba service_01@example.com.`
- `v1/v2 hyp`：`La tasa de formación aumentó de 89, 6% en 93, 2% en 93, 2% en 63 puntos porcentuales, pero en escenarios de baja iluminación todavía no se puede determinar directamente que se cumpla el estándar. Comple el código de verificación y no se interviene en esa tía, el número de pedidos 9801W-T63 y el correo electrónico de prueba service 01 arroba examble.Продолжение следует...`

**13. `known:190`**（`zh → ja/zh`｜时长 `18.79s`，分包 `[1.54, 17.25]`｜得分 `93.75` → `93.75`）
- `ref`：`AI的大脑，是不断积累的模型、数据和行业知识；AI的身体，是能够统一调度的算力基础设施；它前进的方向，则是能源、体育、制造、消费电子和更多真实产业。`
- `v1/v2 hyp`：`AIの大脳无断积累的模型数据和行业知识AI的身体是能够统一调度的算力基础设施它前进的方向则是能源、体育、制造、消费电子和更多真实产业`

**14. `known:191`**（`th → en`｜时长 `5.54s`，分包 `[5.54]`｜得分 `13.46` → `13.46`）
- `ref`：`โมเดลเสียง ได้แก่ Whisper large-v3 และ Whisper large-v3-turbo`
- `v1/v2 hyp`：`"You would have seen the gift of the Lord and the Lord.`

**15. `known:193`**（`es → es/en`｜时长 `32.57s`，分包 `[31.64, 0.93]`｜得分 `95.32` → `95.32`）
- `ref`：`Antes de hacer un pedido por internet, compruebe las especificaciones del producto, el contenido neto, la fecha de caducidad y el precio por unidad, y confirme que la dirección de entrega es correcta antes de pagar. Si el producto recibido está dañado o falta algún artículo, solicite el servicio posventa desde la página del pedido y, según las reglas de la plataforma, elija devolución con reembolso o solo reembolso.`
- `v1/v2 hyp`：`Antes de hacer un pedido por internet, compruebe las especificaciones del producto, el contenido neto, la fecha de caducidad y el precio por unidad y confirme que la dirección de entrega es correcta antes de pagar. Si el producto recibido está dañado o falta algún artículo, solicite el servicio postventa desde la página del pedido y según las reglas de la plataforma, el IE devolución con remunerso o remunerso..`

**16. `known:199`**（`de → en`｜时长 `8.16s`，分包 `[8.16]`｜得分 `75.41` → `75.41`）
- `ref`：`Zu den Audiomodellen gehören Whisper large-v3 und Whisper large-v3-turbo.`
- `v1/v2 hyp`：`Sudden Audiomodellen gehören mini span. Large V3A, Wuncomispa, Large V3A Turbo.`

**17. `known:202`**（`fr → en/en/fr`｜时长 `35.04s`，分包 `[1.15, 1.63, 32.25]`｜得分 `77.11` → `77.11`）
- `ref`：`Phanthy Pantheon est le « centre de dispatching général » de différents modèles spécialisés. Après la demande de l’utilisateur, l’AI Agent commence par comprendre la question et décomposer la tâche, puis choisit un modèle mondial vertical approprié pour l’accomplir en collaboration. PhanRouter ressemble à un centre de régulation du trafic : il relie uniformément différents modèles tout en conciliant efficacité, rapidité, stabilité et coût.`
- `v1/v2 hyp`：`Thank you, Matthew.dispatching jury.de différents modèles spécialisés. Après la demande de l'utilisateur, les agents commencent par comprendre la question de l'idée qu'on pose de la tâche, puis choisissent un modèle mondial vertical accompli pour l'accomplir en collaboration. Scent World Tour est simple, un centre de réglation du graphique. Ils volent uniformément différents modèles tout en consignant efficacité, rapidité, stabilité, écoute.`

**18. `known:204`**（`fr → en`｜时长 `19.33s`，分包 `[19.33]`｜得分 `75.68` → `75.68`）
- `ref`：`Les principaux fournisseurs comprennent OpenAI, ElevenLabs, MiniMax, Alibaba Cloud Tongyi, iFlytek, ByteDance, Microsoft, Google, Amazon, Baidu, Volcano Engine, Cartesia et PlayHT. `
- `v1/v2 hyp`：`The Francisco fornisseurs comprend OpenAI, 11Lads, Minimax, Alibaba, Cloud, Tone, eFlightech, ByteDance, Microsoft, Google, Amazon, Baidu, Boa Cana Engine, Cartesia, and PlayHT.`

**19. `known:218`**（`fr → fr/ja`｜时长 `42.69s`，分包 `[35.9, 6.79]`｜得分 `74.06` → `74.06`）
- `ref`：`L’humain numérique de 4Paradigm peut créer pour chaque personne des modèles dédiés de forme du visage, de forme de la bouche, d’expressions et de voix. L’utilisateur téléverse environ 30 secondes de vidéo, la personnalisation de l’humain numérique est terminée en environ 30 minutes, et après la saisie du texte, une vidéo peut être générée en environ 10 minutes au plus vite. La plateforme prend également en charge la traduction dans plus de 100 langues et la synchronisation labiale, ce qui permet au même humain numérique de créer continuellement du contenu pour différents pays.`
- `v1/v2 hyp`：`Le même numérique de Campardine peut créer pour chaque personne des modèles dédiés de forme du visage, deux formes de visage, deux formes de la bouche, d'expression et de voix. L'utilisateur délèvesse environ 30 secondes de vidéo. La personnalisation de le même numérique est terminée en environ 30 minutes. Et après la saisie du texte, le vidéo peut être générée en environ 10 minutes ou plus vite. La plateforme est également en charge de la traduction en plus de 100 ans de la singe chronisation de la vie, ce qui permet au niveau de la plateforme de la plateforme,ご視聴ありがとうございました。`
- `v3 hyp`：`Le même numérique de Campardine peut créer pour chaque personne des modèles dédiés de forme du visage, deux formes de visage, deux formes de la bouche, d'expression et de voix. L'utilisateur délèvesse environ 30 secondes de vidéo. La personnalisation de le même numérique est terminée en environ 30 minutes. Et après la saisie du texte, le vidéo peut être générée en environ 10 minutes ou plus vite. La plateforme est également en charge de la traduction en plus de 100 ans de la singe chronisation de la vie, ce qui permet au niveau de la plateforme de la plateforme,ご視聴ありがとうございました`

</details>

---

## 3. `v1-jp6` 零重训四大核心提分机制与 11 条代表 Case

**工程价值**：`v1-jp6` 在**不修改任何模型权重、零额外显存**的前提下，仅靠解码与路由工程优化就使线上 Darvin 从 `72.52` 跃升至 **`73.64`（`+1.12`）**、离线错字减少 **`-984`**，7/8 语种全面正向。以下为 4 大机制涨幅最大的 11 条实测救回案例：

![图 3｜工程零重训救回机制与数字规范化 Bug 修复实测收益](charts/03_v1_rescues_and_numeric_fixes.png)

### 3.1 机制一：8 语种严格限制（`restrict_langs`）

关闭 99 语种自由预测，将 LID 限制在目标 8 语种内，彻底根除泰/日语被误分至冰岛语（`is`）、越南语（`vi`）、韩语（`ko`）导致的整句乱码。

- **`large-test:th:cv17:test:common_voice_th_25672432.mp3`**（`large_test` / `th`｜时长 `4.61s`｜预测 `is → th`｜得分 `-13.33 → 96.67`，**`+110.00`**）
  - `ref`：`มันคงจะไม่น่าสังเกตเห็นตรงนั้น`
  - `V5 hyp`：`Menn kungja maina þanggeir hinn tónnann.`
  - `v1-jp6 hyp`：`มันคงจะไม่น่าฝังเกตเห็นตรงนั้น`
- **`large-test:th:cv17:test:common_voice_th_25662255.mp3`**（`large_test` / `th`｜时长 `3.17s`｜预测 `vi → th`｜得分 `0.00 → 100.00`，**`+100.00`**）
  - `ref`：`ดูแลตัวเองด้วย`
  - `V5 hyp`：`Đủ là tôi em đuôi`
  - `v1-jp6 hyp`：`ดูแลตัวเองด้วย`
- **`human-ordinary:cv17-ja-test-common_voice_ja_36355640`**（`human_ordinary128` / `ja`｜时长 `4.54s`｜预测 `ko → ja`｜得分 `85.71 → 100.00`，**`+14.29`**）
  - `ref`：`やっぱり納豆はおいしいですね`
  - `V5 hyp`：`やっぱり 납돈はおいしいですね`
  - `v1-jp6 hyp`：`やっぱり納豆はおいしいですね。`

### 3.2 机制二：保守贝叶斯英文先验校准（`en_scale=0.50, en_min_p2=0.22`）

对 Base 编码器的 `en` 概率施加保守惩罚，将含英文品牌/技术词的日、法、德语句重新路由回真实语种及对应 LoRA。

- **`human-ordinary:cv17-ja-test-common_voice_ja_25718155`**（`human_ordinary128` / `ja`｜时长 `2.88s`｜预测 `en → ja`｜得分 `-50.00 → 100.00`，**`+150.00`**）
  - `ref`：`また新しいアイドルが出てきた`
  - `V5 hyp`：`Another new idol came out.`
  - `v1-jp6 hyp`：`また新しいアイドルが出てきた。`
- **`known:83`**（`known238` / `fr`｜时长 `8.03s`｜预测 `en → fr`｜得分 `27.87 → 59.02`，**`+31.15`**）
  - `ref`：`Les modèles audio comprennent Whisper large-v3 et Whisper large-v3-turbo.`
  - `V5 hyp`：`The model are you comprehend. We start large vitroits and we start large vitroits two-rubles.`
  - `v1-jp6 hyp`：`Les modèles audio comprends rispar large vitrote et rispar large vitrote tuible.`
- **`known:136`**（`known238` / `fr`｜时长 `19.94s`｜预测 `en → fr`｜得分 `37.06 → 66.47`，**`+29.41`**）
  - `ref`：`Cette réunion d’information sur le déploiement mentionne PyTorch, TensorFlow, JAX, Transformers et Diffusers, tandis que les outils d’inférence comprennent vLLM, SGLang, llama.cpp, TensorRT et ONNX Runtime.`
  - `V5 hyp`：`This meeting is about the deployment of the Tensors 4, Jax Transformers and Defensive as well as the S-T-Rain, Ymir, T-P, TensorRT and Omonex Rontem.`
  - `v1-jp6 hyp`：`Cette réunion d'information sur le déploiement mentionné avec Dorsh-Tensor-Four, Jack's Transformers et Defensive, tandis que les autres Estiraine, Verna, Illy, T.P., Tensor-RT et Omonex, Rontem.`
- **`known:81`**（`known238` / `de`｜时长 `24.67s`｜预测 `en → de`｜得分 `57.29 → 85.42`，**`+28.12`**）
  - `ref`：`Der heutige Filmaustausch beginnt mit Die Verurteilten, Lebewohl, meine Konkubine, Chihiros Reise ins Zauberland, Inception, Interstellar und Die wandernde Erde und bespricht anhand konkreter Ausschnitte Fachbegriffe wie Montage, Plansequenz, Einstellungsgröße, Schärfentiefe, Mise-en-scène, Parallelmontage und nichtlineares Erzählen. `
  - `V5 hyp`：`Today's discussion begins with the "Le Bivore", "My Concubine", "G-Heroes Reise in Saubornand", "Inception", "Interstellar" and "Ivan Derbe" and discuss concrete concepts such as: Montage, Prensakens, Einstellingsgröße, Schärfinkiefer, Mise Inche, Parallelmontage, and Mique Lineares Erzähler.`
  - `v1-jp6 hyp`：`Der heutige Film-Austausch beginnt mit den Verurteilten: Le Bivoure, Meine Konkubil, G-Heroes Reise in Saubonant, Inception, Interstellar und die Wandererde und bespricht anhand konkreter Ausschnitte Fachbegriffe wie Montage, Bremsakens, Einstellungsgröße, Schärfekiefer, Miesi-Engine, Parallelmontage und Mieke Lineares Erzählen.`

### 3.3 机制三：泰语防溢出重解（`th_temperature_inc=0.0` + `>12s` 静音谷子切分）

泰语 UTF-8 经 GPT-2 BPE 编码极易撑爆 224-token 窗口并触发升温乱码循环（如 V5 输出中夹杂中文/拉丁乱码）；锁定零升温+静默切分直接拉升泰语 **`+5.00` Raw（线上 `+3.95`）**。

- **`known:201`**（`known238` / `th`｜时长 `22.05s`｜预测 `th → th`｜得分 `7.93 → 65.17`，**`+57.24`**）
  - `ref`：`4Paradigm เปิดตัวและเปิดเป็นโอเพนซอร์สสำหรับเฟรมเวิร์ก Agent แบบมีร่างกายข้ามแพลตฟอร์ม PhanthyMotus โดยหวังว่าจะมอบ “สมองแบบมีร่างกาย” ที่นำกลับมาใช้ซ้ำได้ให้แก่หุ่นยนต์ฮิวแมนนอยด์ สุนัขหุ่นยนต์ โดรน และแขนกล ทำให้หุ่นยนต์ก้าวจากการทำตามคำสั่งแบบกลไกไปสู่ความสามารถในการมอง คิด ทำ และแก้ไขไปพร้อมกัน`
  - `V5 hyp`：`4 Paradeus  Bardout กัน และ begอดเป็น OpenSource สำหรับ CareerMidgetOS bên scope member/virt`
  - `v1-jp6 hyp`：`4Paradix เปิดตัวน และเปิดเป็น OpenSource สำหรับ Framework, Verge, ASEI แบบนี้ร่างกายทั้ง App for Massage, eMotus ตัวหว่าจะมองสมองแบบนี้ร่างกายที่นำกลับมาใช้ซ้ำได้ให้แก่หุนยืม ยิวดแม่น เล็กสุนัตร์หุนยืมดวนและแค้นกลดทำให้หุนยืมก้าจากการทำตามทำสั่งการบนไฟไปสู่ความสามารถในการมองคิดทำ และแก่คลายไปคร้องกัน`
- **`known:60`**（`known238` / `th`｜时长 `39.64s`｜预测 `th/th → th/th`｜得分 `13.13 → 60.61`，**`+47.47`**）
  - `ref`：`เรียนผู้โดยสารทุกท่านโปรดทราบ รถไฟที่มุ่งหน้าไปสถานีหางโจวตะวันออกกำลังจะเริ่มตรวจตั๋ว โปรดเตรียมเอกสารแสดงตนที่ยังใช้ได้ไว้ล่วงหน้า และเข้าแถวอย่างเป็นระเบียบตามคำแนะนำ ณ จุดให้บริการ ผู้โดยสารที่มากับเด็กหรือมีสัมภาระขนาดใหญ่ โปรดระวังก้าวเดิน และอย่าหยุดอยู่บริเวณทางเข้าบันไดเลื่อน หลังขึ้นรถแล้ว โปรดตรวจสอบหมายเลขตู้โดยสารและหมายเลขที่นั่ง วางสัมภาระไว้ในจุดที่กำหนด และรักษาทางเดินให้โล่ง หากต้องการความช่วยเหลือ สามารถติดต่อเจ้าหน้าที่ชานชาลาหรือพนักงานประจำตู้โดยสารได้ ผู้โดยสารที่ยังไม่ถึงเวลาตรวจตั๋ว โปรดรออย่างอดทนในพื้นที่รอ โดยยึดประกาศ ณ จุดให้บริการและข้อมูลบนจอแสดงผลอิเล็กทรอนิกส์เป็นหลัก `
  - `V5 hyp`：`พรีย์ผู้ technic cultureพรีย์ผู้ตัวรอยอย่างบดคนในพื้มที่รอ บ้วยยืดประการ จุดให้บลการ และข้อมูลบนเจอแสดงผล Electro Ami เป็นลัก`
  - `v1-jp6 hyp`：`เพลียงพูดด้วยสาร ทุกท่านปรวจทราบปัตบไฟที่มุ่น หน้าไปสลาหนี้หันโจวร ประวัติของตำนังจะเริ่มตัดตัดประกวบเกือนปิดสาย แสดนตดที่ยังใช้ได้ไว้รูปหน้า และท้องท้าวอยากเป็นรับเบียมตามคำแนะนำในละละ จึงให้บ่อยการพูดศาลที่มากับลิกมีสัมภาพขนาดใหญ่ ปรวมระวังก้าเดิน และยังอยู่อยู่บนเว้นทั้งเข้ามาได้เหลื่อนลังขึ้นนอกแล้วปรวมตัวนสอบหมายในเองพูดโดยสาร และหมายในที่แน่น่าวังสัมภาวไว้จุดติกำหนด แต่รักษาทางเดินให้โลก นะครับ ต้องการความช่วยเหลือสามารถติดต่อบจำแบบติชา ชาลา หรือนัดแนบประจำตัวเดินสา ได้คุเดินสา ที่ยำให้ขึงไม่ล่าประตับหว่า โตรงรอบตัวรอยอย่างบดคนในพื้มที่รอ บ้วยยืดประการ จุดให้บลการ และข้อมูลบนเจอแสดงผล Electro Ami เป็นลัก`
- **`known:48`**（`known238` / `th`｜时长 `20.39s`｜预测 `th → th`｜得分 `59.17 → 71.63`，**`+12.46`**）
  - `ref`：`ก่อนสั่งซื้อสินค้าออนไลน์ ให้ตรวจสอบสเปกสินค้า ปริมาณสุทธิ อายุการเก็บรักษา และราคาต่อชิ้นให้ดี ยืนยันว่าที่อยู่จัดส่งถูกต้องแล้วจึงชำระเงิน หากสินค้าที่ได้รับชำรุดหรือส่งมาไม่ครบ ให้ยื่นคำขอบริการหลังการขายผ่านหน้าคำสั่งซื้อ และเลือกคืนสินค้าพร้อมคืนเงิน หรือคืนเงินอย่างเดียว ตามกฎของแพลตฟอร์ม`
  - `V5 hyp`：`ความสั่งซ cue สินค้าอนไลน์ให้ตัวสอบ สดับสินค้าพี่มา・สุด กิตติอยู่การเก็บรักษา และราพาต่อชิ้นให้ดีกừngยี่นเขาที่อยู่จากส�uc Lilium ต้องแล้ว จึงชัมรำ冷น палคหากสินค้าที่จะรับชำรุจหรือสงมันไม่ครบ ให้ยิ้วทำข้าว�ãบบยกกeurลังกัน façon ผ่านหน้าทำสั่งซื้อและเลือกคือสินค้าโครมคและนึกคือสินค้าโกร้มคืนเดินหรือคืนเดินอย่างเหลี่ยว ตามคนของแพ้กต่อขอมา`
  - `v1-jp6 hyp`：`ความสั่งซื้อสินค้าออนไลน์ ให้ตรวจสอบ สดบสินค้าพิวาลสุดกิติ ติรยุการเก็บรักษา และราธาตอบชิ้นให้ดีกินยืนยันว่า พี่อยู่จากสงธุกต้องแล้ว จึงชำรับนันหนักหัดสินค้าที่ได้รับชำรุดหรือส่งมา แบกปกให้ยืมทำพอบ่อยการลังกัน ถ่ายผ่านหน้าทำสั่งซื้อและลือคืนสินค้าโกร้มคืนดันหรือคืนเนื่องยางเดิว ตามคนของแพ้นก็พอมา`

### 3.4 机制四：长音频漏吐塌缩重试（`>15s` 且 `tok_rate < 1.8 tok/s`）

针对超长音频只吐寥寥数词的提前截断（`known:50` 24.93s 仅吐 8 词），自动按 `<=15s` 静默谷重解并加严非空守卫，单条挽回 **`+53.88` 分**。

- **`known:50`**（`known238` / `es`｜时长 `24.93s`｜预测 `es → es`｜得分 `14.08 → 67.96`，**`+53.88`**）
  - `ref`：`HAMi fue creado y publicado originalmente como código abierto por 4Paradigm. En 2024 entró en CNCF Sandbox y en 2026 ascendió a proyecto en incubación de CNCF, permitiendo dividir la capacidad de cómputo bajo demanda y transferirla dinámicamente.`
  - `V5 hyp`：`en el centro de la capacidad de cómodo`
  - `v1-jp6 hyp`：`HMI fue creado y publicado originalmente como código abierto por cuatro paradigmas. en los milenios que te enteró entró en flores y en el centro de sandbox y en los milencios ascendió el proyecto en la incubación de cncnp permitiendo dividir la capacidad de cómputo bajo demanda y transferirla dinámicamente.`

---

## 4. 核心瓶颈深度拆解：泰语（`th`）与日语（`ja`）代表 Case

`th`（`51.15`，`2,806` 错字）与 `ja`（`53.89`，`1,505` 错字）合计贡献全量残余错字的 **`45.8%`**，但两者的突破路径截然不同：

![图 4｜核心瓶颈深度拆解：泰语 L2 口音天花板 vs. 日语 5h Qwen 蒸馏与 LID 救回](charts/04_th_ja_bottleneck_comparison.png)

### 4.1 泰语瓶颈（`known238:th`）：三大模型集体见顶于「中式 L2 口音 + 英文词 + 口语数字」

**核心结论（已用多模型对照与 39 组实验闭环证伪公开母语数据路线）**：我们对 5h Qwen 蒸馏母语泰语 + 真实 Tier-2 泰语（Isan / Elderly / TVSpeech）+ 质检通过的 430 条合成泰语做过 39 组 LoRA 扫参，全部 5 个**原生母语泰语测试集全面涨分**（如 `TVSpeech 82.77`、`ISAN 60.63`、`dev_real +2.19`），但 `known238:th` 始终停留在 `50.36 ~ 51.15`。原因一目了然——连 `Qwen3-ASR-1.7B`（`55.3`）和 `Omni-ASR 7B`（`55.6`）也在以下 5 条典型案例上集体崩盘：

| Case | 时长 | 场景特征 | Whisper `v2/v3` | `Qwen3-ASR-1.7B` | `Omni-ASR 7B` |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **`known:227`** | `3.39s` | 纯口语手机号 `18610223345`（中式口音读泰语数字） | `0.00` | `0.00` | `54.55` |
| **`known:191`** | `5.54s` | 中式泰语 + `Whisper large-v3-turbo`（且触发 `th→en` 误判） | `13.46` | `9.62` | `15.38` |
| **`known:52`** | `10.63s` | 泰语夹杂 9 个英文开源 TTS 名称（ChatTTS / Fish Speech 等） | `32.63` | `18.95` | `0.00` |
| **`known:178`** | `21.67s` | 百分比 + 6位验证码 + 14位订单号 + 英文邮箱混合播报 | `41.67` | `54.33` | `48.56` |
| **`known:134`** | `13.89s` | 泰语夹杂 15 家英文 AI 厂商名（OpenAI / ElevenLabs 等） | `45.95` | `16.22` | `16.22` |

- **`known:227` (`th`, 3.39s｜v2/v3 `0.00` vs Qwen `0.00` vs Omni-7B `54.55`)**
  - `ref`：`18610223345`
  - `v2/v3 hyp`：`ปัญหลืมป่าย 1-0223-345`
  - `Qwen3-ASR-1.7B hyp`：`เราถึงไปหนึ่งศูนย์สองสองสามสามสี่อ้า`
  - `Omni-ASR 7B hyp`：`ไปหนึ่งไปหนึ่งศูนย์สองสามสามสี่ห้า`
- **`known:191` (`th`, 5.54s｜v2/v3 `13.46` vs Qwen `9.62` vs Omni-7B `15.38`)**
  - `ref`：`โมเดลเสียง ได้แก่ Whisper large-v3 และ Whisper large-v3-turbo`
  - `v2/v3 hyp`：`"You would have seen the gift of the Lord and the Lord.`
  - `Qwen3-ASR-1.7B hyp`：`ภูมิเดชินที่แก่บิสประหลาดแก่สามและบิสประหลาดแก่สามไม่พูดว่า`
  - `Omni-ASR 7B hyp`：`โอ้โห้แจส ⁇ นได้แก่ว ⁇ สต์รานลานแกสัมจะว ⁇ สต์รานลานแกสัมธ ⁇ วอ`
- **`known:52` (`th`, 10.63s｜v2/v3 `32.63` vs Qwen `18.95` vs Omni-7B `0.00`)**
  - `ref`：`โครงการโอเพนซอร์ส ได้แก่ ChatTTS, Fish Speech, CosyVoice, StyleTTS2, F5-TTS, Kokoro, Piper, OpenVoice และ GPT-SoVITS`
  - `v2/v3 hyp`：`คุณการ 6M สอบสัตร์ได้แก่Charge OfficeJoy Speech Jocci vCastPasteLess 2 AF5-TTE ASI F9-CorePitchRabp 6K`
  - `Qwen3-ASR-1.7B hyp`：`โครงการโอเพนซอสได้แก่ชาดคอฟฟิชชอสกีจัลโคซีวิตาสติเลสสองเอฟเอทีทีเอซายโกโกโรติแพกอกิโลเทและบุคโตสบิสคา`
  - `Omni-ASR 7B hyp`：`โคมการบกเรียนส่อสัตว์ได้แก่ชาต ⁇ ออฟฟ ⁇ ชัลส์สปีจากคู่ซี่ว ⁇ ทยานสต ⁇ กเล็ตสองเกมส์พาห้าที่ที เกสส์ไอ ก ⁇ โตรก ฮ ⁇ ตแรกหก ค ⁇ โลเค และโต ⁇ ะบ ⁇ สหาร์ด`
- **`known:178` (`th`, 21.67s｜v2/v3 `41.67` vs Qwen `54.33` vs Omni-7B `48.56`)**
  - `ref`：`อัตราผ่านเพิ่มขึ้นจาก 89.6% เป็น 93.2% เพิ่มขึ้น 3.6 จุดเปอร์เซ็นต์ แต่ฉากที่มีแสงน้อยยังไม่สามารถตัดสินโดยตรงว่าผ่านเกณฑ์ได้ โปรดตรวจสอบรหัสยืนยัน 005917 หมายเลขคำสั่งซื้อ 20260810009173 และอีเมลทดสอบ service_01@example.com`
  - `v2/v3 hyp`：`เพิ่มขึ้นจาก 89.6% แบบเป็น 93.2% เพื่องขึ้น 36.0% แต่ชาร์คที่มีแส่น้อย ยังไม่สามารถตัดสินเป็นตัว์วัต์พันเกลา โดดสอบวังฮัสย์ ลินธุนโห้าเก้าหนึ่ง จิบ ตัวมายเอ็งท์ที่สามซื้อ 2026081009173 และเอีมัลพบสอบ Savage A01 แสด์ และเล็กโคม`
  - `Qwen3-ASR-1.7B hyp`：`เพิ่มขึ้นจากแต่ 99.6% แต่เป็น 93.2% เพิ่มขึ้น 3.6% แต่ชาที่มีใส่น้อยยังไม่สามารถตัดสิน โดยตัววัคซีนเคนา โปรดตรวจสอบว่าฮาร์ดดิ้นนั้น 005917 ประมาณยี่ ทำสามซื้อสอง 026810009173 และอีเมลทุกสอบสวิตช์ 018 เดซ่าเล็กโง่`
  - `Omni-ASR 7B hyp`：`เพ ⁇ ่มขึ้นจากแปดส ⁇ บเก้าจ ⁇ ดหกเปอร์เซ็นต์ และเป็นเก้าส ⁇ บสามจ ⁇ ดสองเปอร์เซ็นต์ เพ ⁇ ่มขึ้นสามจ ⁇ ดหกจ ⁇ ดเปอร์เซ็นต์ แต่ฉากที่มีแสงน้อยยังไม่สามารถตัดส ⁇ นโดยตัวว่าผ่านเจดาบททดสอบวางอัศรีนานศูนย์ศูนย์ห้าเก้าหนึ่งเจ็ดสมัยคําศัพท์ซื้อสองศูนย์สองหกศูนย์แปดหนึ่งศูนย์ศูนย์เก้าหนึ่งเจ็ดสาม และอีเมลทดสอบสว ⁇ จ ⁇ ศูนย์หนึ่งแปดเสาร์เล็กโคมา`
- **`known:134` (`th`, 13.89s｜v2/v3 `45.95` vs Qwen `16.22` vs Omni-7B `16.22`)**
  - `ref`：`ผู้ให้บริการหลัก ได้แก่ OpenAI, ElevenLabs, MiniMax, Alibaba Cloud Tongyi, iFlytek, ByteDance, Microsoft, Google, Amazon, Baidu, Tencent, Huawei, Volcano Engine, Cartesia และ PlayHT `
  - `v2/v3 hyp`：`คุณให้โบยการหลับได้แก่ OpenMain AI ไว้ล่าVinima ArribaMakupPunkic IllicatesVicadineK-VicrosoftPuplayAmazonBaduPenCentAwayUlthanoAMP-NECCupP-CupP-CupP-Cup`
  - `Qwen3-ASR-1.7B hyp`：`ผู้ให้บริการหลักได้แก่โอบ เจนเน็ต เอเลเวรา นิลิมา อาริบาบาร์ค โคนกิ อิลิเก บิเคดา เคมิโกสุด กรุเบย์ ฮามาโซน เรดู เจนเชน อเวโบ คาร์โน เอนกินเนค้า เคซิก และ เบอร์นา`
  - `Omni-ASR 7B hyp`：`ผู้ให้บร ⁇ การหลักได้แก่โอเคเด่นเอเนเวลา ม ⁇ น ⁇ มาก อาล ⁇ บาบาครับ คนก ⁇ จ อีล ⁇ เคน วีเคนได้ เคม ⁇ กโซโสต ค ⁇ ปเล อามาโซนเปย์ดู เคนเค ⁇ นเวโวทานนต เอ็น อีเนคาเคส ⁇ ท และเรือนา`

### 4.2 日语瓶颈（`known238:ja`）：最差 4 条 vs. `v8_ja5h_qwen` 提分 Top-3

**积极进展**：用本地 `Qwen3-ASR-1.7B` 蒸馏 `5.0 h` 真实日语科技音频训练的 `v8_ja5h_qwen` LoRA（`rank=32`）叠加 `v3` 2-Pass LID 救回，将 `known238:ja` 从 `50.83` 推升至 **`53.89`（`+3.06`）**，且 held-out `dev_real` 错字直降 **`-385`**。

**诚实报告残余痛点**：`known:61`（百分比+14位订单号+邮箱）在 `v8_ja5h_qwen` 上出现 `-5.38` 回退（带口音的长数字被片假名空耳成 `ユンシェンコード、シンガン...`）；`known:53`（`PhanClaw`）与 `known:7`（61.5s 超长多包）虽有 `+3.61` / `+2.62` 改善，仍受限于 L2 口音与专有名词。

| 分组 | Case | 时长 | `v2-jp6` | `v8_ja5h_qwen` | `v3 (+LID救回)` | 变化 (`v2 → v3`) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 最差 4 条 | **`known:45`** | `7.75s` | `17.39` | `17.39` | **`54.35`** | **`+36.96`** |
| 最差 4 条 | **`known:61`** | `30.36s` | `23.85` | `18.46` | **`18.46`** | **`-5.38`** |
| 最差 4 条 | **`known:53`** | `9.0s` | `19.28` | `22.89` | **`22.89`** | **`+3.61`** |
| 最差 4 条 | **`known:7`** | `61.5s` | `23.04` | `25.65` | **`25.65`** | **`+2.62`** |
| 增益 Top-3 | **`known:228`** | `22.95s` | `48.41` | `57.14` | **`57.14`** | **`+8.73`** |
| 增益 Top-3 | **`known:18`** | `17.67s` | `66.20` | `73.24` | **`73.24`** | **`+7.04`** |
| 增益 Top-3 | **`known:135`** | `23.78s` | `38.26` | `43.48` | **`43.48`** | **`+5.22`** |

#### 最差 4 条逐字对照

- **`known:45`**（`ja`, `7.75s`｜`v2 17.39` → `v8q 17.39` → `v3 54.35`，**`+36.96`**）
  - `ref`：`音声モデルにはWhisper large-v3、Whisper large-v3-turboが含まれます。`
  - `v2-jp6 hyp`：`In some order in your own whisper, large b, some whisper, large b, large b, triple.`
  - `v8_ja5h_qwen hyp`：`In some order in your own whisper, large b, some whisper, large b, large b, triple.`
  - `v3 (+LID救回) hyp`：`検証モデルには Whisper、LargePay3、 Whisper、LargePay、LargePayTurple`
- **`known:61`**（`ja`, `30.36s`｜`v2 23.85` → `v8q 18.46` → `v3 18.46`，**`-5.38`**）
  - `ref`：`合格率は 89.6% から 93.2% に上がり、3.6 ポイント増加しましたが、低照度シーンでは依然として直接合格と判定することはできません。認証コード 005917、注文番号 20260810009173、およびテスト用メールアドレス service_01@example.com を確認してください。`
  - `v2-jp6 hyp`：`非需要件の部数件の部数から当時は3.2%に支援あり、3.6ポイントを付加しましたが、地帳と支援では2連として直接公開と判定することはできません。この場合は、地帳と支援を使用することができます。`
  - `v8_ja5h_qwen hyp`：`非需要件の補足を受けの補足から当時は3.2%に支援あり、3.6ポイントを付加しましたが、地帳と支援では2連として直接公開と判定することはできません。ユンシェンコード、シンガンおキューせたい、シロンマンゴー、アシェロンマンゴー、エシェスタンシンス、パンシチェツンサン、オヨンピスト用メールアドレスサービス、オンテトオカゴー。`
- **`known:53`**（`ja`, `9.0s`｜`v2 19.28` → `v8q 22.89` → `v3 22.89`，**`+3.61`**）
  - `ref`：`PhanClawはAIデジタルアシスタントです。目標を理解し、手順を計画し、モデルやツールを呼び出してファイル、メール、スケジュールを処理できます。専門的なタスクに直面した場合は。`
  - `v2-jp6 hyp`：`は AE Digital Assistant です。ザモンドのタスクに直面した場合は`
  - `v8_ja5h_qwen hyp`：`は AE Digital Assistant です。では、ひとやくサムスメール。ザ・モンドダータスクに直面した場合は、`
- **`known:7`**（`ja`, `61.5s`｜`v2 23.04` → `v8q 25.65` → `v3 25.65`，**`+2.62`**）
  - `ref`：`4Paradigmのデジタルヒューマンは、一人ひとりに専用の顔の形、口の形、表情、音声のモデルを構築できます。ユーザーが約30秒の動画素材をアップロードすると、約30分でデジタルヒューマンのカスタマイズが完了し、原稿を入力すれば最短約10分で動画を生成できます。プラットフォームは100以上の言語の翻訳とリップシンクにも対応し、同じデジタルヒューマンで異なる国に向けて継続的にコンテンツを制作できます。`
  - `v2-jp6 hyp`：`広い、金融、製造、衣類、コンシューマーエレクトニクスなどの業界を構わしています。そのうち、アジア大原地のコプスは約1,000社で、グローバル展開の主要な基盤となっています。このパライデータル・ヒューマンは、一人一人に専用の顔のカフ、口のカフ、表紙を、補正のモデルを構築してできます。IoSanが約三十四秒のドアの素材をアップロードすると、約三十分でデジタルヒューマンのカスタマイズがかかわいい。ランダーよ。収録すれば、最低によく様子分で、ローアを制復できます。プラットフォームは、100以上の融合の方向といったシンクにも対応し、同じデジタルヒューマンで、いかがる国に向けて、経済的にコンテンツを立てておきます。`
  - `v8_ja5h_qwen hyp`：`広い、金融、製造、衣類、コンシューマーエレクトニクスなどの業界を構わしています。そのうち、アジア大原地のコプトは約1,000社で、グローバル展開の主要な基盤となっています。このうち、データル・ヒューマンは、一人一人に専用の顔のカブ、口のカブ、表紙を、補正のモデルを壊してできます。用作が約三十四秒のドアの素材をアップロードすると、約三十分でデジタルヒューマンのカスタマイズが、かえどしい。ランダーよ。収録すれば、最低によく様子分で、ローを製成できます。プラットフォームは、100以上の融合の方向といったシンクにも対応し、同じデジタルヒューマンで、いかがる国に向けて、経済的にコンテンツを立ててできます。`

#### `v8_ja5h_qwen` 增益最大 3 条逐字对照

- **`known:228`**（`ja`, `22.95s`｜`v2 48.41` → `v8q 57.14` → `v3 57.14`，**`+8.73`**）
  - `ref`：`異なるブランドのGPU、NPU、アクセラレータチップに対して、HAMi vGPUはそれらを一つのリソースプールに統合し、タスクの必要に応じて計算能力を分割、割り当て、回収します。企業はPhanthyCloudを通じてモデルやインテリジェントエージェントを呼び出すことも。`
  - `v2-jp6 hyp`：`パートナルプランのIPU、IPU、アクセラレータチップに対して、エアミニング、GPUはそれらを一つのリソースプールに投稿し、助けの必要に応じて計算のみをもまり、割り当て、回収します。企業は、センティクアと投じて、`
  - `v8_ja5h_qwen hyp`：`パートナルプランのRPU、RPU、アクセラレータチップに対して、エアミニンGPUはそれらを一つのリソースプールに投稿し、タスクの必要に応じて計算のみをごもあり、割り当て、回収します。企業は、Center Cloudを投じて、`
- **`known:18`**（`ja`, `17.67s`｜`v2 66.20` → `v8q 73.24` → `v3 73.24`，**`+7.04`**）
  - `ref`：`機械は膨大なデータから規則性を学び、新しい知識を発見できます。データを生産手段に、AIを規則性の発見、意思決定の支援、価値創出を行う新しいツールにします。`
  - `v2-jp6 hyp`：`Rashは、フォトライナーデータから不属性を学べり、新しい知識を発見できます。データを生産主体にAIを基直性の発見、イーズ決定の支援、価値増税を行う新しいツールにします。`
  - `v8_ja5h_qwen hyp`：`RDNAデータから不属性を学べり、新しい知識を発見できます。データを生産主体にAIを基直性の発見、イーズ決定の支援、価値増税を行う新しいツールにします。`
- **`known:135`**（`ja`, `23.78s`｜`v2 38.26` → `v8q 43.48` → `v3 43.48`，**`+5.22`**）
  - `ref`：`HAMiはもともと4Paradigmが作成し、オープンソース化したものです。2024年にCNCF Sandboxに入り、2026年にCNCFインキュベーションプロジェクトへ昇格しました。これにより、計算能力を必要に応じて分割し、動的に融通します。`
  - `v2-jp6 hyp`：`電源はもともとギャンパーダディング、熱く製紙、オープンソース化したものです。キュアルディションで必要なCSCF、Sandbox、TNbox、ITNG、CN2622CNSC、これにより計算能力を必要に応じて応じて主導的に流通します。`
  - `v8_ja5h_qwen hyp`：`デミはもともとは、ギャンパーラディング、厚く製紙、オープンソース化したものです。QD-TX3CSF、Sandbox、Tandbox、TNG、CN2622CNCSC、これにより、計算能力を必要に応じて、おまれし、動的に流通します。`

---

## 5. 线上流式 `VAD_MAX_SPEECH_S=30s` 强制硬切损伤与 Darvin `#233` 实证

**问题本质**：流式 VAD 设定的 `30.0s` 硬上限不感知语流停顿，长音频满 30s 立即一刀切，引发四大连锁损伤：① **词中截断丢词**；② **切口重复环**；③ **YouTube 字幕幻觉**（`Продолжение следует...`）；④ **切出 `<1s` 残尾直接触发第 2 类 `en`/`ru` Wrong-LID 幻觉**（如 `known:32/62/147/193`）。

![图 5｜语种误判诊断分布与线上流式 30s VAD 强切损伤时间轴](charts/05_wrong_lid_landscape_and_vad30s.png)

> **日志字段诚实声明**：Darvin 线上 `main.log` 仅记录单条 case 的最终拼接文本与总帧数，未打印子包毫秒切分戳；因此下表 5 条本地流式遥测切分时间戳取自与线上同参数的 `eval682_telemetry_r01.json`，而 Darvin 线上实测证据由 **`[case 233]`（即 `known:215`, `es`, `58.56s`, `1830 chunks`）** 逐词比对确认。

### 5.1 5 条 30s 强切典型切口损伤（`eval682_telemetry_r01.json` + `DATA_1210.json`）

| Case | 语种 | 总时长 & 分包切点 | 得分 (`v2`) | 切口损伤现象 |
| :--- | :---: | :---: | :---: | :--- |
| **`known:60`** | `th` | `39.64s` (`[32.22, 7.43]`) | `60.61` | P0 在 `32.22s` 强切，末尾直接触发泰语词 `ตัด`（切/断）4 连重复；P1 `7.43s` 丢失主语连接 |
| **`known:206`** | `ja` | `32.06s` (`[30.43, 1.63]`) | `46.62` | P0 在 `30.43s` 强切，残留尾段仅 `1.63s`（`p1=0.239` 极低置信度），解码成无意义片假名 `ば、ソータージ。` |
| **`known:21`** | `fr` | `39.58s` (`[32.41, 7.17]`) | `82.22` | P0 在 `32.41s` 强切在动词 `fournit` 与宾语 `un apparement...` 之间，破坏法语句法连贯性 |
| **`known:54`** | `ja` | `51.55s` (`[32.38, 19.17]`) | `60.16` | P0 在 `32.38s` 强切在 `番号を確認` 后，P1 首词将后续日语动词误译为无关词 `運輸し` |
| **`known:89`** | `ru` | `55.33s` (`[30.24, 25.09]`) | `92.14` | P0 在 `30.24s` 强切，切口处触发经典 YouTube 俄语字幕幻觉 **`Продолжение следует...`**（"未完待续..."）！ |

- **`known:60` (`th`, 39.64s, 切分 `[32.22, 7.43]`)**
  - `ref`：`เรียนผู้โดยสารทุกท่านโปรดทราบ รถไฟที่มุ่งหน้าไปสถานีหางโจวตะวันออกกำลังจะเริ่มตรวจตั๋ว โปรดเตรียมเอกสารแสดงตนที่ยังใช้ได้ไว้ล่วงหน้า และเข้าแถวอย่างเป็นระเบียบตามคำแนะนำ ณ จุดให้บริการ ผู้โดยสารที่มากับเด็กหรือมีสัมภาระขนาดใหญ่ โปรดระวังก้าวเดิน และอย่าหยุดอยู่บริเวณทางเข้าบันไดเลื่อน หลังขึ้นรถแล้ว โปรดตรวจสอบหมายเลขตู้โดยสารและหมายเลขที่นั่ง วางสัมภาระไว้ในจุดที่กำหนด และรักษาทางเดินให้โล่ง หากต้องการความช่วยเหลือ สามารถติดต่อเจ้าหน้าที่ชานชาลาหรือพนักงานประจำตู้โดยสารได้ ผู้โดยสารที่ยังไม่ถึงเวลาตรวจตั๋ว โปรดรออย่างอดทนในพื้นที่รอ โดยยึดประกาศ ณ จุดให้บริการและข้อมูลบนจอแสดงผลอิเล็กทรอนิกส์เป็นหลัก `
  - `P0 (32.22s, det=th, p1=0.8298)`：`พรีย์ผู้โดยสาร ทุกขั้นพรวมสารกับไฟที่มุ่มหน้า บัสสลาห์นี้หันโจว์ตะวันของคำนำจะเริ่มตัดตัดควน ควบเกือนผิดสาย ยิงสแดนตนที่ยังใช้ได้ไว้รูปหน้า และท่าค่าอยากเป็นราเบียบตามคำแนะนำ ในละละ จึงให้บ่การพูดย์สารที่มากับเด็กหรือมีสัมภาพ ขนาดใหญ่พรวมระวมกโปรวมก่าเดินและยังยุอยู่บนเว้นทั้งเข้ามาในเหลือนลัมขึ้นนอก แล้วโปรวมตัวสอบหมายได้ฟคุดยสาร แต่หมายได้ที่แน่น่า วังสำหรับไว้จุดิกำหน้า ท่าค์เดินให้โลก นะคะ ต้องการความช่วยเหนือสามารถติดต่อบจำแนะพิชชาลา หรือดนักแนบราจำตัวเดินสารที่ยังไม่ถึงเมื่อลาประตัดตัดตัดต`
  - `P1 (7.43s, det=th, p1=0.7621)`：`ตัวรอยอย่างบดคนในพื้มที่รอ บ้วยยืดประการ จุดให้บลการ และข้อมูลบนเจอแสดงผล Electro Ami เป็นลัก`
- **`known:206` (`ja`, 32.06s, 切分 `[30.43, 1.63]`)**
  - `ref`：`Phanthy万神殿は、異なる専門モデルの「総合ディスパッチセンター」です。ユーザーがニーズを提示すると、AI Agentがまず問題を聞き取り、タスクを分解し、適切な垂直世界モデルを選んで協調して完了します。PhanRouterは交通指令センターのように、異なるモデルを統一的に接続し、効果、速度、安定性、コストも考慮します。`
  - `P0 (30.43s, det=ja, p1=0.9188)`：`先日、ワンセンティは、大なる専門モデルの早急ディスパッチセンターで、様々なニーズを対応すると、AIエージェントをまます問題を聞き取り、タスクを分解し、エキシティブな債職世帯モデルを選んで強調して話します。となるか、交通シーンセンターのように、異なるモデルを動画でに接続し、こうか。`
  - `P1 (1.63s, det=ja, p1=0.2391)`：`ば、ソータージ。`
- **`known:21` (`fr`, 39.58s, 切分 `[32.41, 7.17]`)**
  - `ref`：`L’écosystème GPU mature à l’étranger dispose déjà de ressources de modèles de l’ordre d’environ 2 millions, tandis que l’écosystème national de calcul se situe actuellement autour de 200 000. Derrière cet écart se trouvent d’importants travaux d’adaptation des opérateurs, des frameworks, des pilotes et des performances. Avec EngineX, 4Paradigm transforme l’application de correctifs au cas par cas en adaptation groupée au niveau du moteur, et fournit un appariement bidirectionnel puce-modèle ainsi qu’un service de secours pour l’adaptation.`
  - `P0 (32.41s, det=fr, p1=0.7674)`：`Le système GPU naturel étranger dispose déjà d'une ressource de modèle de l'ordre d'environ 2 millions. Peintis que l'écosystème national de calcul s'est situé actuellement autour de 200 millions. Derrière cet écart, s'y trouvent d'importants travaux d'adaptation des opérateurs, des frameworks, des pilotes et des performances. LAK-Genex, Thorparadine transforme une application de corrective sévopeat par carrément d'adaptation compé, pour les computer et fournit.`
  - `P1 (7.17s, det=fr, p1=0.9343)`：`un apparement bidirectionnel plus modèle ainsi qu'en service de secours pour la bonne adaptation.`
- **`known:54` (`ja`, 51.55s, 切分 `[32.38, 19.17]`)**
  - `ref`：`ご乗客の皆さまにお知らせします。杭州東駅行きの列車はまもなく改札を開始します。有効な身分証明書をあらかじめご用意のうえ、現場の案内に従って整然とお並びください。お子さま連れ、または大きな荷物をお持ちのお客さまは、足元の安全にご注意いただき、エスカレーターの乗り口で立ち止まらないでください。乗車後は、車両と座席番号を確認し、荷物は指定の場所に置いて、通路を空けてください。お困りの際は、ホーム係員または車内乗務員にご連絡ください。まだ改札時間になっていないお客さまは、待合エリアでお待ちください。現場の放送と電子表示板の情報を基準としてください。 `
  - `P0 (32.38s, det=ja, p1=0.8877)`：`この客の皆様にお知らせします。東州都駅行きの列車が間もなく開発を開始します。横浜民本証明書、あらたかじめご用意の上へ、インタの案内にちょって手を手にじんとお学びください。お学びください。お客様連れ、または大きな荷物をお持ちのお客様は、おすもとも安心にご注意いただき、エスカレーターの乗り口へ立ち止まらないでください。ノーチャーは、9483線記番号を確認。`
  - `P1 (19.17s, det=ja, p1=0.9298)`：`運輸し、荷物は指定の場所に置いて、通路をかけてください。お困りの際は、お迎えまたは、車内の方にご連絡ください。まだ開催時間になっている。運座の放送と電子供給時間の情報を基準としてください。`
- **`known:89` (`ru`, 55.33s, 切分 `[30.24, 25.09]`)**
  - `ref`：`Уважаемые пассажиры, внимание. Поезд до Восточного вокзала Ханчжоу скоро начнёт проверку билетов. Заранее подготовьте действительный документ, удостоверяющий личность, и организованно встаньте в очередь согласно указаниям на месте. Пассажиры с детьми или крупным багажом, следите за своими шагами и не останавливайтесь у входа на эскалатор. После посадки проверьте номер вагона и места, положите багаж в отведённое место и не загораживайте проход. Если нужна помощь, обратитесь к сотруднику платформы или проводнику вагона. Пассажиры, у которых время проверки билетов ещё не наступило, терпеливо ожидайте в зоне ожидания. Ориентируйтесь на объявления на месте и информацию на электронных табло. `
  - `P0 (30.24s, det=ru, p1=0.9996)`：`Уважаемые пассажиры, внимание! Поезда восточного вокзала Ханшоу скоро начнет проверку БИИТа. Заранее подготовьте действительный документ, удостоверяющий личность, и организованно в станции в очередь согласно указанию на месте. Пассажиру с дизней или крупным багажом следите за своими шагами и не останавливайтесь у входа на эскалатор. После посадки проверьте номер вагона и места. Продолжение следует...`
  - `P1 (25.09s, det=ru, p1=0.999)`：`Положите багаж в отведенное место и не загораживайте проход. Если нужна помощь, обратитесь к сотруднику, ланформе или проводнику, лагонам, пассажиры, у которых время проверки вилетов еще не наступило, терпеливо ожидайте в зоне ожидания. Ориентируйтесь на объявления на месте и информацию на электронных табло.`

### 5.2 Darvin 线上日志实测证据：`[case 233]`（= `known:215`, `es`, `58.56s`, `1830 chunks`）

- **日志来源**：`log-evaluation-8a8d4447.zip` 内 `main.log` **第 7922 行**（`v1-jp6` 线上真实评测）。
- **逐词差异审计（线上流式 vs. 本地离线 `v1` `93.55`）**：线上流式 30s 切口处整段丢失 6 个词 **`"presión del del andén para auxiliar"`**（对应参考文本 `"al personal del andén o al auxiliar del vagón"`），同时将 `"suelos"` 替换为 `"sueldo"`。
  - `ref`：`Atención, pasajeros. El tren con destino a la estación de Hangzhou Este comenzará en breve el control de billetes. Preparen con antelación un documento de identidad válido y hagan fila ordenadamente siguiendo las indicaciones del personal en el lugar. Los pasajeros que viajen con niños o con equipaje voluminoso deben prestar atención al suelo y no detenerse en la entrada de las escaleras mecánicas. Después de subir al tren, comprueben el número de vagón y de asiento, coloquen el equipaje en el lugar indicado y mantengan despejado el pasillo. Si necesitan ayuda, pueden dirigirse al personal del andén o al auxiliar del vagón. Los pasajeros cuyo horario de control de billetes aún no haya llegado deben esperar con paciencia en la zona de espera, y tomar como referencia los avisos por megafonía y la información de las pantallas electrónicas. `
  - `Darvin 线上 v1 hyp`：`pasajeros el tren con destino a la estación de hong so este comenzará en breve el control de billetes preparan en carantilación un documento de identidad válido y a la fila ordenadamente siguiendo las indicaciones del personal en el lugar los pasajeros que viajen con niños o con equipaje voluminoso deben prestar atención a sueldo y no detenerse en la entrada de las escaleras mecánicas después de subir al tren comprueben el número de vagón y desierto coloquen el equipaje en el lugar indicado y mantengan despejado el pasillo si necesitan ayuda pueden dirigirse a los pasajeros cuyo horario de control de billetes aún no haya llegado de ver esperar con paciencia en la zona de espera y tomar como referencia a los avisos por megafonía y la información de las pantallas electrónicas`
  - `本地离线 v1 hyp`（得分 `93.55`）：`pasajeros el tren con destino a la estación de hong so este comenzará en breve el control de billetes preparan en carantilación un documento de identidad válido y a la fila ordenadamente siguiendo las indicaciones del personal en el lugar los pasajeros que viajen con niños o con equipaje voluminoso deben prestar atención a suelos y no detenerse en la entrada de las escaleras mecánicas después de subir al tren comprueben el número de vagón y desierto coloquen el equipaje en el lugar indicado y mantengan despejado el pasillo si necesitan ayuda pueden dirigirse a presión del del andén para auxiliar los pasajeros cuyo horario de control de billetes aún no haya llegado de ver esperar con paciencia en la zona de espera y tomar como referencia a los avisos por megafonía y la información de las pantallas electrónicas`

---

## 6. 面向下周迭代的优先级行动建议（冲击 `76–80+`）

| 优先级 | 行动项 | 对应解决的错误类别 | 显存开销 | 预期收益 |
| :---: | :--- | :--- | :---: | :--- |
| **P0** | 直接提交已验证的 **`v3` (`0561836`)** 至 Darvin JP6 & JP5 | 已含 `v2` 全量 6-LoRA + 3 项数字修复 + `ja5h` + 2-Pass LID 救回 | `0`（Peak `590.9 MiB`） | 线上预计 **`~75.0+`**（超越 V5 `72.52` 超 `+2.5`） |
| **P0** | 实现 **22–29s 静音谷软切 + 短尾段（`<2s`）语种继承** | 同时根治**第 5 类 30s 硬切损伤**与**第 2 类 3–5 条尾段幻觉**（`known:32/62/147/193/218`） | `0` | 消除切口丢词/字幕幻觉，清理 `~25%` 残余 Wrong-LID |
| **P1** | 升级 **分层 2-Pass LID 救回**（覆盖 `avg_lp ∈ (-0.55, -0.30]` 且 `p2≥0.04` 英文混说区） | 针对图 5 中仍残余的 `known:82 / 191 / 199 / 204` 等非英语整句误判 | `0`（按需 +80ms） | 再救回 `4–6` 条高损 Wrong-LID |
| **P1** | **内部定向录采 3–5h 中式口音（L2）泰语 & 日语音频**（含英文科技名、口语手机号/订单号） | 唯一经实验证明能突破**第 4 类 `th 51 / ja 53.9` 天花板**的杠杆 | 训练期离线 | 目标 `th 51 → 65+`、`ja 53.9 → 65+` |
| **P2** | Jetson Orin JP6 量化 **`Qwen3-ASR-1.7B`** 并发与 RTF 可行性摸底 | 评估下一代 JP6 主干或 `ja/th` 专家模型 | 需实测 3 实例并发 | 明确下一阶段架构上限 |

---

## 7. 审计数据来源与可复现文件路径汇总

1. **本地 4 代评测结果（`known238` + `1,210` 扩展集）**：
   - V5 基线：`/home/wangxinghong/asr/experiments/leaderboard-r01/results/eval682_det_r01/v5_baseline/{cases,summary}.json`
   - `v1-jp6`：`/home/wangxinghong/asr/experiments/leaderboard-r01/results/eval682_v7_r01/v1_jp6_ctrl/{cases,summary}.json`
   - `v2-jp6`：`/home/wangxinghong/asr/experiments/leaderboard-r01/results/eval682_v7_r01/v7_best_no_en/{cases,summary}.json`
   - `v8_ja5h_qwen`：`/home/wangxinghong/asr/experiments/leaderboard-r01/results/eval682_v7_r01/v8_ja5h_qwen/cases.json`
   - `v3` (`v8-r3`)：`/home/wangxinghong/asr/experiments/leaderboard-r01/results/eval682_v8_r01/v8_ja5h_lidrescue/{cases,summary}.json`
2. **LID 概率 / `avg_logprob` 与流式分包遥测**：
   - `/mnt/data/wangxinghong/asr/runs/lid_rescue_ablation/DATA_1210.json`
   - `/home/wangxinghong/asr/experiments/leaderboard-r01/results/eval682_telemetry_r01.json`
3. **数字规范化前/后精确对比源码**：
   - `git show bf4eb86:perception/plugins/asr_numeric.py` vs. 当前 `perception/plugins/asr_numeric.py`（配合 `/mnt/data/zengzhitao/embodied-ai/icefall-base-xasr-numeric-v1-20261029/manifest.json`）
4. **大模型对照（`Qwen3-ASR-1.7B` & `Omni-ASR 7B`）**：
   - `/mnt/disk3/zengzhitao/asr-experiments/omni7b-known238-20261110/RESULT.json`
5. **Darvin 线上实测日志**：
   - `v1-jp6` 线上成功日志：`/home/wangxinghong/asr/darvin_logs/log-evaluation-8a8d4447.zip`（`main.log` 第 7922 行 `[case 233]`）
   - `v2-jp6` 线上异常日志：`/home/wangxinghong/asr/darvin_logs/log-evaluation-67195295.zip`（`git clone` 阶段 GitHub TLS 断连，`0` 条推理运行）
