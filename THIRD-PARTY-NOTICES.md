# 第三方数据来源与许可

## 词库：六级真题核心词汇（1228 词）

`words.js` 的单词、音标、中文释义与词性、真题例句、同根词、助记词条来自：

- 词书：**《六级真题核心词》**（有道考神团队，收录于有道词典背单词）
- 说明：整合六级大纲词汇与历届六级真题词汇，按真题词频筛掉简单词后的核心词表
- 使用方式：取词书 1228 个词条，转换为本项目字段；固定种子打乱顺序；
  形近词在词库内部按编辑距离重新计算

> ⚠️ 该词书内容版权归原权利人所有。本仓库仅将转换结果用于**个人学习**，
> 请勿商用、售卖或再次公开分发 `words.js` 中的词书内容。

## 音标补全：ECDICT

词书中 8 个新词没有音标，另用开源词典 ECDICT 补全：

- 项目地址：<https://github.com/skywind3000/ECDICT>
- 许可证：MIT License
- 使用方式：只读取这些词的 `phonetic` 字段，做 IPA 符号归一化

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
