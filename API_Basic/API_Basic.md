# Python API 基础知识（API Fundamentals）

## 1. 什么是 API？

API 全名：Application Programming Interface（应用程序编程接口）。

API 是让不同软件或程序之间互相沟通、交换数据的接口。

例如：

我们想使用 Python 制作天气应用，但 Python 本身没有天气数据。

因此，我们可以通过 Weather API 向天气服务商请求资料。

### API 工作流程

1. Python 发送 Request（请求）。
2. API Server 接收请求。
3. Server 处理请求。
4. Server 返回 Response（回应）。
5. Python 接收并处理数据。

**简单理解：**

- Request：发送请求。
- Response：接收回应。
- API：负责沟通的接口。
- Server：处理请求的服务器。

注意：API 不等于数据库。API 负责沟通和操作，数据库负责储存资料。

---

## 2. HTTP 和 HTTPS

HTTP = Hypertext Transfer Protocol（超文本传输协议）。

HTTPS 是加入加密保护的 HTTP。

API 通常通过 HTTP 或 HTTPS 进行网络通信。

例如：

```python
https://api.example.com/products
```

这里：

- `https://`：通信协议。
- `api.example.com`：服务器域名。
- `/products`：API Endpoint（接口路径）。

### 什么是 Endpoint？

Endpoint 是 API 提供的具体访问路径。

例如：

```text
https://api.example.com/products
https://api.example.com/users
https://api.example.com/orders
```

不同 Endpoint 可以提供不同功能或资料。

---

## 3. HTTP Methods（请求方法）

HTTP Method 决定你想对服务器执行什么操作。

| Method | 用途 | 示例 |
|---|---|---|
| GET | 获取资料 | 查看商品 |
| POST | 创建资料 | 新增用户 |
| PUT | 更新资料 | 更新用户资料 |
| PATCH | 部分更新 | 修改用户名字 |
| DELETE | 删除资料 | 删除商品 |

### GET

获取服务器上的资料。

```http
GET /products
```

### POST

向服务器提交新资料。

```http
POST /products
```

### PUT

更新资源，通常用于整体替换。

```http
PUT /products/1
```

### PATCH

只更新资源的一部分。

```http
PATCH /products/1
```

### DELETE

删除指定资源。

```http
DELETE /products/1
```

注意：实际 API 是否支持这些操作，取决于服务器提供的接口设计。

---

## 4. JSON 和 API 的关系

JSON = JavaScript Object Notation。

JSON 是 API 常见的数据交换格式。

例如服务器返回：

```json
{
    "name": "Laptop",
    "price": 2500,
    "stock": 5
}
```

Python 可以将 JSON 转换成 Dictionary。

```python
product = {
    "name": "Laptop",
    "price": 2500,
    "stock": 5
}

print(product["name"])
print(product["price"])
print(product["stock"])
```

输出：

```text
Laptop
2500
5
```

### JSON 与 Python 数据类型

| JSON | Python |
|---|---|
| Object | Dictionary |
| Array | List |
| String | str |
| Number | int / float |
| true / false | True / False |
| null | None |

---

## 5. HTTP Status Codes（状态码）

服务器处理请求后，会返回 Status Code。

| 状态码 | 意思 |
|---|---|
| 200 | OK，请求成功 |
| 201 | Created，创建成功 |
| 204 | No Content，成功但没有回应内容 |
| 400 | Bad Request，请求错误 |
| 401 | Unauthorized，未通过身份验证 |
| 403 | Forbidden，禁止访问 |
| 404 | Not Found，找不到资源 |
| 429 | Too Many Requests，请求次数过多 |
| 500 | Internal Server Error，服务器内部错误 |

### Python 查看状态码

```python
response.status_code
```

例如：

```python
if response.status_code == 200:
    print("Request Successful")
else:
    print("Request Failed")
```

---

## 6. 什么是 Requests？

Requests 是 Python 常用的第三方 HTTP 库。

它可以帮助 Python：

- 发送 HTTP Request。
- 接收 HTTP Response。
- 获取 API 数据。
- 提交 JSON 数据。
- 处理网络请求。

### 安装 Requests

在 Terminal / CMD 输入：

```bash
pip install requests
```

### 导入模块

```python
import requests
```

### 常用方法

| 代码 | 用途 |
|---|---|
| `requests.get()` | 发送 GET 请求 |
| `requests.post()` | 发送 POST 请求 |
| `requests.put()` | 发送 PUT 请求 |
| `requests.patch()` | 发送 PATCH 请求 |
| `requests.delete()` | 发送 DELETE 请求 |

---

## 7. Requests 常用属性和方法

假设：

```python
import requests

response = requests.get("https://api.example.com/products")
```

常用属性：

| 属性 / 方法 | 用途 |
|---|---|
| `response.status_code` | 查看状态码 |
| `response.text` | 获取回应的文字内容 |
| `response.json()` | 将 JSON 回应转换成 Python 数据 |
| `response.headers` | 查看回应的 HTTP Headers |
| `response.url` | 查看最终请求 URL |
| `response.raise_for_status()` | HTTP 错误时引发异常 |

注意：`response.json()` 需要回应内容是有效的 JSON，否则会产生解析错误。

---

## 8. API、JSON、Requests 的区别

| 名称 | 主要作用 |
|---|---|
| API | 提供程序之间的沟通接口 |
| HTTP | 网络通信协议 |
| Requests | Python 发送 HTTP 请求的工具 |
| JSON | 数据交换格式 |
| Server | 接收请求并处理请求的服务器 |
| Database | 储存和管理资料 |

它们经常一起工作。

### 完整流程

```text
Python Program
      |
      v
Requests
      |
      v
HTTP Request
      |
      v
API Server
      |
      v
HTTP Response
      |
      v
JSON Data
      |
      v
Python Dictionary / List
```

---

## 9. API 与未来 AI 开发的关系

以后制作 AI Assistant 时，你会使用 API 调用 AI 模型。

例如：

```text
User 输入问题
      |
      v
Python AI Assistant
      |
      v
Requests / HTTP Client
      |
      v
AI API
      |
      v
AI Model
      |
      v
返回 AI 回答
      |
      v
显示给 User
```

未来会学习：

1. Requests
2. GET / POST
3. JSON API 数据处理
4. API Key
5. Environment Variables（环境变量）
6. Authentication（身份验证）
7. AI API
8. 聊天记录和数据库

---

## 10. 本课重点总结

- API：不同程序之间沟通的接口。
- HTTP / HTTPS：网络通信协议。
- Endpoint：API 的具体访问路径。
- GET：获取资料。
- POST：创建资料。
- PUT：整体更新。
- PATCH：部分更新。
- DELETE：删除资料。
- JSON：常见的数据交换格式。
- Status Code：服务器返回的状态码。
- Requests：Python 用来发送 HTTP 请求的第三方库。

**核心概念：**

API 负责提供接口，Requests 负责发送请求，JSON 经常负责传输数据，Python 负责处理返回结果。
