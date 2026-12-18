# Faster EPUB (and PDF --compress) builds: what the literature says

Research for RayoMD's EPUB optimisation phase, 2026-12-17: literature in English, Chinese,
Japanese, Korean, Polish, Russian, German and Indonesian (194 works opened, 29 read in full). The
searchers' candidate lists and reading notes are not archived; the sources below are the ones the
findings rest on. What came of it: rayomd commit `6438374` (parallel EPUB entries, bit-exact
encoder steps, the XML check at `-O2`).

## 1. Answer

Confidence: moderate. The literature gives mechanisms and conditions, rarely numbers measured on
1-200 KB markup entries on current x86-64; every gain below is to be measured on RayoMD itself.

Where the time goes now (RayoMD's own `perf` profiles of warm EPUB builds, commit 4f4dee0, one Zen 2
core): deflate is 42 % of README.md (`ZlibCompress` 31.8 %, `EmitTokens` 6.4 %, `BuildLengths` 2.2 %,
`EmitBlock` 1.5 %), about 70 % of tester-noimg.md (19 formula SVGs: `ZlibCompress` 46.5 %, `EmitTokens`
10.3 %, `BuildLengths` 5.5 %, `EmitBlock` 3.9 %, `CanonicalCodes` 2.4 %, sorting 2.5 %) and 47 % of
essay.md, where SHA-256 (already SHA-NI) takes 6.3 %. The largest deflated entry holds 55-83 % of the
deflate input of five of six benchmark documents and 13 % of tester-noimg.md's.

Ranked techniques (gain as the literature measured it, under its conditions; cost; risk):

1. **Bit-exact work in the encoder's emit stage and candidate checks** (no output change).
   - Writing bits (compressing) and reading them (decompressing) were 20-30 % of a fast LZ77 coder's
     running time; a 64-bit buffer written whole, six 10-bit literals packed into one 64-bit write,
     and branch-free tables for the reference codes were the fastest variants [R1]. RayoMD already writes a
     64-bit buffer; what remains is fewer flushes (several literals a flush) and one table entry for
     a length symbol with its extra bits. Cost: small. Risk: none for the bytes (checkable).
   - Testing the byte at the current best length before comparing a candidate made a hash-chain
     search 2.2-2.9 times as fast with identical output [R2] (a student implementation with a slow
     baseline; the test is zlib's `scan_end`). RayoMD compares at most three candidates a position,
     so the gain is bounded by that share of `ZlibCompress`.
   - Code lengths: the two-queue construction over sorted weights is O(n) after the sort, and an
     in-place O(n) variant exists [R3]; over-long trees (past 15 bits) occurred in 2.5 % of zlib's
     blocks of `xml` and none of `cp.html`, against 35.5 % over Silesia and Canterbury [R4], so the
     length-limit repair is a cold path on markup. The cost left is the sort and the per-stream setup
     of three codes, which matter for formula SVGs of 1-11 KB.
2. **Independent entries compressed in parallel, written in fixed order** (no output change).
   - Splitting one small stream costs ratio: an 8 KB stream cut into separately compressed parts grew
     from 43.1 % to 55.5 % of its input [R5]. Independent DEFLATE segments of 1 MB cost +0.014 to
     +1.42 % in size and cut compression time by 30-71 % [R6]; block-parallel DEFLATE with a carried
     dictionary is deterministic in the thread count [R7]. So parallelise across ZIP entries, never
     inside one small entry.
   - Fixed costs: creating a thread took a median 13.3 µs and waking one 5.0 µs [R8]; BLAKE3's
     authors report threading overhead as high below 128 KiB of input [R9]. Small entries must be
     batched per task or overlapped with the chapter writing.
   - Expected effect here [INFERENCE from the entry sizes above]: up to the largest entry's share,
     that is about 1.2-1.8 times on the deflate of single-chapter documents and more for formula- or
     chapter-rich ones; nothing for a one-entry EPUB. Cost: medium (threads in the engine; the image
     encoder already keeps a pool). Risk: memory (each thread keeps its own ~600 KB of tables).
3. **SIMD classification for the escaper and the XML check** (no output change).
   - One 16-entry nibble-table lookup per 16 bytes finds the stop bytes `< & \r \0` because their low
     nibbles differ; with a 64-bit mask per 64 bytes this was 16-28 times as fast as
     `find_first_of` and 3-4 times WebKit's and Blink's scanners, on ARM [R10]. UTF-8 validation by
     nibble tables takes 0.21 instructions a byte on ASCII and 0.97 otherwise (AVX2) [R11]. An SSE4.2
     scan for `<` halved an XML pre-scan (51 to 25 ms on 32 MB) [R12]; SIMD UTF-8 decoding gained
     already at strings a few vector registers long [R13].
   - Caveat: the libxml2 SIMD work reports no gain for documents of short text runs between tags
     (as the English searcher's notes cite it), which XHTML chapters are; and SIMD code built at -Os lost so much
     that a study dropped those builds [R14]. RayoMD's scans are SSE2 at 16 bytes a step; the escaper
     and checker are 4-8 % of a build. Cost: small to medium (AVX2 dispatch as in `word_bounds.cpp`).
4. **Digest**: keep SHA-256 with SHA-NI. SHA-NI was 4-5 times as fast as 64-bit software SHA-256 on
   AMD Zen [R15]; BLAKE3's "12 times SHA-256" was measured on a CPU without SHA extensions [R9];
   multi-buffer SIMD hashing pays only across several messages (8-way AVX2 SM3: 3.48-3.81 times)
   [R16], and an EPUB hashes one source. A cheaper non-cryptographic digest would change every
   identifier for at most the 6.3 % essay.md spends [INFERENCE]; not recommended now.
5. **Not recommended for speed**:
   - Lazy matching saves about one percentage point of output (about 3 % relative) on text [R17] and
     costs search time; the cheapest variant measured (zstd's "lazy1.5") still only recovered
     13.5-17.5 % of lazy matching's own cost [R18]. A ratio option, not a speed change; it changes
     PDF --compress bytes.
   - Deeper match structures: two-level hash chains were 1.3-1.8 times as fast as gzip -9 on text but
     slower (0.85 times) on a 21 KB file [R19].
   - Searching block boundaries: dynamic programming over cut points saved 0.30 % on HTML at about 145
     times the time (estimated costs, student paper) [R20]; sub-block splitting gained about 0.6 %
     at 16 KB blocks [R21]. Keep one exact-cost choice per 64 KB block.
   - SVG path encoding: no measurement of relative against absolute coordinates under deflate was
     found; WOFF2's point coding gain is mixed with Brotli and its predictor found the entropy coder
     already captured what prediction would [R22]. Measure before changing formula SVGs.

## 2. Evidence

| Ref | Work | Lang | Type | Year | Finding (conditions) | Strength |
|---|---|---|---|---|---|---|
| R1 | Lenhardt, Alakuijala: Gipfeli | en | conf. (DCC) | 2012 | writing/reading bits 20-30 % of running time; 64-bit buffer written whole; six literals a 64-bit write; static tables instead of branches for references; unaligned stores beat memcpy for short copies (Xeon W3690, one core, Calgary/Canterbury, 1 GB Wikipedia) | moderate: one machine, not DEFLATE |
| R2 | Huang, Jiang: 改进的LZ77数据压缩算法 (Improved LZ77 compression algorithms) | zh | journal (Hans OA) | 2014 | byte-at-best-length pre-check: 2.2-2.9× faster search, identical output (4 text files 35 KB-4.4 MB, hardware unstated) | weak: student code, slow baseline |
| R3 | Moffat: Huffman Coding | en | journal (ACM CSUR) | 2019 | two-queue O(n) after sorting; in-place O(n); length-limited loss small in all but extreme cases | strong (survey) |
| R4 | Zhang et al.: 基于上下文模型的超长哈夫曼码校正算法 (over-long Huffman code correction) | zh | journal | 2023 | over-long trees in 35.5 % of zlib blocks (Silesia+Canterbury), xml 2.5 %, cp.html 0 % | moderate: hardware motivation, counts only |
| R5 | Mizushima et al. (Hitachi): ストレージシステムにおける高性能可逆データ圧縮方式の開発 | ja | conference | 2016 | 8 KB E.coli: whole 43.1 %, parts compressed separately 55.5 %, shared dictionary 50.4 % | weak-moderate: one 8 KB DNA sample |
| R6 | Kim: 압축 해제 호환성 있는 병렬 처리 Deflate 알고리즘 제안 (decoding-compatible parallel Deflate) | ko | journal (KCI) | 2023 | 1 MB segments: size +0.014-1.42 %, time −30-71 % (C# zlib port, i5-8400, 10 threads) | moderate: MB segments only |
| R7 | Gowda: pigzpp | en | preprint | 2026 | deterministic block-parallel DEFLATE with 32 KiB dictionary priming; ZIP write 12-28× Python zipfile (Xeon W-2235, WSL2) | weak-moderate: one machine, preprint |
| R8 | Qin et al.: Arachne | en | conf. (OSDI) | 2018 | median thread creation 13.3 µs, cross-core notify 5.0 µs (Xeon D-1548, Linux 4.4) | strong for the numbers |
| R9 | O'Connor et al.: BLAKE3 specification | en | report | 2021 | 12× SHA-256 single-thread on Cascade Lake (no SHA-NI); threading overhead high below 128 KiB | moderate: designers' numbers |
| R10 | Lemire: Scanning HTML at Tens of GB/s on ARM | en | preprint | 2025 | nibble-table stop-byte classification + 64-bit mask: 16-28× find_first_of, 3-4× WebKit/Blink (Graviton 4, Apple M2) | moderate: ARM only |
| R11 | Keiser, Lemire: Validating UTF-8 in less than one instruction per byte | en | journal (SPE) | 2021 | 0.21/0.97 instr/byte, 12-24 GiB/s AVX2 (Skylake, Zen 2); branchy code wins below ~30 KB of repeated input | strong |
| R12 | Fang et al.: 一种混合并行XML解析方法 (hybrid parallel XML parsing) | zh | journal (软件学报) | 2013 | SSE4.2 `<` scan 51 → 25 ms on 32 MB; threads pay from 32 KB blocks (Xeon X7560) | moderate |
| R13 | Inoue et al.: SIMD命令を用いるUTF-8文字列デコード処理の高速化 | ja | journal (IPSJ) | 2008 | table-driven SIMD UTF-8 decoding 2-10× on text, gains at a few register lengths (PowerPC VMX) | moderate: old ISA |
| R14 | Golchevsky, Ushakov (ru) | ru | journal | 2023 | -Os SIMD builds dropped as too slow (Kuznyechik, GCC 4.9/ICL) | weak: qualitative |
| R15 | Faz-Hernández et al.: SoK cryptographic instruction sets | en | conf. (APKC) | 2018 | SHA-NI 4-5× 64-bit software SHA-256 (AMD Zen); 2-4 message pipelining −18-21 % | moderate: abstract + slides |
| R16 | Chen, Fu, Wang: 基于SM3并行实现的SM2-KDF快速实现算法 | zh | journal (密码学报) | 2023 | 8-way AVX2 SM3 3.48-3.81× only across 8 messages (Ryzen 5 3600, i5-7200U) | moderate |
| R17 | Horspool: The effect of non-greedy parsing in Ziv-Lempel methods | en | conf. (DCC) | 1995 | gzip-style lazy ≈ 1 point smaller than greedy LZSS on text (foundational, small corpus) | weak-moderate |
| R18 | Wei et al.: Zstandard中LZ77压缩算法的高效匹配策略设计与实现 | zh | journal (计算机研究与发展) | 2026 | lazy1.5 +13.5-17.5 % throughput at ±0.4 % ratio; with candidate pruning +34.5-71.2 % at 94.2-99.8 % ratio (zstd -12, Kunpeng 920, Silesia files of 10-51 MB) | moderate: ARM, large files |
| R19 | Sadakane, Imai: Improving the speed of LZ77 compression by hashing and suffix sorting | en (ja venue) | journal (IEICE) | 2000 | 1.3-1.8× gzip -9 on text, 0.85× on a 21 KB file (SPARCstation 5) | moderate |
| R20 | Frinardi: dynamic programming over deflate blocks | id | student paper | 2026 | −0.30 % on HTML, −0.94 % overall, 145× time (estimated costs) | weak |
| R21 | Rybak et al.: deflate block splitting by cross-entropy | pl | journal (PAK) | 2014 | 1 KB sub-blocks −6.7 % vs one table on 501 KB mixed text (Huffman only); 16 KB −5.9 % | moderate: no LZ77 |
| R22 | W3C: WOFF 2.0 Evaluation Report | en | report | 2016 | per-table Flate reset slightly smaller than one stream; point prediction gained nothing over the entropy coder | moderate |

Retractions: OpenAlex `is_retracted` false and no Crossref `updated-by` notice for R1, R2, R3, R12,
R17 and Keiser-Lemire (R11), Harnik 2014; the English searcher's OpenAlex checks also cover R15. R18's
DOI is in neither OpenAlex nor Crossref yet (404, 2026-12-17); it was read on the journal's site.
Crossref's `filter=updates:` query was rate-limited (HTTP 429) for all.

## 3. Disagreements and gaps

- Ratio cost of splitting: R5 (8 KB, +12.4 points) and R6 (1 MB, ≤ 1.42 %) disagree only in scale:
  the loss falls with segment size. No one measured 16-256 KB markup segments.
- Rybak et al. 2012 (Polish literature): the English abstract and the paper's table disagree
  on which length-limiting method compresses better; the table (histogram flattening 2.2-3.9 %
  smaller at a 12-bit limit) is taken. At DEFLATE's 15-bit limit on markup the case is rare (R4).
- SIMD gains: R10 and R11 measure large inputs; R11 itself shows branchy code winning on small
  repeated inputs, and the libxml2 note says short text runs gain little. The gain on RayoMD's
  XHTML, with tags every few dozen bytes, is untested.
- Untested anywhere: deflate per-stream fixed costs on 1-10 KB streams on x86-64; relative versus
  absolute SVG path coordinates under deflate; thread pools for many small compression tasks.

## 4. Coverage

Languages: en, zh, ja, ko, pl, ru, de, id (OpenAlex `group_by=language` showed Chinese, Korean,
Russian, Japanese, German, Indonesian communities; Portuguese and Spanish for parallel compression
and SHA-256 were not searched separately); native terms were checked by OpenAlex title hits.
Sources: OpenAlex (search blocked by HTTP 429, daily budget, from 18:57 UTC; single-work GETs used
after), arXiv, Crossref (intermittent 429), CORE (PDFs behind Cloudflare), OpenAIRE Graph v2,
OpenCitations COCI, CQVIP 维普 (1,726 records), Google Patents (503 after 12 queries), J-STAGE,
CiNii Research, KoreaScience, RISS (bot wall), Jxiv (shut down), IEICE (405), Biblioteka Nauki,
CyberLeninka, DNB SRU/catalogue, web_search with `site:` per national venue. Per-source queries and
hit counts were kept with the working notes, not archived. Date: 2026-12-17.

## 5. References

- R1 R. Lenhardt, J. Alakuijala. Gipfeli – High Speed Compression Algorithm. DCC 2012. 10.1109/DCC.2012.19
- R2 黄健骏, 姜正禄. 改进的LZ77数据压缩算法 (Improved LZ77 data compression algorithms). 软件工程与应用 3:50-56, 2014. 10.12677/sea.2014.33007
- R3 A. Moffat. Huffman Coding. ACM Computing Surveys 52(4), 2019. 10.1145/3342555
- R4 张永兴, 吴睿振, 贾晓龙, 陈静静, 孙华锦. 基于上下文模型的超长哈夫曼码校正算法 (A context-model correction algorithm for over-long Huffman codes). 计算机技术与发展 33(2):92-98, 2023. 10.3969/j.issn.1673-629X.2023.02.014
- R5 水島永雅, 新井政弘, 小関英通, 河村篤志. ストレージシステムにおける高性能可逆データ圧縮方式の開発 (A high-performance lossless compression method for storage systems). IPSJ 78th National Convention 1A-03, 2016. https://ipsj.ixsq.nii.ac.jp/records/161487
- R6 김정훈. 비 압축 블록으로 구성된 제어 헤더 삽입을 통한 압축 해제 호환성 있는 병렬 처리 Deflate 알고리즘 제안 (A decoding-compatible parallel Deflate algorithm with a control header of stored blocks). KIPS Trans. Softw. and Data Eng. 12(5):207-216, 2023. 10.3745/KTSDE.2023.12.5.207
- R7 T. Gowda. pigzpp: Fast, Parallel, Portable Compression for the Whole Stack. arXiv:2608.24153, 2026.
- R8 H. Qin, Q. Li, J. Speiser, P. Kraft, J. Ousterhout. Arachne: Core-Aware Thread Management. OSDI 2018. https://www.usenix.org/conference/osdi18/presentation/qin
- R9 J. O'Connor, J.-P. Aumasson, S. Neves, Z. Wilcox-O'Hearn. BLAKE3: one function, fast everywhere. Specification, 2021. https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf
- R10 D. Lemire. Scanning HTML at Tens of Gigabytes per Second on ARM Processors. arXiv:2503.01662, 2025.
- R11 J. Keiser, D. Lemire. Validating UTF-8 In Less Than One Instruction Per Byte. Software: Practice and Experience 51(5), 2021. 10.1002/spe.2920
- R12 方跃坚, 余枝强, 翟磊, 吴中海. 一种混合并行XML解析方法 (A hybrid parallel XML parsing method). 软件学报 24(6):1196-1206, 2013. 10.3724/SP.J.1001.2013.04281
- R13 井上拓, 小松秀昭, 中谷登志男. SIMD命令を用いるUTF-8文字列デコード処理の高速化 (Accelerating UTF-8 decoding with SIMD instructions). IPSJ Trans. Programming 1(2):1-8, 2008. https://ipsj.ixsq.nii.ac.jp/records/16433
- R14 Ю. В. Гольчевский, Д. А. Ушаков (Yu. V. Golchevsky, D. A. Ushakov). Ускорение криптографических вычислений путем низкоуровневой оптимизации базовых блоков (Speeding up cryptographic computation by low-level optimisation of basic blocks). Вестник Сыктывкарского университета, Сер. 1, 2023. https://cyberleninka.ru/article/n/uskorenie-kriptograficheskih-vychisleniy-putem-nizkourovnevoy-optimizatsii-bazovyh-blokov
- R15 A. Faz-Hernández, J. López, A. K. D. S. de Oliveira. SoK: A Performance Evaluation of Cryptographic Instruction Sets on Modern Architectures. APKC 2018. 10.1145/3197507.3197511
- R16 陈学雷, 付勇, 王美琴 (Chen, Fu, Wang). 基于SM3并行实现的SM2-KDF快速实现算法 (Fast SM2-KDF based on a parallel SM3 implementation). 密码学报 10(4):813-822, 2023. 10.13868/j.cnki.jcr.000630
- R17 R. N. Horspool. The Effect of Non-Greedy Parsing in Ziv-Lempel Compression Methods. DCC 1995. 10.1109/DCC.1995.515520
- R18 韦芳宇, 陈天韵, 周洋, 谢雨来, 王芳. Zstandard中LZ77压缩算法的高效匹配策略设计与实现 (Efficient matching strategies for LZ77 in Zstandard). 计算机研究与发展 63(3):597-614, 2026. 10.7544/issn1000-1239.202550480
- R19 K. Sadakane, H. Imai. Improving the Speed of LZ77 Compression by Hashing and Suffix Sorting. IEICE Trans. Fundamentals E83-A(12):2689-2698, 2000. https://repository.dl.itc.u-tokyo.ac.jp/record/48962
- R20 R. Y. Frinardi. Optimisasi Pemilihan Mode Blok DEFLATE dengan Dynamic Programming Pada Kompresi File Teks (Optimising DEFLATE block-type selection with dynamic programming). ITB course paper IF2211, 2026. https://informatika.stei.itb.ac.id/~rinaldi.munir/Stmik/2025-2026/Makalah2026/13524080_Renuno%20Yuqa%20Frinardi_Makalah%20StiMa%201.pdf
- R21 K. Rybak, E. Jamro, M. Wielgosz, K. Wiatr. Optymalizacja kompresji Huffmana pod kątem podziału na bloki (Optimisation of Huffman compression for block splitting). Pomiary Automatyka Kontrola 60(7):519-521, 2014. https://bibliotekanauki.pl/articles/154957
- R22 C. Lilley (ed.). WOFF 2.0 Evaluation Report. W3C Working Group Note, 2016. https://www.w3.org/TR/2016/NOTE-WOFF20ER-20160315/
