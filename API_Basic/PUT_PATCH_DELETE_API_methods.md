

# Python API — PUT、PATCH、DELETE

## 1. HTTP Methods 简介

HTTP Methods 用于告诉 API Server，我们希望对资源执行什么操作。

| Method | 用途 |
|---|---|
| GET | 获取数据 |
| POST | 创建数据 |
| PUT | 整体更新数据 |
| PATCH | 部分更新数据 |
| DELETE | 删除数据 |

## 2. PUT — 整体更新

PUT 通常用于整体替换一个资源的内容。

基本语法：

```python
response = requests.put(url, json=data)
```

示例：

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

data = {
    "id": 1,
    "title": "Python API",
    "body": "I am learning PUT",
    "userId": 1
}

response = requests.put(url, json=data)

print(response.status_code)
print(response.json())
```

重点：

- 使用 `requests.put()` 发送 PUT Request。
- 使用 `json=` 传递 JSON 数据。
- 通常需要提供完整的资源内容，以替换原有内容。

## 3. PATCH — 部分更新

PATCH 用于修改资源中的部分字段，不需要重新提交所有资料。

基本语法：

```python
response = requests.patch(url, json=data)
```

示例：

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

data = {
    "title": "Python API Advanced"
}

response = requests.patch(url, json=data)

print(response.status_code)
print(response.json())
```

重点：

- 使用 `requests.patch()`。
- 只需要发送想修改的字段。
- 其他字段通常保持不变。

## 4. DELETE — 删除数据

DELETE 用于向 API Server 发送删除资源的请求。

基本语法：

```python
response = requests.delete(url)
```

示例：

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.delete(url)

print(response.status_code)
print(response.text)
```

重点：

- 使用 `requests.delete()`。
- 通常通过 URL 指定要删除的资源。
- 不一定需要传递 JSON Body。
- 删除成功后，Response 可能没有内容。

## 5. PUT 与 PATCH 的区别

| 比较 | PUT | PATCH |
|---|---|---|
| 主要用途 | 整体更新 | 部分更新 |
| 提交内容 | 通常提交完整资源 | 只提交需要修改的字段 |
| Requests 方法 | `requests.put()` | `requests.patch()` |

例如，原本的数据：

```python
{
    "id": 1,
    "title": "Python",
    "body": "Learning Python",
    "userId": 1
}
```

PUT：

```python
data = {
    "id": 1,
    "title": "Python API",
    "body": "Learning PUT",
    "userId": 1
}
```

PATCH：

```python
data = {
    "title": "Python API Advanced"
}
```

## 6. 五种 HTTP Methods 总结

```python
import requests

# GET：获取数据
response = requests.get(url)

# POST：创建数据
response = requests.post(url, json=data)

# PUT：整体更新
response = requests.put(url, json=data)

# PATCH：部分更新
response = requests.patch(url, json=data)

# DELETE：删除数据
response = requests.delete(url)
```

| Method | Python Requests |
|---|---|
| GET | `requests.get()` |
| POST | `requests.post()` |
| PUT | `requests.put()` |
| PATCH | `requests.patch()` |
| DELETE | `requests.delete()` |

## 7. Response 常用属性与方法

以上请求都可以使用 Response 对象查看服务器回应。

| 属性 / 方法 | 用途 |
|---|---|
| `response.status_code` | 查看 HTTP 状态码 |
| `response.json()` | 解析 JSON Response |
| `response.text` | 获取原始回应文字 |
| `response.url` | 查看请求 URL |
| `response.headers` | 获取 Response Headers |

注意：如果服务器没有返回 JSON 内容，调用 `response.json()` 可能会产生解析错误。可以使用 `response.text` 查看原始内容。

## 8. API 测试注意事项

JSONPlaceholder 是模拟 API，适合学习 GET、POST、PUT、PATCH 和 DELETE。

它会模拟请求结果，但不会永久保存创建、更新或删除的数据。

使用真实 API 时，更新和删除操作可能直接影响真实数据库，因此必须先确认 API 的行为和权限。

