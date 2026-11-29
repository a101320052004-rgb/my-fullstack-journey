---
title: W02 Python 資料結構問答複習筆記
chapter: 01
week: 02
tags: [Python, 資料結構, 複習筆記, 問答]
---

# W02 Python 資料結構問答複習筆記

這份筆記整理 W02 學習時反覆釐清的問題。複習時可以先遮住答案，自己試著解釋每個例子。

## 1. 容器怎麼選？

| 容器 | 特點 | 適合用在 |
|---|---|---|
| `list` | 有順序、可修改、可以重複 | 一串會增刪或排序的資料 |
| `tuple` | 有順序、不可修改、可以重複 | 不打算修改的一組固定資料，例如座標 |
| `dict` | 以唯一的鍵對應值、可修改 | 需要用名稱或代碼查資料，例如姓名對成績 |
| `set` | 元素不重複、可修改、沒有索引 | 去重、快速檢查成員、集合運算 |
| `frozenset` | 不可修改的集合 | 需要把一組固定集合當作字典鍵或另一個 set 的元素 |

「可變」表示可以直接修改物件內容；「不可變」表示不能直接改內容。`list`、`dict`、`set` 是可變容器；`tuple`、`str`、`frozenset` 不可變。

## 2. List：加入、刪除、索引與推導式

### `append()` 和 `pop()` 做什麼？

```python
fruits = ["蘋果", "香蕉"]
fruits.append("橘子")
last = fruits.pop()
```

- `append("橘子")` 把項目加到原清單尾端。
- `pop()` 預設移除最後一項，並把移除的項目回傳給 `last`。
- `pop(0)` 則移除索引 `0` 的項目，也就是第一項。
- 兩者都會改變原本的清單；`pop()` 不只是查看項目。

### 列表推導式怎麼讀？

```python
squares = [n * n for n in [1, 2, 3]]
```

讀作：「從資料中逐一取出 `n`，計算 `n * n`，把結果放進新清單。」結果是 `[1, 4, 9]`。

一般 `for` 寫法：

```python
squares = []
for n in [1, 2, 3]:
    squares.append(n * n)
```

含篩選條件的格式是 `[結果 for 項目 in 資料 if 條件]`：

```python
evens = [n for n in [1, 2, 3, 4] if n % 2 == 0]
# [2, 4]
```

## 3. Tuple：為什麼不能直接增刪改？

```python
point = (3, 4)
print(point[0])  # 3
```

Tuple 可以按索引讀取，也可以重複包含相同值；但建立後不能直接新增、刪除或修改元素。需要不同內容時，建立一個新的 tuple。

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y)  # 3 4
```

`collections` 是 Python 標準函式庫的模組；`namedtuple` 是其中一個工具，能建立可用欄位名稱讀取的 tuple。

## 4. Dict：鍵、值、遍歷和查詢

### `for` 和 `in` 是什麼意思？

```python
person = {"name": "李雷", "age": 18}

for key in person:
    print(key)
```

`for` 會逐一取出資料；`in` 表示從後面的資料中取值。直接遍歷字典時，取出的是鍵，因此 `key` 會依序是 `"name"` 和 `"age"`。`key` 只是變數名稱，不是 Python 預設的特殊字。

### `.items()` 為什麼寫 `for key, value`？

```python
for key, value in person.items():
    print(key, value)
```

`.items()` 每次提供一組「鍵和值」，例如 `("name", "李雷")`。`for key, value` 會把這一組拆開，分別放入 `key` 和 `value`。

若不拆開，也可寫成：

```python
for pair in person.items():
    print(pair[0], pair[1])
```

常見字典遍歷方式：

```python
person.keys()     # 所有鍵
person.values()   # 所有值
person.items()    # 鍵和值配對
```

這些是字典檢視物件，可直接 `print()` 或用 `for` 遍歷。`list(person.keys())` 是把鍵轉成一般清單，適合需要索引時使用。

### `get()` 和 `setdefault()` 差在哪？

```python
scores = {"小明": 90}

scores.get("小紅", 0)       # 回傳 0，不新增 "小紅"
scores.setdefault("小紅", 60)
```

- `get(key, default)`：取值；鍵不存在時回傳預設值（省略時為 `None`），不修改字典。
- `setdefault(key, default)`：鍵存在就回傳原值；鍵不存在就新增該鍵和值，再回傳預設值。
- `scores["小紅"]`：直接取值；若鍵不存在會發生 `KeyError`。

詞頻計算常見寫法：

```python
freq[word] = freq.get(word, 0) + 1
```

找不到 `word` 時先把次數當作 `0`；不論是新單字或舊單字，都加 `1` 後存回字典。

### 字典推導式

```python
nums = [1, 2, 3]
square_map = {n: n * n for n in nums}
```

格式是 `{鍵: 值 for 項目 in 資料}`。結果是 `{1: 1, 2: 4, 3: 9}`：`n` 是鍵，`n * n` 是值。

一般寫法：

```python
square_map = {}
for n in nums:
    square_map[n] = n * n
```

如果鍵不存在，`square_map[n] = ...` 會新增一組鍵和值；如果鍵已存在，則會更新它對應的值。

## 5. Set 和 Frozenset

```python
a = {1, 2, 3}
b = {3, 4}

a | b  # 聯集：兩邊所有不重複的項目
a & b  # 交集：兩邊都有的項目
a - b  # 差集：在 a 裡但不在 b 裡的項目
a ^ b  # 對稱差：只在其中一邊的項目
```

- `a.add(x)`：加入元素。
- `a.discard(x)`：移除元素；不存在也不報錯。
- `a.remove(x)`：移除元素；不存在會報 `KeyError`。
- set 沒有索引；要「修改」元素時，通常先移除舊值，再加入新值。
- `frozenset` 建立後不能增刪元素，因此可當字典鍵或放進另一個 set；一般 set 可變，不能當字典鍵。

## 6. 字串、`re` 和正則表達式

### `sentence.split()` 中的點是什麼？

```python
sentence.split()
```

`.` 用來存取物件的方法；`split()` 是字串方法，預設依空白切開文字並回傳清單。

```python
sentence = "the quick fox"
sentence.split()  # ["the", "quick", "fox"]
```

### 正則常用工具

```python
import re
```

`re` 是 Python 標準函式庫的正則表達式模組。

- `re.search(pattern, text)`：找第一個符合項目，回傳匹配物件；找不到為 `None`。
- `match.group()`：從匹配物件取出找到的文字；需先確認 `match` 不是 `None`。
- `re.findall(pattern, text)`：找出全部符合項目，回傳清單。
- `re.sub(pattern, replacement, text)`：將符合部分替換，回傳新字串。

### `r"..."`、`\d` 和 `[3-9]` 的意思

```python
r"1[3-9]\d{9}"
```

- 字串前的 `r` 表示原始字串，讓反斜線能原樣交給正則規則使用。
- `1`：比對字元 `1`。
- `[3-9]`：比對一個 `3` 到 `9` 的字元；方括號在正則中表示字元集合，不是 Python 清單。
- `\d`：比對一個數字。
- `{9}`：前面的規則重複 9 次。

整個規則比對「`1`、接著一個 `3` 至 `9`、再接 9 個數字」。它檢查格式，不保證電話號碼真實有效。

其他常見符號：`\w` 字母／數字／底線、`\s` 空白、`.` 任意單一字元、`+` 一次或多次、`*` 零次或多次、`?` 零次或一次、`{n,m}` 重複 n 到 m 次。

## 7. `Counter` 和 `collections`

`collections` 是 Python 標準函式庫中提供專用容器和工具的模組；例如 `Counter` 用於計數，`deque` 適合兩端增刪，`defaultdict` 可為新鍵提供預設值。

```python
from collections import Counter

text = "apple banana apple"
counter = Counter(text.split())
print(counter)  # Counter({'apple': 2, 'banana': 1})
```

- `text.split()`：切出單字清單。
- `Counter(...)`：計算每個單字出現次數。
- `counter.most_common(3)`：回傳最常出現的前三個「項目、次數」配對。

## 8. 可變物件、`id()` 和預設引數

### 可變與不可變

```python
items = [1, 2]
items.append(3)  # 原清單變成 [1, 2, 3]
```

List 可變，`append()` 會原地修改清單。字串不可變；像 `text = text + "!"` 是建立新的字串，再讓變數 `text` 指向新字串。

`id(obj)` 回傳物件在目前執行期間的身分識別值。它不是內容，也不應依賴特定數字；初學時先理解「變數指向哪個物件」即可。

### 為什麼 `target=[]` 可能出問題？

```python
def add(item, target=[]):
    target.append(item)
    return target

add(1)  # [1]
add(2)  # [1, 2]：兩次共用函式定義時建立的預設清單
```

函式的可變預設值只在定義函式時建立一次，因此沒有傳入 `target` 的呼叫會共用同一份清單。

安全寫法：

```python
def add(item, target=None):
    if target is None:
        target = []
    target.append(item)
    return target
```

每次呼叫時若 `target` 是 `None`，函式就建立一份新清單。呼叫 `add(1, my_list)` 則是明確把 `my_list` 傳給 `target`；函式會修改並回傳那份清單。

## 9. 成績管理範例：`append()`、`lambda` 和排序

```python
students = []

def add_student(name, math, en):
    students.append({"name": name, "math": math, "en": en})
```

呼叫 `add_student("小明", 90, 85)` 時，參數變數分別收到姓名和兩科成績。`{"name": name, ...}` 建立字典；`: ` 分隔字典的鍵和值；`.append(...)` 把整個字典加到清單尾端。

計算平均分：

```python
for s in students:
    s["avg"] = (s["math"] + s["en"]) / 2
```

`for` 逐一取出學生字典。`s["math"]` 是以鍵 `"math"` 讀取成績；`s["avg"] = ...` 若鍵原本不存在，就會新增鍵和值。

依平均分排序：

```python
students.sort(key=lambda s: s["avg"], reverse=True)
```

- `sort()` 會原地排序 `students`。
- `key=` 指定排序依據。
- `lambda s: s["avg"]` 是簡短函式：輸入一位學生 `s`，回傳其平均分。
- 它等同於：

  ```python
  def get_average(s):
      return s["avg"]
  ```

- `reverse=True` 表示由大到小。

F-string 中的 `{}` 用來插入值；冒號可設定顯示格式，例如 `{s['avg']:.1f}` 表示平均分顯示到小數點後一位，`{s['name']:>4}` 表示姓名靠右、欄位寬度至少 4。

注意：冒號的用途看語境而定。字典的 `"name": name` 是分隔鍵和值；`lambda s: ...` 是分隔參數與運算式；f-string 的 `{value:.1f}` 則是分隔值與格式。

## 10. W02 三個實戰複習

1. **詞頻統計**：用 `split()` 切單字，再以 `freq[word] = freq.get(word, 0) + 1` 累加次數；也可使用 `Counter`。
2. **學生成績管理**：用 list 存學生 dict，計算平均，使用 `sort(key=lambda ...)` 排序。
3. **ASCII 詞雲**：用 `Counter` 統計單字，透過 `'#' * n` 印出與次數相同數量的符號。

## 自我測驗

1. `fruits.pop()` 和 `fruits[-1]` 有什麼差別？
2. 為什麼 `scores.get("小紅", 0)` 不會新增 `"小紅"`，而 `setdefault()` 會？
3. `for key, value in person.items()` 中，`key` 和 `value` 各自接到什麼？
4. `a - b` 的差集保留哪些元素？
5. 為什麼可變預設引數應改用 `None`？
6. `lambda s: s["avg"]` 在排序中提供什麼？
7. `re.findall()` 和 `re.sub()` 各用來做什麼？
8. 哪些容器適合去重？哪些能用索引？

## 閉卷練習順序

1. 先寫一段 list 增刪改查與列表推導式。
2. 寫一個 dict 詞頻統計。
3. 寫學生平均分與排序。
4. 寫 Counter ASCII 詞雲。
5. 最後再補 set 運算與 regex 搜尋。

每題先預測資料如何變化，再執行驗證；忘記時回來查概念，不要只背輸出。
