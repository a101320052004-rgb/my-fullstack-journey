---
title: W03 Python 函式與模組問答複習筆記
chapter: 01
week: W03
tags: [Python, 函式, 模組, 檔案IO, JSON, 複習筆記]
---

# W03 Python 函式與模組問答複習筆記

整理本週提問過的函式、作用域、模組、檔案、路徑和 JSON 概念。複習時可以先遮住答案，再自己說明程式每一步。

## 1. 函式定義、呼叫、參數與引數

```python
def greet(name):
    return f"你好，{name}"

msg = greet("小明")
print(msg)
```

- `def` 定義函式；`greet` 是函式名稱。
- `name` 是**參數**：函式定義裡負責接收資料的名稱。
- `"小明"` 是**引數**：呼叫函式時實際傳入的值。
- `greet("小明")` 是**呼叫函式**，也就是請 Python 執行函式內容。
- `return` 把結果交回呼叫處；`print()` 把內容顯示出來。
- `msg = ...` 把回傳的字串存進變數 `msg`。

也可以直接印出回傳值：

```python
print(greet("小明"))
```

### 偶數判斷範例

```python
def is_even(n):
    return n % 2 == 0
```

`%` 求餘數，`==` 比較是否相等。偶數除以 2 餘數為 0，所以函式會回傳布林值 `True` 或 `False`。

## 2. `*args` 與 `**kwargs`

```python
def order(*toppings, **options):
    print(toppings)
    print(options)

order("起司", "蘑菇", size="大", extra=True)
```

- 定義函式時，`*toppings` 收集額外的位置引數，結果是 tuple：`("起司", "蘑菇")`。
- `**options` 收集額外的關鍵字引數，結果是 dict：`{"size": "大", "extra": True}`。
- `toppings` 和 `options` 只是變數名稱；`args`、`kwargs` 是常見慣例名稱。

## 3. LEGB 與 `global` / `nonlocal`

Python 找名稱時會依序找：

1. **L — Local**：目前函式內。
2. **E — Enclosing**：包住目前函式的外層函式。
3. **G — Global**：目前模組最外層。
4. **B — Built-in**：Python 內建名稱，如 `print`、`len`。

```python
x = "global"

def outer():
    x = "outer"
    def inner():
        print(x)
    inner()

outer()  # outer
```

`inner()` 裡沒有自己的 `x`，所以往外找到 `outer()` 裡的 `x`，印出 `"outer"`。

```python
count = 0

def incr():
    global count
    count += 1
```

`global count` 表示函式內要使用並重新指定模組最外層的 `count`。呼叫 `incr()` 一次後，`count` 從 0 變 1。若要重新指定外層函式的變數，使用 `nonlocal`。

## 4. `lambda`、`sort`、`map`、`filter`、`reduce`

### Lambda 與排序

```python
nums = [(1, 2), (3, 1), (2, 5)]
nums.sort(key=lambda t: t[1])
```

- `lambda t: t[1]` 建立簡短函式：收到 `t`，回傳索引 `1` 的項目。
- `t` 是參數名稱；它會收到 `sort()` 提供的清單元素。這裡元素都是 tuple，所以 `t[1]` 取 tuple 第二個值。
- `key=` 指定排序比較依據；結果按照第二個值 `1、2、5` 由小到大排序。
- `sort()` 會直接改變原清單。

等價的一般函式：

```python
def second_value(t):
    return t[1]

nums.sort(key=second_value)
```

### 高階函式

```python
nums = [1, 2, 3, 4, 5]

list(map(lambda x: x * x, nums))
list(filter(lambda x: x % 2 == 0, nums))
```

- `map()` 對每個元素套用函式，例子產生平方結果。
- `filter()` 只留下條件函式回傳真值的元素，例子留下偶數。
- `list(...)` 把結果收集成清單。

```python
from functools import reduce
reduce(lambda a, b: a + b, nums)
```

`reduce()` 逐步把元素累計成單一結果，這裡相加得到 15。簡單轉換和篩選很多時候用列表推導式較容易讀：

```python
[x * x for x in nums]
[x for x in nums if x % 2 == 0]
```

## 5. Docstring（文件字串）

```python
def divide(a, b):
    """兩數相除。"""
    return a / b
```

函式第一個字串敘述是 docstring，用來說明用途；可用 `divide.__doc__` 或 `help(divide)` 查看。Docstring 是說明，不會自動驗證參數或回傳型別。`return` 才是執行除法並交回結果。

## 6. 模組與匯入

模組通常是一個 `.py` 檔案。例如 `math_utils.py`：

```python
PI = 3.14159

def add(a, b):
    return a + b
```

其他檔案可以用不同方式匯入：

```python
import math_utils
math_utils.add(1, 2)

import math_utils as mu
mu.PI

from math_utils import add
add(1, 2)
```

- `import math_utils`：匯入整個模組，使用時加 `math_utils.`。
- `as mu`：在目前檔案中替模組取別名。
- `from math_utils import add`：只匯入指定名稱，可直接呼叫 `add()`。
- 通常避免 `from math_utils import *`，因為名稱來源不清楚，也容易撞名。

匯入同資料夾模組的簡單方式：讓 `main.py` 與 `math_utils.py` 在同一資料夾，從該專案位置執行 `python main.py`。

## 7. Package 與 `__init__.py`

套件是用資料夾整理相關模組的方式：

```text
shop/
├── __init__.py
├── product.py
└── order.py
```

- `product.py`、`order.py` 是模組。
- `shop/` 是收納這些模組的套件資料夾。
- `__init__.py` 可留空，也可以整理套件對外提供的名稱。

例如在 `shop/__init__.py` 寫：

```python
from .product import Product
```

便可從套件入口寫 `from shop import Product`；沒有這個入口匯入時，可以直接寫 `from shop.product import Product`。`.` 表示相對於目前的 `shop` 套件。

## 8. `with open` 讀寫檔案

```python
with open("hello.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n第二行\n")
```

- `open()` 開啟檔案，`"w"` 是寫入模式，會覆蓋舊內容。
- `encoding="utf-8"` 指定文字編碼，避免中文讀寫亂碼。
- `as f` 把檔案物件命名為 `f`。
- `with` 區塊結束時會自動關閉檔案。
- `write()` 寫入文字；`\n` 是換行符號。

```python
with open("hello.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

`"r"` 是讀取模式；`read()` 讀取剩餘的全部內容，回傳字串。省略模式時，`open()` 預設為讀取。

```python
with open("hello.txt", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip())
```

逐行遍歷檔案；`rstrip()` 移除行尾空白，包含換行符號。只想移除 CR/LF 時，可用 `rstrip("\r\n")`。

## 9. `pathlib`、相對路徑、`glob` 和 `enumerate`

```python
from pathlib import Path

folder = Path("photos")
```

`Path` 路徑物件描述一個檔案或資料夾的位置，不是檔案內容本身。`Path("photos")` 是相對路徑，依目前工作資料夾解析。

```python
for i, file_path in enumerate(sorted(folder.glob("*.jpg")), 1):
    new = folder / f"photo_{i:03d}.jpg"
```

- `folder.glob("*.jpg")` 找符合樣式的路徑。
- `sorted(...)` 排序找到的路徑。
- `enumerate(..., 1)` 從 1 開始編號，每次產生 `(編號, 項目)`。
- 因此 `i` 接編號，`file_path` 接一個路徑物件；是右側資料決定值的型別，變數名稱本身不決定。
- `folder / ...` 是 `Path` 的路徑拼接。
- `f"photo_{i:03d}.jpg"` 前面的 `f` 是 f-string 標記，`{i:03d}` 將整數補成三位數。

原教材用 `f` 當檔案路徑變數；它與 `f"..."` 的 f-string 前綴是不同東西。`file_path.name` 可取得檔名。`rename()` 會真的改名，執行前應檢查目標名稱衝突。

## 10. JSON：物件、字串與檔案

```python
import json
data = {"name": "李雷", "age": 18, "skills": ["py", "js"]}
```

`data` 是 Python 字典；`"skills"` 是一般的鍵名稱，值是包含兩個字串的清單。

| 方法 | 方向 | 來源／目標 |
|---|---|---|
| `json.dumps(data)` | Python 資料 → JSON 字串 | 回傳字串 |
| `json.loads(text)` | JSON 字串 → Python 資料 | 解析字串 |
| `json.dump(data, f)` | Python 資料 → JSON 檔案 | 寫入檔案物件 |
| `json.load(f)` | JSON 檔案 → Python 資料 | 從檔案物件讀取 |

`dump()` 的 `data` 是待寫入資料，`f` 是已開啟的檔案物件；`ensure_ascii=False` 讓中文字直接保留，`indent=2` 控制排版縮排。`encoding="utf-8"` 則控制檔案文字的編碼，和 `ensure_ascii` 是不同設定。

```python
text = json.dumps(data, ensure_ascii=False, indent=2)
back = json.loads(text)
```

JSON 序列化是為了把資料轉成文字格式；不會改變原本記憶體裡的 `data`。`back` 是解析 JSON 文字後得到的新 Python 資料。

## 11. W03 三個實戰回顧

### 成績管理系統模組化

- `storage.load()` 讀 JSON 或在檔案不存在時回傳空清單。
- `data.append({...})` 將學生字典加進 Python 清單。
- `storage.save(data)` 將清單轉 JSON 並寫檔；不會把記憶體中的 `data` 改成字串。
- `analyzer.average(data, "math")` 逐一取學生的數學分數、加總再除以人數。
- 平均函式要求清單非空，且每筆資料都有指定科目鍵。

### 批次重新命名

`Path.glob()` 找路徑，`sorted()` 排順序，`enumerate(..., 1)` 配編號，`Path.rename()` 實際變更名稱。執行前要預覽並確認沒有目標名稱衝突。

### JSON 設定檔

`load_config()`：檔案存在就讀取並解析 JSON；不存在就回傳預設字典。`cfg["theme"] = "dark"` 修改 Python 字典，`save_config(cfg)` 再把更新後資料寫進 JSON 檔。

## 複習自我測驗

1. 參數和引數各在函式呼叫的哪個位置？
2. `*args` 和 `**kwargs` 分別收集成什麼型別？
3. LEGB 四個字母各代表什麼？
4. `global` 和 `nonlocal` 各指向哪個作用域？
5. `import math_utils` 與 `from math_utils import add` 使用時有什麼差別？
6. 為什麼用 `with open(...)`？
7. `Path.glob()` 找到的 `file_path` 為何是路徑物件？`enumerate(..., 1)` 的 `1` 又代表什麼？
8. `dump` / `dumps` / `load` / `loads` 各自處理檔案還是字串？
9. `ensure_ascii=False` 和 `encoding="utf-8"` 各自負責什麼？
10. 為什麼把資料 `save()` 到 JSON 後，還能繼續把原來的 `data` 傳給分析函式？
