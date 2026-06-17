# HTTP Client API 快速参考

## client 对象方法

### test(testName, func)
创建测试用例，测试结果显示在 Services 工具窗口的 Tests 选项卡。

```javascript
client.test("测试名称", function() {
    client.assert(condition, "失败消息");
});
```

### assert(condition, message)
断言条件为真，否则抛出异常。

```javascript
client.assert(response.status === 200, "状态码不是 200");
client.assert(response.body.id !== undefined, "缺少 id 字段");
```

### log(text)
输出日志到 Response Handler 选项卡。

```javascript
client.log("当前 Token: " + response.body.token);
```

### exit()
终止脚本执行。

## client.global 对象

### set(varName, varValue)
设置全局变量，可在后续请求中通过 `{{varName}}` 访问。

```javascript
client.global.set("auth_token", response.body.token);
client.global.set("base_url", "https://api.example.com");
```

### get(varName)
获取全局变量值。

```javascript
const token = client.global.get("auth_token");
```

### isEmpty()
检查全局变量存储是否为空。

### clear(varName)
清除指定全局变量。

### clearAll()
清除所有全局变量。

### headers.set(headerName, headerValue)
设置全局请求头，应用于所有后续请求。

```javascript
client.global.headers.set("Authorization", "Bearer " + token);
client.global.headers.set("X-Request-Id", $random.uuid);
```

清除全局请求头：

```javascript
client.global.headers.clear("Authorization", null);
```

## response 对象属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `response.status` | number | HTTP 状态码 |
| `response.body` | object/string/DOM | 响应体（JSON 自动解析为对象，XML 为 DOM Document） |
| `response.headers` | object | 响应头对象 |
| `response.contentType` | object | Content-Type 对象 |
| `response.contentType.mimeType` | string | MIME 类型字符串 |

### response.headers 方法

```javascript
response.headers.valueOf("content-type")     // 获取单个响应头值
response.headers.valuesOf("Set-Cookie")      // 获取同名响应头值数组
```

### response Cookie 方法

```javascript
response.cookies()                           // 获取所有 Cookie
response.cookiesByName("SOCS")               // 按名获取 Cookie 数组
```

### response.body 流式处理

```javascript
response.body.onEachLine((data, unsubscribe) => {
    client.log(data);
    if (shouldStop) unsubscribe();
});

response.body.onEachMessage((message, unsubscribe, output) => {
    const json = JSON.parse(message);
    client.test("消息验证", () => {
        client.assert(json.type !== undefined);
    });
    if (json.done) {
        unsubscribe();
    } else {
        output(JSON.stringify({ reply: "ok" }));
    }
});
```

## request 对象属性

| 属性/方法 | 说明 |
|------|------|
| `request.variables.set(name, value)` | 设置请求级变量 |
| `request.variables.get(name)` | 获取请求级变量 |
| `request.environment.get(name)` | 获取环境变量 |
| `request.iteration()` | 当前循环迭代索引（从 0 开始） |
| `request.templateValue(index)` | 按索引获取当前迭代的模板替换值 |
| `request.body.tryGetSubstituted()` | 获取变量替换后的请求体文本 |

## client.variables 统一访问

```javascript
client.variables.environment   // 环境变量
client.variables.global        // 全局变量
client.variables.file          // 文件内变量
client.variables.request       // 请求级变量
```

## 动态变量完整列表

### 基础动态变量

| 变量 | 说明 |
|------|------|
| `{{$uuid}}` | UUID v4 |
| `{{$random.uuid}}` | UUID v4 |
| `{{$timestamp}}` | UNIX 时间戳 |
| `{{$isoTimestamp}}` | ISO-8601 UTC 时间戳 |
| `{{$randomInt}}` | 0-1000 随机整数 |
| `{{$random.integer()}}` | 0-1000 随机整数 |
| `{{$random.integer(from, to)}}` | 指定范围随机整数 |
| `{{$random.float()}}` | 0-1000 随机浮点数 |
| `{{$random.float(from, to)}}` | 指定范围随机浮点数 |
| `{{$random.alphabetic(length)}}` | 随机字母字符串 |
| `{{$random.alphanumeric(length)}}` | 随机字母数字字符串 |
| `{{$random.hexadecimal(length)}}` | 随机十六进制字符串 |
| `{{$random.email}}` | 随机邮箱地址 |
| `{{$exampleServer}}` | IntelliJ 内置测试服务器 |

### Faker 动态变量

| 类别 | 示例 |
|------|------|
| `$random.address` | `{{$random.address.fullAddress}}` |
| `$random.name` | `{{$random.name.fullName}}` |
| `$random.company` | `{{$random.company.name}}` |
| `$random.internet` | `{{$random.internet.emailAddress}}` |
| `$random.phoneNumber` | `{{$random.phoneNumber.phoneNumber}}` |
| `$random.lorem` | `{{$random.lorem.sentence}}` |
| `$random.commerce` | `{{$random.commerce.productName}}` |
| `$random.finance` | `{{$random.finance.accountName}}` |
| `$random.color` | `{{$random.color.name}}` |
| `$random.business` | `{{$random.business.creditCardNumber}}` |
| `$random.educator` | `{{$random.educator.university}}` |
| `$random.idNumber` | `{{$random.idNumber.valid}}` |

### 本地化 Faker

```
{{$random.locale.name.fullName("fr")}}
{{$random.locale.address.fullAddress("uk", 13)}}
```

### 系统环境变量

```
{{$env.USER}}
{{$env.HOME}}
```

## 加密 API

### SHA-256 哈希

```javascript
const hash = crypto.sha256()
    .updateWithText(request.body.tryGetSubstituted())
    .digest().toHex();
request.variables.set("hash", hash);
```

### HMAC-SHA256 签名

```javascript
const signature = crypto.hmac.sha256()
    .withTextSecret(request.environment.get("secret"))
    .updateWithText(request.body.tryGetSubstituted())
    .digest().toHex();
request.variables.set("signature", signature);
```

## 请求标签

| 标签 | 说明 | 示例 |
|------|------|------|
| `@no-redirect` | 禁用重定向跟随 | `# @no-redirect` |
| `@no-cookie-jar` | 禁用 Cookie 存储 | `# @no-cookie-jar` |
| `@no-log` | 禁用请求日志 | `# @no-log` |
| `@no-auto-encoding` | 禁用自动编码 | `# @no-auto-encoding` |
| `@timeout` | 设置超时（秒） | `# @timeout 600` |
| `@connection-timeout` | 设置连接超时 | `// @connection-timeout 2 m` |

## 响应重定向

| 语法 | 说明 |
|------|------|
| `>> path/file.json` | 保存响应，如存在则加后缀 |
| `>>! path/file.json` | 强制覆盖已有文件 |

预定义路径变量：
- `{{$projectRoot}}` — 项目根目录
- `{{$historyFolder}}` — .idea/httpRequests/ 目录

## CLI 命令参考

```bash
ijhttp [options] <file.http>

# 选项
--env-file <path>          # 公共环境文件路径
--private-env-file <path>  # 私有环境文件路径
--env <name>               # 环境名称
-V key=value               # 传递公共变量
-P key=value               # 传递私有变量
-L <level>                 # 日志级别：HEADERS, VERBOSE
-D                         # Docker 中解析 localhost
--report                   # 生成 JUnit XML 报告
```