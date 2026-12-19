# zh_ngram.bin：中文整句重排的字级 n-gram「书面语记忆」

整句重排的附加分（2026-12-07，`docs/typing/eval-methodology.md` §7）。引擎 `core/src/engine/zh_ngram.cpp` 只读 mmap，
挂在 `ZhRerankModel` 上：得分 = log P_重排模型 + α × S_ngram − μ × 名次。缺文件时只用重排模型（与旧版相同）。
生成：`scripts/build_zh_ngram.sh` → `data/rime/tools/zh_ngram_build.cpp`。

位置：`<shared>/zh_ngram.bin`。全部小端，无压缩。

## 头部（40 字节，`<8sIIfffffI`）

| 偏移 | 类型 | 字段 | 说明 |
|---:|---|---|---|
| 0 | char[8] | magic | `TRIZHNG1` |
| 8 | u32 | version | 1 |
| 12 | u32 | order | 最高阶 N（1–8） |
| 16 | f32 | alpha | 重排时 n-gram 分的权重 α |
| 20 | f32 | mu | 带 n-gram 时的名次罚分 μ（覆盖 `zh_rerank.bin` 里的 μ） |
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

## 打分（引擎与建表工具一致）

句子前加句首占位，逐字取「最长能查到的上下文」：从 min(N, 位置 + 1) 阶往下查，每退一阶加 `backoff`；
都查不到就用 1 阶值，1 阶也没有记 `floor`。整句分 = 各字之和。不归一化，只在同一组整句之间比大小。

## 语料与公平规矩

只用独立来源（中文维基、项目自有 / 可商用口语语料、本地模型生成的虚构新闻，许可见 `docs/LICENSES.md`）；
建表时含外部题库（人民日报 1998 全月）任一连续 8 字、或自家五套题库任一连续 6 字的整行丢掉。

## 日文表 ja_ngram.bin（2026-12-07，`docs/typing/eval-methodology.md` §9）

格式与上面完全相同；建表工具加 `--ja`：假名（平 / 片）、汉字、々 都算正文字一起计数，按其它字符切段，不做繁→简。
生成 `scripts/build_ja_ngram.sh`（日文维基第 1 段 + Tatoeba jpn ×3 + RealPersonaChat 训练部分，6 阶、次数 ≥ 2，α 0.3、μ 1.0，约 26 MB）。
位置 `<shared>/mozc/ja_ngram.bin`，挂在日文整句重排模型上（`MozcSession`），并开启「候选格重排」；缺文件时行为与旧版相同。
防泄漏：含 AJIMEE（全部可接受答案与左文脈）或自家日文题库任一连续 8 字的整行丢掉（维基 1,574 行、Tatoeba 9,517 行、RPC 64 行）。
