# Python sorted()、map()、filter()、lambda 综合笔记

## 1. sorted() — 排序

`sorted()` 用来对资料进行排序，并返回一个新的 List。

### 基本语法

```python
sorted(iterable, key=None, reverse=False)
```

- `iterable`：要排序的资料。
- `key`：规定按照什么资料排序。
- `reverse`：是否反转排序顺序，默认 False。

### Example 1：Dictionary 排序

```python
products = [
    {"name": "Apple", "price": 5},
    {"name": "Orange", "price": 3},
    {"name": "Banana", "price": 8}
]

# 按价格从低到高
result = sorted(products, key=lambda x: x["price"])

# 按价格从高到低
result2 = sorted(products, key=lambda x: x["price"], reverse=True)

# 按商品名称排序
result3 = sorted(products, key=lambda x: x["name"])

print(result)
print(result2)
print(result3)
```

### Example 2：普通 List 排序

如果不需要使用 Dictionary，可以直接排序。

```python
names = ["John", "Amy", "Bob", "David"]

result = sorted(names)

print(result)

# ['Amy', 'Bob', 'David', 'John']
```

### sorted() 重点

- `sorted()` 会返回新的 List，不会直接改变原本的 List。
- `key` 决定按照什么资料排序。
- `lambda` 可以帮助我们提取 Dictionary 里面的指定 Value。
- `reverse=True` 表示反向排序。

注意：`reverse=True` 是反转排序结果，不是单纯对原本资料做随机倒转。

---

## 2. lambda — 匿名函数

`lambda` 是一种简短的匿名函数，不需要使用 `def` 定义函数名称。

### 基本语法

```python
lambda arguments: expression
```

### Example

```python
double = lambda x: x * 2

print(double(5))

# 10
```

等同于：

```python
def double(x):
    return x * 2
```

### Lambda 配合 sorted()

```python
products = [
    {"name": "Apple", "price": 5},
    {"name": "Orange", "price": 3},
    {"name": "Banana", "price": 8}
]

result = sorted(products, key=lambda x: x["price"])
```

这里：

- `x`：代表目前处理的商品 Dictionary。
- `x["price"]`：取得商品价格。
- `key`：告诉 sorted() 按照这个结果排序。

---

## 3. map() — 处理每一个元素

`map()` 把一个函数依次应用到资料中的每一个元素。

### 基本语法

```python
map(function, iterable)
```

- `function`：用什么函数处理资料。
- `iterable`：要处理的资料。

### Example 1：数字乘以 2

```python
numbers = [1, 2, 3, 4]

result = map(lambda x: x * 2, numbers)

print(list(result))

# [2, 4, 6, 8]
```

### Example 2：商品价格增加 10%

```python
products = [
    {"name": "Laptop", "price": 2500},
    {"name": "Mouse", "price": 50},
    {"name": "Keyboard", "price": 150}
]

result = map(
    lambda x: x["price"] * 1.1,
    products
)

print(list(result))

# [2750.0, 55.00000000000001, 165.0]
```

### Example 3：保留商品名称和新价格

```python
new_products = map(
    lambda x: {
        "name": x["name"],
        "price": x["price"] * 1.1
    },
    products
)

for x in new_products:
    print(x["name"], x["price"])
```

### map() 重点

- `map()` 会对每一个元素执行指定函数。
- `map()` 返回的是 Map Object，不是普通 List。
- 使用 `list()` 可以把结果转换成 List。
- 原本的 List 不会因为 map() 自动被修改。

---

## 4. filter() — 筛选资料

`filter()` 会逐个检查元素，只有符合条件的元素才会留下。

### 基本语法

```python
filter(function, iterable)
```

- `function`：判断条件。
- `iterable`：要检查的资料。

### Example 1：找出偶数

```python
numbers = [1, 2, 3, 4, 5, 6]

result = filter(
    lambda x: x % 2 == 0,
    numbers
)

print(list(result))

# [2, 4, 6]
```

### Example 2：筛选价格大于 500 的商品

```python
products = [
    {"name": "Laptop", "price": 2500},
    {"name": "Mouse", "price": 50},
    {"name": "Keyboard", "price": 150},
    {"name": "Monitor", "price": 800}
]

result = filter(
    lambda x: x["price"] > 500,
    products
)

for x in result:
    print(x["name"], x["price"])
```

Output:

```text
Laptop 2500
Monitor 800
```

### filter() 重点

- `filter()` 用来筛选，不负责修改资料。
- 只有符合条件的元素才会保留。
- 返回 Filter Object。
- 使用 `list()` 可以转换成普通 List。

---

## 5. sorted()、map()、filter() 的区别

| Function | 主要用途 | 返回结果 |
|---|---|---|
| sorted() | 排序 | List |
| map() | 处理每个元素 | Map Object |
| filter() | 筛选符合条件的元素 | Filter Object |
| lambda | 提供简短函数 | 函数对象 |

### 执行流程

```text
sorted()
   ↓
排序
   ↓
直接返回 List


map()
   ↓
一个个处理
   ↓
Map Object
   ↓
list() → List


filter()
   ↓
一个个检查
   ↓
Filter Object
   ↓
list() → List
```

注意：Map Object 和 Filter Object 通常是惰性迭代器（Iterator），需要遍历或转换才能取得结果。

---

## 6. 综合实战：商品管理系统

目标：

1. 找出价格大于 RM500 的商品。
2. 将这些商品价格增加 10%。
3. 按照新价格从高到低排序。
4. 打印商品名称和新价格。

```python
products = [
    {"name": "Laptop", "price": 2500},
    {"name": "Mouse", "price": 50},
    {"name": "Keyboard", "price": 150},
    {"name": "Monitor", "price": 800},
    {"name": "Phone", "price": 1800}
]

# Step 1：筛选价格大于 500 的商品
result = filter(
    lambda x: x["price"] > 500,
    products
)

# Step 2：价格增加 10%，保留商品名称
result2 = map(
    lambda x: {
        "name": x["name"],
        "price": x["price"] * 1.1
    },
    result
)

# Step 3：按照新价格从高到低排序
result3 = sorted(
    result2,
    key=lambda x: x["price"],
    reverse=True
)

# Step 4：打印结果
for x in result3:
    print(f"{x['name']}, RM{x['price']:.2f}")
```

Output:

```text
Laptop, RM2750.00
Phone, RM1980.00
Monitor, RM880.00
```

---

## 7. List Comprehension 对比

同样的筛选和处理功能，也可以使用 List Comprehension 完成。

```python
new_products = [
    {
        "name": x["name"],
        "price": x["price"] * 1.1
    }
    for x in products
    if x["price"] > 500
]

print(new_products)
```

### 两种方法的区别

| 方法 | 特点 |
|---|---|
| map() | 对每个元素执行处理 |
| filter() | 根据条件筛选 |
| List Comprehension | 可以同时筛选和处理 |
 
实际开发时，根据代码复杂程度和可读性选择合适的方法。

---

## 8. 最后总结

记住这几个关键词：

- sorted() = 排序
- lambda = 简短匿名函数
- map() = 处理每一个元素
- filter() = 筛选符合条件的元素
- list() = 将可迭代结果转换成 List

最重要的是理解它们如何组合使用，而不是只记住语法。
