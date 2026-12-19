# PrettyTable 简体中文使用指南

[English](README.md) · [许可证](LICENSE)

PrettyTable 可以把 Python 数据排成终端表格，也能导出 CSV、HTML 和 JSON。

本仓库修复了删除排序列后打印和导出报错的问题。假设商品按「序号」排序，你可以选择隐藏或删除这一列。

- **隐藏序号，保留排序**。用 `table.get_string(fields=["商品", "库存"])` 只显示商品名和库存。
- **删除序号，恢复录入顺序**。用 `table.del_column("序号")` 删除当前排序列后，
  `table.sortby` 会自动重置为 `None`。删除其他列时，原有排序仍然有效。

## 安装包含修复的版本

需要 Python 3.11 或更高版本、pip 和 Git。`pip install prettytable` 从 PyPI 安装上游发布版。
下面的命令从本仓库安装含修复的提交 `819fc1b`。两个版本都用 `prettytable` 作为导入名。

在空文件夹中打开 Windows PowerShell，运行以下命令。直接调用虚拟环境中的 Python 即可，无需激活环境。

```powershell
python -m venv .venv
git clone https://github.com/mi123567da/prettytable.git
git -C prettytable checkout --detach 819fc1b4e1edae5a84346355a6dfc093c7686536
.\.venv\Scripts\python.exe -X utf8 -m pip install ./prettytable
```

请留在当前文件夹，后面的脚本和 `.venv` 放在一起。在 macOS 或 Linux 上，
用 `python3` 创建虚拟环境，把后续命令中的 `.\.venv\Scripts\python.exe` 换成 `.venv/bin/python`。

## 用中文列名排序和导出

把下面的代码保存为同一文件夹中的 `库存表.py`，编码选 UTF-8。

```python
from prettytable import PrettyTable

table = PrettyTable(["商品", "序号", "库存"], sortby="序号")
table.add_rows([["红茶", 3, 18], ["茉莉花茶", 1, 12], ["绿茶 A", 2, 6]])
table.align["商品"] = "l"
table.align["库存"] = "r"
table.min_width["商品"] = 10

print("按序号显示（隐藏序号列）")
print(table.get_string(fields=["商品", "库存"]))

table.del_column("序号")
print("删除序号列后")
print(table)

table.sortby = "库存"
print("按库存导出 CSV")
print(table.get_csv_string(lineterminator="\n"), end="")
```

在原来的终端运行脚本。

```powershell
.\.venv\Scripts\python.exe -X utf8 ".\库存表.py"
```

第一次显示时，序号为 1 的茉莉花茶排在最前。删除序号列后，最先录入的红茶排在最前。
导出时改按库存升序排列，库存最少的绿茶 A 排在第一行。

```text
按序号显示（隐藏序号列）
+------------+------+
| 商品       | 库存 |
+------------+------+
| 茉莉花茶   |   12 |
| 绿茶 A     |    6 |
| 红茶       |   18 |
+------------+------+
删除序号列后
+------------+------+
| 商品       | 库存 |
+------------+------+
| 红茶       |   18 |
| 茉莉花茶   |   12 |
| 绿茶 A     |    6 |
+------------+------+
按库存导出 CSV
商品,库存
绿茶 A,6
茉莉花茶,12
红茶,18
```

### 调整中文列宽

`min_width["商品"] = 10` 设置的是内容区的最小显示宽度。常见等宽终端里，
一个汉字占两格，英文字母和半角空格各占一格。「茉莉花茶」占八格，「绿茶 A」占六格。
`align` 的 `"l"` 表示左对齐，`"r"` 表示右对齐。

### 保存 CSV 文件

把下面两行追加到脚本末尾再运行。脚本会在当前目录创建或覆盖 `库存.csv`。
`utf-8-sig` 方便 Excel 识别中文，`newline=""` 可以避免 Windows 上出现多余的空行。

```python
with open("库存.csv", "w", encoding="utf-8-sig", newline="") as file:
    file.write(table.get_csv_string())
```

## 常见问题

- **找不到 `git` 或 `python`**。确认已安装 Git 和 Python，重新打开终端后再运行安装命令。
- **提示 `ModuleNotFoundError` 或删除后仍报 `'序号' is not in list`**。请用上面的虚拟环境运行脚本。
  如果已有其他版本的 PrettyTable，在新的空文件夹里按安装步骤重试。
- **提示 `Invalid field name`**。列名必须与表头完全一致。删除「序号」后，不能再指定 `sortby="序号"`。
- **中文乱码或边框错位**。确认脚本保存为 UTF-8，运行时保留 `-X utf8`。
  如果文字正常但边框错位，请换用支持中文的等宽字体，并确认终端足够宽。
- **删除最后一列时报错**。有数据的表删到零列后，打印文本可能触发 `max()` 空序列错误。
  要同时清空表头和数据，请用 `table.clear()`。
