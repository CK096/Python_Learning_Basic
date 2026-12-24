# Python *args and **kwargs

## 1. 什么是 *args？

`*args` 用来接收数量不固定的位置参数（Positional Arguments）。

Python 会把接收到的参数储存成 **Tuple**。

### Example

```python
def calculate_total(*numbers):
    total = 0

    for num in numbers:
        total += num

    return total

print(calculate_total(10, 20))
print(calculate_total(5, 10, 15, 20))
```

Output:

```text
30
50
```

### 内部原理

当调用：

```python
calculate_total(10, 20, 30)
```

Python 会把参数收集成：

```python
numbers = (10, 20, 30)
```

因此可以使用 Loop 遍历。

---

## 2. 什么是 **kwargs？

`**kwargs` 用来接收数量不固定的关键字参数（Keyword Arguments）。

Python 会把接收到的参数储存成 **Dictionary**。

### Example

```python
def show_info(**info):
    for key, value in info.items():
        print(key, value)

show_info(name="Alex", age=25, country="Malaysia")
```

Output:

```text
name Alex
age 25
country Malaysia
```

### 内部原理

当调用：

```python
show_info(name="Alex", age=25)
```

Python 会把参数收集成：

```python
info = {
    "name": "Alex",
    "age": 25
}
```

因此可以使用 Dictionary 的方法，例如：

```python
info.keys()
info.values()
info.items()
```

---

## 3. *args 和 **kwargs 的区别

| 比较 | *args | **kwargs |
|---|---|---|
| 参数类型 | Positional Arguments | Keyword Arguments |
| 储存类型 | Tuple | Dictionary |
| 参数形式 | 10, 20, 30 | name="Alex", age=25 |
| 常见用途 | 接收多个位置参数 | 接收多个命名参数 |

记忆方法：

- `*args` = Tuple
- `**kwargs` = Dictionary

---

## 4. 两者一起使用

一个函数可以同时使用 `*args` 和 `**kwargs`。

```python
def show_data(*args, **kwargs):
    print("Arguments:", args)
    print("Keyword Arguments:", kwargs)

show_data(10, 20, 30, name="Alex", age=25)
```

Output:

```text
Arguments: (10, 20, 30)
Keyword Arguments: {'name': 'Alex', 'age': 25}
```

注意：一般情况下，函数参数顺序如下：

```python
def function(normal_args, *args, **kwargs):
    pass
```

---

## 5. 重要注意事项

1. `args` 和 `kwargs` 只是常用名称，并不是 Python 强制规定的名字。
2. 真正重要的是 `*` 和 `**`。
3. `*args` 收集多个位置参数。
4. `**kwargs` 收集多个关键字参数。
5. `*args` 的结果是 Tuple，`**kwargs` 的结果是 Dictionary。

## 6. 总结

当你不知道调用函数时会传入多少个参数，可以考虑：

- 使用 `*args` 接收多个位置参数。
- 使用 `**kwargs` 接收多个关键字参数。

这两个功能可以让函数更加灵活。
