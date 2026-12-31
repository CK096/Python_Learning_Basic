# Python JSON：文件与字符串

```python
import json

products = [
    {"name": "Apple", "price": 3.5, "stock": 20},
    {"name": "Orange", "price": 5, "stock": 15},
]

# =============================================
# dump() / load()：操作 JSON 文件
# =============================================

# json.dump()
# 将 Python 资料（list、dict 等）写入 JSON 文件
with open("products.json", "w", encoding="utf-8") as file:
    json.dump(products, file, indent=4, ensure_ascii=False)

# json.load()
# 从 JSON 文件读取资料，并转换回 Python 的 list 或 dict
with open("products.json", "r", encoding="utf-8") as file:
    products = json.load(file)

for product in products:
    print(f"Product : {product['name']}")
    print(f"Price   : RM {product['price']:.2f}")
    print()

# =============================================
# dumps() / loads()：操作 JSON 字符串，不是文件
# =============================================

# json.dumps()
# 将 Python 物件（list、dict 等）转换成 JSON 字符串（str）
text = json.dumps(products)

print(text)
print(type(text))  # <class 'str'>

# json.loads()
# 将 JSON 字符串（str）转换回 Python 的 list 或 dict
data = json.loads(text)

print(data)
print(type(data))  # <class 'list'>
```

## 常用参数

- `encoding="utf-8"`：使用 UTF-8 编码读写文件，避免文字乱码。
- `indent=4`：让 JSON 内容缩进排版，方便阅读。
- `ensure_ascii=False`：让中文、日文等字符直接保存，而不转换成 `\uXXXX`。
- `.json` 扩展名不是必需的，但建议保留，方便辨识文件格式。

## 快速记忆

| 函数 | 用途 | 方向 |
| --- | --- | --- |
| `json.dump()` | 操作文件 | Python 资料 → JSON 文件 |
| `json.load()` | 操作文件 | JSON 文件 → Python 资料 |
| `json.dumps()` | 操作字符串 | Python 资料 → JSON 字符串 |
| `json.loads()` | 操作字符串 | JSON 字符串 → Python 资料 |

记法：`dump` / `load` 对应文件；多出来的 `s` 表示 string（字符串）。
