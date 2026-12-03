# Python Notes — Modular Programming & `__name__`

## Lesson 4：Modular Programming（模块化编程）

### 1. 什么是模块化编程？

Modular Programming 是将一个大型程序拆分成多个小模块（Modules），每个模块负责不同的功能。

例如，一个员工管理系统可以拆分成：

```text
MyProject/
│
├── main.py
├── employee.py
├── salary.py
└── report.py
```

各文件的职责：

| 文件 | 负责内容 |
|---|---|
| `main.py` | 启动程序、协调各个功能 |
| `employee.py` | 新增、删除、查询员工 |
| `salary.py` | 计算薪水、奖金 |
| `report.py` | 生成和显示报告 |

### 2. 为什么要使用模块化编程？

- **Readability**：代码更容易阅读。
- **Maintainability**：更容易修改和维护。
- **Reusability**：Function 可以在不同文件重复使用。
- **Organization**：不同功能分开管理。
- **Collaboration**：方便多人共同开发。

### 3. 什么是 Module？

在 Python 中，一个 `.py` 文件就是一个 Module。

例如：

**calculator.py**

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b
```

**main.py**

使用 `import` 导入其他 Python 文件：

```python
import calculator

print(calculator.add(10, 20))
print(calculator.subtract(20, 10))
print(calculator.multiply(20, 10))
```

Output:

```text
30
10
200
```

### 4. 两种常见的 Import 写法

**方法 A：import module**

```python
import calculator

result = calculator.add(10, 20)
print(result)
```

调用时需要使用：

```python
calculator.add()
```

**方法 B：from module import function**

```python
from calculator import add

result = add(10, 20)
print(result)
```

调用时不需要写模块名称。

### 5. 两种写法的区别

| 写法 | 调用方式 |
|---|---|
| `import calculator` | `calculator.add()` |
| `from calculator import add` | `add()` |

两种方式都正确，可以根据项目需求选择。

### 6. 注意事项

导入文件时，Python 会执行被导入文件中位于顶层的代码。

例如：

**calculator.py**

```python
print("Calculator Loaded")

def add(a, b):
    return a + b
```

**main.py**

```python
import calculator
```

Output:

```text
Calculator Loaded
```

即使没有调用 `add()`，顶层的 `print()` 仍然会执行。

---

## Lesson 5：`if __name__ == "__main__"`

### 1. 什么是 `__name__`？

`__name__` 是 Python 内置变量，每个 Python Module 都有自己的 `__name__`。

它的值取决于文件如何被执行。

**情况 A：直接运行 Python 文件**

```python
# calculator.py

print(__name__)
```

Output:

```text
__main__
```

当文件被直接运行时：

```python
__name__ == "__main__"
```

**情况 B：被其他文件 Import**

假设：

```text
MyProject/
│
├── main.py
└── calculator.py
```

calculator.py：

```python
print(__name__)
```

main.py：

```python
import calculator
```

运行 `main.py` 后，输出：

```text
calculator
```

被 Import 的 Module，其 `__name__` 通常是模块名称。

### 2. `if __name__ == "__main__"` 有什么作用？

它可以控制某些代码只在文件被直接运行时执行。

例如：

**calculator.py**

```python
def add(a, b):
    return a + b


if __name__ == "__main__":
    print("Calculator Module Loaded")
    print(add(10, 20))
```

**main.py**

```python
import calculator

print(calculator.add(10, 20))
```

运行 calculator.py：

```text
Calculator Module Loaded
30
```

运行 main.py：

```text
30
```

原因：

- 直接运行 calculator.py：`__name__` 等于 `"__main__"`。
- 从 main.py 导入 calculator.py：`__name__` 等于 `"calculator"`。
- 因此，Import 时不会执行 `if` 内的代码。

### 3. 执行顺序练习

**test.py**

```python
print("A")

def hello():
    print("B")

if __name__ == "__main__":
    print("C")
```

**main.py**

```python
import test

print("D")

test.hello()
```

如果直接运行 test.py：

```text
A
C
```

如果运行 main.py：

```text
A
D
B
```

执行顺序：

1. Import test。
2. 执行 test.py 顶层代码，显示 A。
3. 因为 test.py 是被 Import，跳过 C。
4. 回到 main.py，显示 D。
5. 调用 `test.hello()`，显示 B。

### 4. 为什么实际项目需要它？

通常我们会在主要执行文件中写：

```python
def main():
    print("Program Started")


if __name__ == "__main__":
    main()
```

这样可以：

- 直接运行文件时启动程序。
- 被其他文件 Import 时，不会自动启动程序。
- 让 Function 定义与程序启动逻辑分开。
- 提高代码的可重复使用性。

---

## Lesson 4 & 5 总结

| 知识 | 用途 |
|---|---|
| Module | 一个 Python `.py` 文件 |
| `import` | 导入其他 Module |
| `from ... import ...` | 导入指定 Function 或对象 |
| Modular Programming | 将大型程序拆分成不同模块 |
| `__name__` | 判断当前 Module 的执行身份 |
| `__main__` | 表示当前直接运行的文件 |
| `if __name__ == "__main__"` | 控制直接运行时才执行的代码 |

## 最重要的记忆

```python
import calculator
```

导入另一个 Python 文件。

```python
calculator.add(10, 20)
```

调用该文件中的 Function。

```python
if __name__ == "__main__":
    main()
```

只有直接运行该文件时，才会执行 `main()`。

**学习目标：** 理解如何拆分 Python 程序、跨文件调用 Function，以及控制 Python 文件的执行方式。
