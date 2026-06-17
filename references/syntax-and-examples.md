# HTTP Client 语法与示例

## GET 请求

```
### 简单 GET
GET https://example.com/api/users

### 带查询参数（换行缩进）
GET https://example.com/api/users
    ?page=1
    &size=20
    &sort=name

### 带请求头
GET https://example.com/api/users
Accept: application/json
Authorization: Bearer {{token}}

### 禁用重定向
# @no-redirect
GET https://example.com/status/301

### 禁用 Cookie
# @no-cookie-jar
GET https://example.com/cookies

### 禁用编码
# @no-auto-encoding
GET https://example.com/api?value=@+$!

### 设置超时
# @timeout 600
GET https://example.com/slow-api

### 禁用日志
# @no-log
GET https://example.com/sensitive-api
```

## POST 请求

```
### JSON 请求体
POST https://example.com/api/users
Content-Type: application/json

{
  "name": "John",
  "email": "john@example.com"
}

### 表单请求体
POST https://example.com/api/login
Content-Type: application/x-www-form-urlencoded

username = admin &
password = secret

### multipart/form-data 上传文件
POST https://example.com/api/upload
Content-Type: multipart/form-data; boundary=Boundary

--Boundary
Content-Disposition: form-data; name="field1"

text content
--Boundary
Content-Disposition: form-data; name="file"; filename="data.json"
Content-Type: application/json

< ./data.json
--Boundary--

### 从文件读取请求体
POST https://example.com/api/import
Content-Type: application/json

< ./request-body.json
```

## GraphQL 请求

```
### 简单查询
GRAPHQL http://localhost:8080/graphql

query {
    getUser(userName: "Alice") {
        name
        email
    }
}

### 带变量的查询
GRAPHQL http://localhost:8080/graphql

query getUser($name: String) {
    getUser(userName: $name) {
        name
        email
    }
}

{
    "name": "Alice"
}

### 通过 WebSocket 的 GraphQL
GRAPHQL ws://localhost:8080/graphql-ws

subscription {
    newComments {
        text
        by
    }
}
```

## WebSocket 请求

```
### 简单 WebSocket
WEBSOCKET ws://localhost:8080/ws

### 带客户端消息
WEBSOCKET ws://localhost:8080/ws
Content-Type: application/json

===
{
  "message": "Hello, server!"
}
=== wait-for-server
{
  "message": "After server response"
}
```

## 认证请求

```
### Basic 认证
GET https://example.com/api/protected
Authorization: Basic username password

### Basic 认证（变量）
GET https://example.com/api/protected
Authorization: Basic {{username}} {{password}}

### Digest 认证
GET https://example.com/api/protected
Authorization: Digest username password

### Bearer Token（先获取再使用）
### 步骤1: 获取 Token
POST https://example.com/auth/token
Content-Type: application/json

{
  "username": "admin",
  "password": "secret"
}

> {% client.global.set("auth_token", response.body.token); %}

### 步骤2: 使用 Token
GET https://example.com/api/protected
Authorization: Bearer {{auth_token}}
```

## 变量系统

### 文件内变量

```
@host = http://localhost:8080
@api = {{host}}/api/v1
@token = my-secret-token

### 使用文件变量
GET {{api}}/users
Authorization: Bearer {{token}}
```

### 环境变量

创建 `http-client.env.json`：

```json
{
  "development": {
    "host": "http://localhost:8080",
    "username": "dev-user"
  },
  "production": {
    "host": "https://api.example.com",
    "username": "prod-user"
  }
}
```

创建 `http-client.private.env.json`（敏感信息，不提交到 Git）：

```json
{
  "development": {
    "password": "dev-password"
  },
  "production": {
    "password": "prod-password"
  }
}
```

### 动态变量

```
### 内置动态变量
GET https://example.com/api/anything
    ?id={{$random.uuid}}
    &ts={{$timestamp}}
    &iso={{$isoTimestamp}}
    &num={{$random.integer(1, 100)}}
    &email={{$random.email}}
```

常用动态变量：
- `$uuid` / `$random.uuid` — UUID v4
- `$timestamp` — UNIX 时间戳
- `$isoTimestamp` — ISO-8601 时间戳
- `$randomInt` — 0-1000 随机整数
- `$random.integer(from, to)` — 指定范围随机整数
- `$random.float(from, to)` — 指定范围随机浮点数
- `$random.alphabetic(length)` — 随机字母
- `$random.alphanumeric(length)` — 随机字母数字
- `$random.hexadecimal(length)` — 随机十六进制
- `$random.email` — 随机邮箱
- `$random.address` / `$random.name` / `$random.company` 等 — Faker 数据
- `$random.locale.name.fullName("fr")` — 本地化随机数据
- `$env.VAR_NAME` — 系统环境变量

### 请求级变量（Per-request）

```
< {%
    request.variables.set("firstname", "John")
    request.variables.set("clients", [
        {"id": 1, "name": "Alice"},
        {"id": 2, "name": "Bob"}
    ])
%}
POST https://example.com/api/users
Content-Type: application/json

{
    "name": "{{firstname}}"
}
```

## 脚本系统

### Pre-request 脚本

在请求之前执行，用于设置变量、修改请求：

```
< {%
    request.variables.set("timestamp", Date.now().toString())
    request.variables.set("hash", crypto.sha256()
        .updateWithText(request.body.tryGetSubstituted())
        .digest().toHex())
%}
POST https://example.com/api/data
X-Hash: {{hash}}
Content-Type: application/json

{
  "data": "value"
}
```

### Response Handler 脚本

在收到响应后执行，用于断言测试和提取数据：

```
GET https://example.com/api/users
> {%
    client.test("请求成功", function() {
        client.assert(response.status === 200, "状态码不是 200");
    });

    client.test("返回 JSON", function() {
        var type = response.contentType.mimeType;
        client.assert(type === "application/json", "期望 application/json，实际 " + type);
    });

    client.test("包含用户列表", function() {
        client.assert(response.body.hasOwnProperty("users"), "响应中缺少 users 字段");
    });
%}
```

### 从外部文件引用脚本

```
GET https://example.com/api/test
> ./scripts/response-handler.js

< ./scripts/pre-request.js
POST https://example.com/api/data
```

### 共享脚本模块

在文件顶部声明公共导入：

```
={%
    import {hello} from './logging.js';
%}

### 使用导入的模块
< {%
    hello('Hello from pre-request script')
%}
GET https://example.com/api/data

> {%
    hello('Hello from response script')
%}
```

## 循环请求

使用集合变量实现数据驱动测试：

```
< {%
    request.variables.set("clients", [
        {"id": 1, "firstName": "George", "lastName": "Franklin", "balance": 100},
        {"id": 2, "firstName": "John", "lastName": "Doe", "balance": 1500},
        {"id": 3, "firstName": "Eduardo", "lastName": "Rodriquez", "balance": 10}
    ])
%}

POST https://example.com/api/clients
Content-Type: application/json

{
    "clientId": {{$.clients..id}},
    "firstName": "{{$.clients..firstName}}",
    "lastName": "{{$.clients..lastName}}",
    "balance": "{{$.clients..balance}}"
}

> {%
    let current = request.variables.get("clients")[request.iteration()]
    client.test(`账户 ${current.lastName} 余额为 ${current.balance}`, () => {
        let responseBalance = jsonPath(response.body, "$.json.balance")
        client.assert(responseBalance == current.balance)
    })
%}
```

## 文件导入与运行

### 导入其他 .http 文件

```
import get-requests.http
import requests-with-loop.http
```

### 运行其他文件中的请求

```
### 运行整个文件
run get-requests.http

### 运行并覆盖变量
run get-requests.http (@show_env = 3)

### 运行指定名称的请求
run #Request with Loop Support, variables from request

### 运行指定名称并覆盖变量
run #GET request with environment variables (@show_env = 12)
```

## 响应重定向

```
### 保存响应到文件（如存在则加后缀）
GET https://example.com/api/data
>> {{$historyFolder}}/my-response.json

### 强制覆盖已有文件
GET https://example.com/api/data
>>! {{$historyFolder}}/my-forced-response.json
```

## 加密签名

```
### SHA-256 哈希
< {%
    const hash = crypto.sha256()
        .updateWithText(request.body.tryGetSubstituted())
        .digest().toHex();
    request.variables.set("hash", hash)
%}
POST https://example.com/api/data
X-My-Hash: {{hash}}

### HMAC-SHA256 签名
< {%
    const signature = crypto.hmac.sha256()
        .withTextSecret(request.environment.get("secret"))
        .updateWithText(request.body.tryGetSubstituted())
        .digest().toHex();
    request.variables.set("signature", signature)
%}
POST https://example.com/api/data
X-My-Signature: {{signature}}
```

## WebSocket 脚本

```
WEBSOCKET ws://localhost:8080/ws
Content-Type: application/json

{
    "message": "Beginning message"
}

> {%
    var i = 0
    response.body.onEachMessage((message, unsubscribe, output) => {
        i++
        const jsonMessage = JSON.parse(message)
        client.test("服务器返回 JSON 含 message 属性: " + i, () => {
            client.assert(jsonMessage.message !== undefined)
        })
        if (jsonMessage.message.includes("finish")) {
            unsubscribe()
            return
        }
        if (i === 5) {
            output(JSON.stringify({ message: "finish" }))
        } else {
            output(JSON.stringify({ message: "来自脚本的消息: " + i }))
        }
    })
%}
```

## 事件流处理

```
GET localhost/stocks/subscribe?symbol=GOLD
> {%
    var updatesCount = 0
    response.body.onEachLine(
        (symbolUpdate, unsubscribe) => {
            updatesCount++
            client.log(symbolUpdate.pricePresentation)
            if (updatesCount > 10) {
                unsubscribe()
                return
            }
            client.test("价格测试 " + updatesCount, () => {
                client.assert(symbolUpdate.lastPrice >= 45, "价格必须 >= 45")
            })
        }
    )
%}
```

## XML 响应处理

```
GET https://www.w3schools.com/xml/simple.xml
> {%
    client.test("第一个食物是 Belgian Waffles", () => {
        const foods = response.body.getElementsByTagName("food")
        client.assert(foods.length > 0, "没有找到 food 元素")
        const firstFood = foods[0]
        const name = firstFood.getElementsByTagName("name")[0].textContent.trim()
        const calories = firstFood.getElementsByTagName("calories")[0].textContent.trim()
        client.assert(name === "Belgian Waffles", "意外的食物名: " + name)
        client.assert(calories === "650", "意外的卡路里: " + calories)
    })
%}
```

## CLI 运行

```bash
# 运行 .http 文件
ijhttp myrequest.http

# 指定环境
ijhttp --env-file http-client.env.json --env dev rest-api.http

# 传递变量
ijhttp -V host=localhost:8080 -V planet=tatooine rest-api.http

# 私有变量
ijhttp -P password=mypassword123 -P user=johndoe rest-api.http

# 日志级别
ijhttp -L HEADERS rest-api.http
ijhttp -L VERBOSE rest-api.http

# 生成 JUnit XML 报告
ijhttp test.http --report
```

## 完整测试示例

以下是一个典型的 API 测试流程：

```
@host = http://localhost:8080
@api = {{host}}/api/v1

### 清理全局变量
< {%
    client.global.clearAll()
%}
GET {{host}}/health

> {%
    client.test("服务健康检查", () => {
        client.assert(response.status === 200, "服务不可用")
    })
%}

### 登录获取 Token
# @name login
POST {{host}}/auth/login
Content-Type: application/json

{
    "username": "admin",
    "password": "admin123"
}

> {%
    client.test("登录成功", () => {
        client.assert(response.status === 200, "登录失败")
        client.assert(response.body.token !== undefined, "未返回 token")
    })
    client.global.set("auth_token", response.body.token)
%}

### 创建资源
# @name createResource
POST {{api}}/resources
Content-Type: application/json
Authorization: Bearer {{auth_token}}

{
    "name": "Test Resource",
    "type": "test"
}

> {%
    client.test("创建资源成功", () => {
        client.assert(response.status === 201, "创建失败，状态码: " + response.status)
        client.assert(response.body.id !== undefined, "未返回资源 ID")
    })
    client.global.set("resource_id", response.body.id)
%}

### 查询资源
# @name getResource
GET {{api}}/resources/{{resource_id}}
Authorization: Bearer {{auth_token}}

> {%
    client.test("查询资源成功", () => {
        client.assert(response.status === 200, "查询失败")
        client.assert(response.body.name === "Test Resource", "资源名称不匹配")
    })
%}

### 更新资源
# @name updateResource
PUT {{api}}/resources/{{resource_id}}
Content-Type: application/json
Authorization: Bearer {{auth_token}}

{
    "name": "Updated Resource",
    "type": "test"
}

> {%
    client.test("更新资源成功", () => {
        client.assert(response.status === 200, "更新失败")
        client.assert(response.body.name === "Updated Resource", "更新后名称不匹配")
    })
%}

### 删除资源
# @name deleteResource
DELETE {{api}}/resources/{{resource_id}}
Authorization: Bearer {{auth_token}}

> {%
    client.test("删除资源成功", () => {
        client.assert(response.status === 204, "删除失败")
    })
%}

### 验证资源已删除
# @name verifyDeleted
GET {{api}}/resources/{{resource_id}}
Authorization: Bearer {{auth_token}}

> {%
    client.test("资源已删除", () => {
        client.assert(response.status === 404, "资源未被正确删除")
    })
%}
```