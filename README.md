# 拼音输入法词典（全拼方案）
本项目提供一套全拼拼音输入法词典，覆盖从单字到长词组的完整词表，词频数据来自多个独立来源融合校准而成，具体方法见[`merge_pipeline.md`](merge_pipeline.md)。针对不同输入法引擎提供了多种格式，按需下载即可。

## 文件说明
1. **pinyin.dict.yaml**
Rime 拼音方案源码词典，全量版，约53.4万条，含单字。放入 Rime 用户目录参与编译即可，覆盖面最全。词频列为 1–1000000 的整数。
2. **pinyin_lite.dict.yaml**
Rime 拼音方案源码词典，精简版，约23.6万条，含单字。词表更保守，适合追求响应速度或对词库体积有限制的场景。词频列同为 1–1000000 的整数。
3. **pinyin_fcitx5.dict**
预编译好的 fcitx5/libime 二进制词库，对应全量版，524726 条。权重与 dict.txt 的浮点列同源，即 log10((n + p/2) / 10)，档内先后完整保留。libime 的键空间把 lue/nue 与 lve/nve 视作同一拼写，48 组两种拼写并存的词条因此合并，故比文本词库少 48 条。放入 fcitx5 词典目录即可加载，不需要自己编译。
4. **pinyin_lite_fcitx4.mb**
预编译好的二进制词库，对应精简版，适配 fcitx4 等旧版引擎。
5. **dict.txt**
纯文本词频表，只收≥2字的词组、不含单字，约52.5万条。词频列为浮点数，换算公式与深蓝词库转换（imewlconverter）的 libime 权重一致，见下文「词频列」。适用于支持浮点词频的引擎（如 fcitx5 的 libime 模块）。
6. **dict_intrank.txt**
与 dict.txt 同词条、同行序，词频列为融合流程输出的整数（1–49383），不做插值。适配使用 16 位整数词频的输入法。
7. **dict_1m.txt**
与 dict.txt 同词条、同行序，词频列为 1–1000000 的整数。适配词频范围为一到一百万的主流拼音输入法。
8. **merge_pipeline.md**
词典是怎么从多个互相独立的词频来源清洗、去冗余、检测离群点、校准、合并出来的，完整思路都写在这里。
9. **converted/**
用深蓝词库转换把 dict_1m.txt（或 dict_intrank.txt）转成其他输入法格式的结果，每个文件按该格式实际的词频位数挑选版本，见下文「其他格式」。pinyin_fcitx5.dict 与 converted/libimetxt_1m.txt 由词频插值直接生成，不经过转换器。

## 词频列

三份文本词库（dict.txt、dict_intrank.txt、dict_1m.txt）词条相同、行序相同，只有词频列不同，可以逐行对照。

**dict_intrank.txt** 是基准：词频为融合流程输出的整数，按词频降序排列。

**dict.txt** 与 **dict_1m.txt** 在基准之上做档内插值。每个整数词频 n 是一个档位；档内词条按外部词库（THUOCL 十类、rime-ice 的 base/ext/8105）中的百分位中位数排序，未收录的词条排在档内末尾；档内序号 k、档内共 m 条，偏移 p = (k + 0.5) / m。

- dict_1m.txt：1–49383 的档位整段映射到 1–1000000，每档起点 L(n) = 1 + (n-1)×20 + ⌊(n-1)×12359 / 49382⌋，第 n 档占 [L(n), L(n+1)-1]，宽度 20 或 21；档内按 p 落点，取值 4–999991。宽度只由档位值决定，与档内条数无关。
- dict.txt：词频为 log10((n + p/2) / 10)，与 imewlconverter 的 libime 权重换算公式同向；n 为档位、p/2 为压进 (0, 0.5) 的档内偏移，因此 floor 与 round 两种回压都落回原档。

插值只决定同一词频内部的先后，不改变档与档之间的比例。按各自公式把词频还原成整数后，52.47 万条全部落回原档位。

1M 列只有 13039 个不同取值：49383 个档位映射到 100 万，每档只能分到 20 或 21 个整数。条数最多的档（uint16 = 65，39441 条）落在 1296–1316 这 21 个整数上。需要档内精细先后时用 dict.txt 或 pinyin_fcitx5.dict，两者的权重 524774 条互不相同。

## 其他格式

`converted/` 下是各输入法格式的词库。转换用深蓝词库转换（imewlconverter v3.7.0），源文件是 `dict_1m.txt`（4–999991 的整数词频）或 `dict_intrank.txt`。

每个文件都逐条核对过：按该格式重新导入后，每个（词条, 拼音）的词频与源文件完全一致，52.47 万条逐条比对，差异 0。

- 搜狗拼音备份 `.bin` 按（词条, 拼音）建索引，源文件中 246 组同词同音的重复词条会合并成一条，这是格式本身的限制。
- 青简 TSV、青简 qj、水杉三种格式在重新导入时把 lue/nue 拼写归并成 lve/nve，48 组词条因此换了拼写。按归并后的（词条, 拼音, 词频）多重集比对，524774 条完全一致。
- `libimetxt_1m.txt` 不是转换器输出：v3.7.0 写入的是原始整数词频，fcitx5 会把 50 万的权重直接压到候选首位。这里按 libime 的权重刻度自己生成，权重为 log10(词频/10)，值域 -0.9652 到 5.0，524774 条互不相同。装到 fcitx5 请用 libime 自带的编译工具把这份文本编译成二进制：

```
libime_pinyindict libimetxt_1m.txt sc.dict
```

| 文件 | 输入法 | 源版本 | 词频 |
| --- | --- | --- | --- |
| rime_1m.txt | Rime 中州韵 | dict_1m.txt | 4–999991 |
| qingjiantsv_1m.tsv | 青简 TSV | dict_1m.txt | 4–999991 |
| qj_1m.qj | 青简 qj | dict_1m.txt | 4–999991 |
| ggpy_1m.txt | 谷歌拼音 | dict_1m.txt | 4–999991 |
| qqpy_1m.txt | QQ 拼音 | dict_1m.txt | 4–999991 |
| bdpy_1m.txt | 百度拼音 | dict_1m.txt | 4–999991 |
| sxpy_1m.txt | 手心输入法 | dict_1m.txt | 4–999991 |
| sspy_1m.txt | 水杉输入法 | dict_1m.txt | 4–999991 |
| libimetxt_1m.txt | fcitx5/libime 文本 | dict_1m.txt | log10(词频/10)，-0.9652 到 5.0 |
| sgpybin_uint16.bin | 搜狗拼音备份 | dict_intrank.txt | 1–49383（16 位） |

没有列入的格式：搜狗拼音 txt、讯飞、微软拼音、Gboard、Win10 微软拼音、手机版词库等本身不带词频列，转出来只剩词条和拼音；二笔、极点五笔、五笔 86/98 等是形码格式，本词典没有对应的编码。

## 使用指南
1. 根据自己用的输入法引擎，从上面选对应文件下载。Rime 用户下载 `.dict.yaml` 放进用户目录重新部署；fcitx5/fcitx4 用户直接用预编译的 `.dict`/`.mb`，不需要额外编译；要用 `converted/` 里的新词频，就用 `libime_pinyindict` 把 `libimetxt_1m.txt` 编成 `.dict`，或换成对应引擎的格式。想自己导入纯文本词典的，参考输入法软件的词库导入说明，注意选择跟文件类型匹配的词频格式：浮点词频用 dict.txt，16 位整数词频用 dict_intrank.txt，一到一百万的整数词频用 dict_1m.txt。

## 参与共建
欢迎各位用户提交Issue反馈问题，或通过Pull Request贡献优质词汇数据。由于个人精力有限，词典更新频率可能不高，但会持续关注社区反馈。

## 开源协议
本项目采用[MIT开源协议](https://opensource.org/licenses/MIT)，您可以自由使用和修改代码。

---
如有疑问或建议，可通过GitHub Issues联系作者，或发送邮件至 lunzima@lunzima.net 。

祝您输入愉快！

---
# Pinyin Input Method Dictionary (Full Pinyin)
This repository provides a full-pinyin input method dictionary covering everything from single characters to long phrases. The frequency data is merged and calibrated from several independent sources; see [`merge_pipeline.md`](merge_pipeline.md) for the full methodology. Several formats are provided for different input method engines — pick what you need.

## Files Included
1. **pinyin.dict.yaml**: Rime schema source dictionary, full version, about 534K entries, includes single characters. Drop it into your Rime user directory and redeploy for the widest coverage. Weights are integers from 1 to 1000000.
2. **pinyin_lite.dict.yaml**: Rime schema source dictionary, lite version, about 236K entries, includes single characters. A more conservative word list, useful when you want faster response time or a smaller footprint. Weights are integers from 1 to 1000000.
3. **pinyin_fcitx5.dict**: Precompiled fcitx5/libime binary dictionary for the full version, 524,726 entries. Weights come from the same interpolation as dict.txt, log10((n + p/2) / 10), so the order inside a band is fully preserved. libime's key space treats lue/nue and lve/nve as the same spelling, so the 48 entries that carry both spellings merge — hence 48 fewer than the text listings. Drop it into fcitx5's dictionary directory — no compilation needed.
4. **pinyin_lite_fcitx4.mb**: Precompiled binary dictionary corresponding to the lite version, for fcitx4 and other legacy engines.
5. **dict.txt**: Plain-text frequency listing, ≥2-character phrases only (no single characters), about 525K entries. The frequency column is floating point, computed with the same formula as imewlconverter's libime weights (see below). Suitable for engines that use floating-point frequencies (e.g. fcitx5's libime module).
6. **dict_intrank.txt**: Same entries and same row order as dict.txt, with integer frequencies (1–49383) as produced by the merge pipeline, without interpolation. Suitable for IMEs that use 16-bit integer frequencies.
7. **dict_1m.txt**: Same entries and same row order as dict.txt, with integer frequencies from 1 to 1000000. Suitable for mainstream pinyin IMEs that take frequencies in that range.
8. **merge_pipeline.md**: How the dictionary was built — cleaning, redundancy removal, outlier detection, cross-source calibration and merging of several independent frequency sources.

## Frequency Columns

The three text listings (dict.txt, dict_intrank.txt, dict_1m.txt) hold the same entries in the same row order; only the frequency column differs, so they can be compared line by line.

**dict_intrank.txt** is the base: its frequencies are the integer output of the merge pipeline, sorted from high to low.

**dict.txt** and **dict_1m.txt** interpolate within each band. Every integer frequency n is one band. Within a band, entries are ordered by their median percentile in external dictionaries (ten THUOCL categories plus rime-ice's base/ext/8105); entries found in none of them come last. With position k of m entries in the band, the offset is p = (k + 0.5) / m.

- dict_1m.txt: bands 1–49383 map onto 1–1000000. Band n starts at L(n) = 1 + (n-1)×20 + ⌊(n-1)×12359 / 49382⌋ and covers [L(n), L(n+1)-1], 20 or 21 values wide; entries are spread across it by p, giving values from 4 to 999991. Width depends only on the band value, not on how many entries the band holds.
- dict.txt: frequency is log10((n + p/2) / 10), the same direction as imewlconverter's libime weight formula; n is the band and p/2 is the in-band offset squeezed into (0, 0.5), so both floor and round invert back to the original band.

Interpolation only sets the order inside a band; the ratios between bands stay as they were. Mapping both columns back to integers recovers the original band for all 524,774 entries.

The 1M column has 13039 distinct values: 49383 bands across one million integers leaves 20 or 21 values per band. The largest band (uint16 = 65, 39441 entries) spans 1296–1316. For finer ordering inside a band use dict.txt or pinyin_fcitx5.dict, where all 524,774 weights differ.

## Additional Formats

`converted/` holds dictionaries for other input method engines. They were converted with imewlconverter v3.7.0 from `dict_1m.txt` (integer frequencies from 4 to 999991) or from `dict_intrank.txt`.

Every file was checked entry by entry: after importing it back with its own format, each (word, pinyin) carries the same frequency as in the source; across 524,774 entries the difference count is 0.

- The Sogou Pinyin backup `.bin` is indexed by (word, pinyin), so the 246 duplicate word/pinyin pairs in the source collapse into one entry each; that is a limitation of the format.
- Qingjian TSV, Qingjian qj and Shuishan normalize lue/nue to lve/nve on import, which respells 48 entries. Compared as a multiset of (word, pinyin, frequency) after that normalization, all 524,774 entries match exactly.
- `libimetxt_1m.txt` is not converter output: v3.7.0 writes the raw integer frequency, and fcitx5 would then rank those entries above everything else. The file is generated directly on libime's weight scale, weight = log10(frequency / 10), from -0.9652 to 5.0, all 524,774 values distinct. To install it in fcitx5, compile it with libime's own tool:

```
libime_pinyindict libimetxt_1m.txt sc.dict
```

| File | Input method | Source | Frequency |
| --- | --- | --- | --- |
| rime_1m.txt | Rime | dict_1m.txt | 4–999991 |
| qingjiantsv_1m.tsv | Qingjian TSV | dict_1m.txt | 4–999991 |
| qj_1m.qj | Qingjian qj | dict_1m.txt | 4–999991 |
| ggpy_1m.txt | Google Pinyin | dict_1m.txt | 4–999991 |
| qqpy_1m.txt | QQ Pinyin | dict_1m.txt | 4–999991 |
| bdpy_1m.txt | Baidu Pinyin | dict_1m.txt | 4–999991 |
| sxpy_1m.txt | Sogou Pinyin (mobile) | dict_1m.txt | 4–999991 |
| sspy_1m.txt | Shuishan | dict_1m.txt | 4–999991 |
| libimetxt_1m.txt | fcitx5/libime text | dict_1m.txt | log10(freq/10), -0.9652 to 5.0 |
| sgpybin_uint16.bin | Sogou Pinyin backup | dict_intrank.txt | 1–49383 (16-bit) |

Formats left out carry no frequency column at all (Sogou Pinyin txt, iFlytek, Microsoft Pinyin, Gboard, Windows 10 Microsoft Pinyin, several mobile dictionaries), or encode by shape rather than pinyin (Erbi, Jidian and Wubi variants).

## Usage Instructions
1. Pick the file matching your input method engine. Rime users: place the `.dict.yaml` file in your user directory and redeploy. fcitx5/fcitx4 users: use the precompiled `.dict`/`.mb` file directly, no compilation needed. To use the newer frequencies in fcitx5, compile `converted/libimetxt_1m.txt` with `libime_pinyindict`, or take the format matching your engine from `converted/`. If importing the plain-text listings manually, follow your IME's dictionary import instructions and pick the matching frequency format: dict.txt for floating-point frequencies, dict_intrank.txt for 16-bit integers, dict_1m.txt for integers from 1 to 1000000.

## Contribution Guidelines
Contributions are welcome! If you find any issues or would like to suggest improvements, please open an issue or submit a pull request on this repository. However, note that updates may not be actively maintained by the author.

## License
This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). Feel free to use and modify it as per your needs.

---
For further support or inquiries, feel free to reach out via issues or by contacting me directly at lunzima@lunzima.net.

Happy typing!
