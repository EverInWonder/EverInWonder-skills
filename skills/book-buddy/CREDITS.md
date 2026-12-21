# Credits

Book Buddy 的 `SKILL.md` 借鉴并改编了下面两个开源项目的部分做法。两者都是 MIT 许可，按许可要求在此保留原版权声明和许可全文。

| 来源 | 借用了什么 |
|---|---|
| [DB-Shadow/book-page-tutor](https://github.com/DB-Shadow/book-page-tutor) | 先读档案、只问缺的；截图重叠、截断、看不清和重复页的处理；每点一句记忆钩子（不能复述解释）；往回串联与反复手法；章末小结；书和读者分开、不编例子、不夸大；按需章节笔记和复述；“失败的样子”清单 |
| [ozrwayne/claude-english-immersion](https://github.com/ozrwayne/claude-english-immersion) | “讲用法不讲定义”，只挑一个最近的近义词做对比；改句子只抓关键、不逐句唠叨；错误模式标签（kebab-case）；按周看反复出现的错误并给一个具体小目标 |

以上内容都是用中文重写并按 Book Buddy 的场景改过的，不是原文复制。

---

## book-page-tutor

MIT License

Copyright (c) 2026 DB-Shadow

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

---

## claude-english-immersion

MIT License

Copyright (c) 2026 Roland Wayne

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

## Dictionary data in the reading page (reader/dict.json)

- **ECDICT** by Linwei (skywind3000), MIT License — https://github.com/skywind3000/ECDICT. Chinese senses, Oxford 3000 / Collins tags, word forms. A subset (about 58,000 common words) is built by `tools/build-dict.py`.
- **WordNet 3.0**, Princeton University, WordNet License (free use with this notice) — https://wordnet.princeton.edu/. English senses, as included in ECDICT. "WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved."
