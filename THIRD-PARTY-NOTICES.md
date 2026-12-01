# 第三方数据来源与许可

本项目是个人学习用的六级背单词页面。`words.js` 是词库，`extra.js` 是卡片扩展数据；
两者内容版权归各自原权利人，**请勿商用、售卖或再次公开分发其中的词库 / 例句内容**。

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

## 卡片扩展数据：extra.js

`extra.js` 由 `assets/build_extra.py` 生成，按词条 id 索引，包含英英释义、同近义、
反义、同根、形近、变形、双语例句、搭配、真题例句、考试标签等。数据来源如下。

### 1. ECDICT（MIT License）

- 用于：英英释义、变形（过去式 / 复数等）、形近词候选、同根词候选、考试标签、词频
- 项目地址：<https://github.com/skywind3000/ECDICT>
- 许可证：MIT License（全文见文末）

### 2. Datamuse / WordNet

- 用于：同近义、反义（`assets/fetch_datamuse.py` 先缓存到本地，再写进 `extra.js`）
- Datamuse API：<https://www.datamuse.com/api/>，免费查询接口，数据主要来自 WordNet
- WordNet 3.0：<https://wordnet.princeton.edu/>，Princeton University 的
  WordNet License（允许自由使用、复制、修改和分发，需保留版权声明）

### 3. Tatoeba（CC BY 2.0 FR）

- 用于：双语例句的英文原句 + 中文译文
- 项目地址：<https://tatoeba.org/>，下载页：<https://tatoeba.org/en/downloads>
- 许可证：**Creative Commons Attribution 2.0 France (CC BY 2.0 FR)**
  <https://creativecommons.org/licenses/by/2.0/fr/>
- 使用方式：从 Tatoeba 的英文 / 中文句子导出与英中句对链接中按整词匹配，
  只保留带中文译文、长度适中、标点干净的句子；繁体中文用 OpenCC 转成简体
- 例句版权归 Tatoeba 及其贡献者所有，使用需署名。本项目在设置页底部与本文档署名。

### 4. 六级词卡（用户提供的本地资料）

- 用于：部分词的例句、同近义、常考短语、同根词、真题例句
- 位置：`assets/data/cet6_core/*.zip`（不参与线上运行，只用于生成 `extra.js`）
- 来源：用户提供的本地六级词卡数据；版权归原权利人，仅用于个人学习
- 真题例句仅保留短句片段与年份 / 题型出处，供学习参考

## 生成脚本说明

`assets/` 下的脚本与原始数据（`ecdict.csv`、`tatoeba/`、`cet6_core/` 等）已被
`.gitignore` 忽略，不会进入线上页面；线上只需要 `words.js`、`extra.js`、`app.js`、
`style.css`、`index.html` 五个文件。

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

## WordNet License

WordNet Release 3.0 — This software and database is being provided to you, the
Licensee, by Princeton University under the following license. By obtaining,
using and/or copying this software and database, you agree that you have read,
understood, and will comply with these terms and conditions.

Permission to use, copy, modify and distribute this software and database and
its documentation for any purpose and without fee or royalty is hereby granted,
provided that you agree to comply with the following copyright notice and
statements, including the disclaimer, and that the same appear on ALL copies of
the software, database and documentation, including modifications that you make
for internal use or for distribution.

WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved.

THIS SOFTWARE AND DATABASE IS PROVIDED "AS IS" AND PRINCETON UNIVERSITY MAKES
NO REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED. BY WAY OF EXAMPLE, BUT
NOT LIMITATION, PRINCETON UNIVERSITY MAKES NO REPRESENTATIONS OR WARRANTIES OF
MERCHANTABILITY OR FITNESS FOR ANY PARTICULAR PURPOSE OR THAT THE USE OF THE
SOFTWARE, DATABASE OR DOCUMENTATION WILL NOT INFRINGE ANY THIRD PARTY PATENTS,
COPYRIGHTS, TRADEMARKS OR OTHER RIGHTS.

The name of Princeton University or Princeton may not be used in advertising or
publicity pertaining to distribution of the software and/or database. Title to
copyright in this software, database and any associated documentation shall at
all times remain with Princeton University and LICENSEE agrees to preserve same.
