

# Python API — POST Request

## 1. 什么是 POST？

POST 是 HTTP Method 之一，主要用于向 API Server 提交数据，通常用于创建新资源。

例如：
- 创建新文章
- 注册新用户
- 提交表单
- 发送资料给服务器

GET 和 POST 的区别：

| Method | 用途 |
|---|---|
| GET | 获取数据 |
| POST | 提交或创建数据 |

## 2. requests.post()

基本语法：

```python
response = requests.post(url, json=data)
```

参数：

- `url`：API Endpoint。
- `json`：准备发送的 Python Dictionary，Requests 会自动序列化成 JSON。

## 3. POST 实例

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"

data = {
    "title": "Learning Python",
    "body": "I am learning API development",
    "userId": 5
}

response = requests.post(url, json=data)

print(response.status_code)
print(response.json())
```

## 4. 解析 API Response

POST 请求成功后，可以使用 `.json()` 读取服务器回应。

```python
data = response.json()

print(data["id"])
print(data["title"])
```

这里的 `response.json()` 会将 JSON Response 转换成 Python Dictionary 或其他对应的 Python 数据类型。

## 5. POST 常见参数：json 与 data

| 参数 | 用途 |
|---|---|
| `json=` | 发送 JSON 格式的数据 |
| `data=` | 发送表单数据或原始请求内容 |

目前开发 JSON API 时，常用 `json=`。

## 6. HTTP Status Code

POST 常见状态码：

| Status Code | 意义 |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 500 | Internal Server Error |

`201 Created` 通常代表服务器成功创建了资源。

## 7. GET 与 POST 对比

| 比较 | GET | POST |
|---|---|---|
| 主要用途 | 获取数据 | 提交数据 |
| Requests 方法 | `requests.get()` | `requests.post()` |
| 常见参数 | `params=` | `json=` |
| 返回数据 | Response | Response |

## 8. 完整工作流程

```text
Python Dictionary
       |
       v
requests.post(url, json=data)
       |
       v
JSON Serialization
       |
       v
HTTP POST Request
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
Python Dictionary
```

## 9. 注意事项

JSONPlaceholder 是模拟 API。

POST 请求可以返回模拟创建成功的结果，但不会永久保存到真实数据库。

使用真实 API 时，POST 可能真正创建数据或产生其他实际操作，因此需要确认 API 的行为和权限。

