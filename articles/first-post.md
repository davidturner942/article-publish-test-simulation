# 用 Markdown 记录一次实验

一份实验记录，隔一周再读，还能让人照着做一遍吗？我习惯在动手之前先写下三个问题。

## 这次想验证什么？

把目标写成一句可以检查的话。例如，把一篇本地 Markdown 文章放到 GitHub，看看中文标题、列表和代码能否正常显示。

## 具体做了什么？

1. 用 UTF-8 保存原稿，保留标题和段落之间的空行。
2. 将原稿提交到仓库，在浏览器里打开文章。
3. 从仓库读回文件，逐字节比较原稿和线上版本。

用 Python 检查两份文件是否完全相同，只需要几行代码。

```python
from pathlib import Path

original = Path("original.md").read_bytes()
downloaded = Path("downloaded.md").read_bytes()
print("内容一致" if original == downloaded else "内容有差异")
```

## 下次要留意什么？

网页上看起来相同的两段文字，换行符也可能不同。遇到差异时，可以先检查编码和换行符，再回头看正文。
