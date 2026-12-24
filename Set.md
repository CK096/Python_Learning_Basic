# Python Set（集合）

## 1. 什么是 Set？

Set 是 Python 的一种数据结构，用来存储多个元素。

特点：

1. 不允许重复元素（Duplicate）。
2. 不保证元素的排列顺序。
3. 可以进行集合运算，例如联集、交集和差集。

```python
numbers = {1, 2, 3, 2, 1}

print(numbers)
# {1, 2, 3}
```

重复的元素会自动去除。

## 2. 创建 Set

```python
numbers = {1, 2, 3, 4}

print(numbers)
```

创建空 Set 时要注意：

```python
empty_set = set()  # 正确
empty_dict = {}    # 这是空 Dictionary，不是 Set
```

## 3. 添加与删除元素

### add()

添加一个元素：

```python
numbers = {1, 2, 3}

numbers.add(4)

print(numbers)
# {1, 2, 3, 4}
```

### remove()

删除指定元素。如果元素不存在，会产生 KeyError。

```python
numbers.remove(2)
```

### discard()

删除指定元素。如果元素不存在，也不会报错。

```python
numbers.discard(10)
```

## 4. Set 集合运算

假设：

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
```

### Union（联集） `|`

合并两个集合，重复元素只保留一次。

```python
print(a | b)

# {1, 2, 3, 4, 5, 6}
```

### Intersection（交集） `&`

只保留两个集合共同拥有的元素。

```python
print(a & b)

# {3, 4}
```

### Difference（差集） `-`

保留第一个集合有、第二个集合没有的元素。

```python
print(a - b)

# {1, 2}
```

注意：顺序会影响结果。

```python
print(b - a)

# {5, 6}
```

## 5. Set 运算符总结

| 运算符 | 名称 | 作用 |
|---|---|---|
| `|` | Union | 联集，合并两个集合 |
| `&` | Intersection | 交集，找出共同元素 |
| `-` | Difference | 差集，找出第一个集合独有的元素 |

## 6. 重要注意事项

- Set 不允许重复元素。
- Set 不保证元素顺序，因此不能依靠索引读取元素。
- Set 可以使用 `for` Loop 遍历。
- Set 通常用于去除重复数据、比较数据和集合运算。

### 综合例子

```python
students_a = {"Alex", "John", "Mary"}
students_b = {"Mary", "David", "Alex"}

# 所有学生
print(students_a | students_b)

# 两组都有的学生
print(students_a & students_b)

# 只有 A 组有的学生
print(students_a - students_b)
```
