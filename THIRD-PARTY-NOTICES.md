# 第三方数据来源与许可

## 词库一：六级高频词汇（860 词）

`words.js` 中 `cet6_hf_words_860` 的单词、音标、词性、中文释义来自：

- 来源：**《大学英语六级-高频词汇.pdf》**（用户提供的本地资料）
- 使用方式：按 PDF 的 1–860 编号逐条提取，转换为本项目的 `words` 字段；
  多词性释义拆成 `defs`，页码、页眉与词典里的变形备注等噪音已清理

## 词库二：六级高频词组（663 条）

`words.js` 中 `cet6_hf_phrases_663` 的英文词组、中文释义、英文近义说明来自：

- 来源：**《大学英语六级-高频词组.pdf》**（用户提供的本地资料）
- 使用方式：按 PDF 的 1–663 编号逐条提取；英文部分与中文释义分开，
  `(=…)` 或长英文括号内容转成 `note`（近义 / 说明）

> ⚠️ 两本词库的内容版权归原权利人所有。本仓库仅将转换结果用于**个人学习**，
> 请勿商用、售卖或再次公开分发 `words.js` 中的词库内容。

## 历史数据：ECDICT

`assets/data/ecdict.csv` 是上一版词库（六级真题核心词 1228 词）补音标时用的开源词典，
当前两本词库不再读取它；文件与许可证一并保留在此，供历史构建脚本复现。

- 项目地址：<https://github.com/skywind3000/ECDICT>
- 许可证：MIT License

---

## MIT License（ECDICT）

Copyright (c) 2025 Linwei

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
