# zh_ngram.bin / ja_ngram.bin：字级 n-gram 书面语记忆格式（v1）

只读 mmap 的字级 6 阶 n-gram（stupid backoff）哈希表，随 App 分发（中文 `<shared>/zh_ngram.bin`，日文 `<shared>/mozc/ja_ngram.bin`）。全部小端，无压缩，仅存哈希指纹与量化概率，不含原文。

## 头部（40 字节，`<8sIIfffffI`）

| 偏移 | 类型 | 字段 | 说明 |
|---:|---|---|---|
| 0 | char[8] | magic | `TRIZHNG1` |
| 8 | u32 | version | 1 |
| 12 | u32 | order | 最高阶 N（1–8） |
| 16 | f32 | alpha | 附加权重参数 α |
| 20 | f32 | mu | 名次权重参数 μ |
| 24 | f32 | backoff | 退一阶的罚分（ln 0.4） |
| 28 | f32 | step | 量化步长（nat） |
| 32 | f32 | floor | 1 阶表里也没有的字记这个对数概率 |
| 36 | u32 | reserved | 0 |

紧跟 `order` 条目录，每条 `<QQ>`：第 n 阶表的文件偏移（4 字节对齐）、槽数。

## 各阶表

每阶一张开放寻址哈希表，`u32 slots[槽数]`，载荷 ≤ 0.75，线性探测；0 = 空槽。
- 键：n 个码点（句首占位码点 1 + 汉字）用 `ZhNgramHash`（`zh_ngram.h`，FNV 变体 + murmur3 fmix64）得 64 位哈希 h。
- 起始槽 = `((h & 0xFFFFFFFF) × 槽数) >> 32`；槽值 = `指纹 << 8 | q`，指纹 = `h >> 40`（24 位，为 0 时记 1）。
- 值：q = round(−ln P / step)，0–255。n ≥ 2 阶 P = 次数(n-gram) / 次数(前 n−1 字)（stupid backoff 的条件比），1 阶 P = 次数 / 总字数。

## 查表与回退（Stupid Backoff）

句子前加句首占位码点 `1`，逐字取「最长能查到的上下文」：从 `min(N, 位置 + 1)` 阶往下查，每退一阶加上 `backoff`；
都查不到就用 1 阶值，1 阶也没有则使用 `floor`。整句结果为各字对数概率之和。

## 来源与说明

- `zh_ngram.bin`：由中文维基百科第 1 段（CC BY-SA 4.0）、Tatoeba `cmn`（CC BY 2.0 FR）、LCCC（MIT）、Qwen2.5-0.5B 生成文本（Apache-2.0）与项目自写句统计生成；仅存 24 位哈希指纹与量化概率，不含原文，保守按 CC BY-SA 4.0 公开。
- `ja_ngram.bin`（App 内路径 `mozc/ja_ngram.bin`）：二进制格式与 `zh_ngram.bin` 完全相同，假名（平 / 片）、汉字、々均作为正文字计数；由日文维基百科第 1 段（CC BY-SA 4.0）、RealPersonaChat 训练集（CC BY-SA 4.0）与 Tatoeba `jpn`（CC BY 2.0 FR）统计生成，同样按 CC BY-SA 4.0 公开。
