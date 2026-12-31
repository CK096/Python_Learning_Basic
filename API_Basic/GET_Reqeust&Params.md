

# Python API — GET Request 与 Params

## 1. Requests Library

`requests` 是 Python 的第三方 HTTP Library，主要用于向 API 发送 HTTP 请求。

安装：

```bash
pip install requests
```

导入：

```python
import requests
```

## 2. GET Request

GET 用于从 API 获取数据。

基本语法：

```python
response = requests.get(url)
```

示例：

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.get(url)

print(response.status_code)
print(response.json())
```

### 常用 Response 属性与方法

| 属性 / 方法 | 用途 |
|---|---|
| `response.status_code` | HTTP 状态码 |
| `response.json()` | 将 JSON 转换成 Python 对象 |
| `response.text` | 获取原始回应文字 |
| `response.url` | 查看最终请求 URL |
| `response.headers` | 获取回应的 Header |

## 3. JSON 转换成 Python 数据

使用：

```python
data = response.json()
```

JSON 的结构会决定转换后的 Python 类型。

| JSON 格式 | Python 类型 |
|---|---|
| `{...}` | Dictionary |
| `[{...}, {...}]` | List of Dictionaries |
| `[...]` | List |

### 单个对象

API：

```text
/posts/1
```

返回：

```json
{
    "userId": 1,
    "id": 1,
    "title": "Example",
    "body": "Content"
}
```

Python：

```python
data = response.json()

print(data["title"])
print(data["id"])
```

### 多个对象

API：

```text
/posts
```

返回多个文章对象，转换后是 List of Dictionaries。

```python
data = response.json()

for item in data:
    print(item["title"])
```

## 4. Query Parameters（查询参数）

`params` 用于向 API 传递查询条件。

例如：获取 userId 为 2 的所有文章。

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"

params = {
    "userId": 2
}

response = requests.get(url, params=params)

print(response.url)
print(response.status_code)

data = response.json()

for item in data:
    print(item["title"])
```

实际请求 URL：

```text
https://jsonplaceholder.typicode.com/posts?userId=2
```

### 多个查询条件

可以同时传递多个参数：

```python
params = {
    "userId": 2,
    "id": 11
}

response = requests.get(url, params=params)
```

最终 URL：

```text
https://jsonplaceholder.typicode.com/posts?userId=2&id=11
```

Requests 会自动将参数转换成 URL Query String。

## 5. 处理 List of Dictionaries

当 API 返回多个对象时，可以结合之前学过的 List 和 Dictionary 操作。

```python
data = response.json()

# 计算文章数量
print(len(data))

# 获取第一篇文章的标题
print(data[0]["title"])

# 遍历所有文章
for item in data:
    print(item["id"])
    print(item["title"])
```

### 重要知识点

```python
data[0]
```

取得 List 中的第一个 Dictionary。

```python
data[0]["title"]
```

取得第一个 Dictionary 中的 title Value。

```python
len(data)
```

计算 List 中的元素数量。

## 6. API GET 完整工作流程

```text
Python Program
      |
      v
requests.get(url, params=params)
      |
      v
HTTP GET Request
      |
      v
API Server
      |
      v
HTTP Response
      |
      v
response.json()
      |
      v
Python Dictionary / List
      |
      v
读取和处理数据
```

## 7. 本课总结

| 知识 | 作用 |
|---|---|
| `requests.get()` | 发送 GET 请求 |
| `params` | 传递查询条件 |
| `status_code` | 检查 HTTP 状态码 |
| `.json()` | 解析 JSON 数据 |
| `response.url` | 查看最终请求地址 |
| `len()` | 计算 List 元素数量 |
| `data[index]` | 取得 List 元素 |
| `data[key]` | 取得 Dictionary Value |

**本课核心：**

API 获取的数据不一定是 Dictionary，也可能是 List。需要先理解返回的数据结构，再使用对应的 Python 操作处理数据。

