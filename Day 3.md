# 测试开发实习生面试模拟 — Day 3 学习总结

> 学习主题：HTTP 协议、接口自动化测试、Token 鉴权、Linux 排障、测试理论、Redis 缓存  
> 建议用途：面试前快速复习 + 后续错题回顾

---

## 一、HTTP 协议基础

### 1. HTTP 和 HTTPS 有什么区别？

- **HTTP**：默认明文传输，默认端口是 **80**。
- **HTTPS**：在 HTTP 通信基础上使用 **TLS**，提供加密、身份验证和数据完整性保护，默认端口是 **443**。

记忆：HTTP 80，HTTPS 443。HTTPS 不只是“加密”，还包含服务器身份验证和数据完整性保护。

### 2. GET 和 POST 有什么区别？

| 对比 | GET | POST |
|---|---|---|
| 常见用途 | 获取资源 | 提交数据、创建或处理资源 |
| 参数位置 | 通常放在 URL 查询参数中 | 通常放在请求 Body 中 |
| 缓存 | 通常可以缓存 | 通常不默认缓存 |
| 幂等性 | 按 HTTP 语义应具有幂等性 | 不保证幂等 |
| 数据传输 | 受 URL 长度等因素限制 | 更适合提交较大的数据 |

注意：
- GET 参数通常在 URL 的 Query String 中，不是 Header。
- POST 数据通常放在 Body，但也可以带 URL 参数。
- GET 在技术上并非绝对不能带 Body，只是实际使用和兼容性较差。
- POST 不等于天然安全；是否安全主要取决于 HTTPS、鉴权和服务端设计。

### 3. 常见 HTTP 状态码

| 状态码 | 含义 | 常见场景 |
|---|---|---|
| 200 | OK，请求成功 | 查询成功 |
| 201 | Created，资源创建成功 | 创建订单成功 |
| 301 | 永久重定向 | URL 永久迁移 |
| 400 | Bad Request，请求错误 | 参数格式不正确 |
| 401 | Unauthorized，未通过身份认证 | Token 缺失、无效或过期 |
| 403 | Forbidden，禁止访问 | 已认证但没有权限 |
| 404 | Not Found，资源不存在 | URL 或资源不存在 |
| 500 | Internal Server Error，服务器内部错误 | 服务端未处理异常 |
| 502 | Bad Gateway，网关收到无效上游响应 | 上游服务异常 |
| 504 | Gateway Timeout，网关等待上游超时 | 上游服务响应过慢 |

重点区分：
- **401：身份认证没有通过。**
- **403：身份已识别，但没有访问权限。**
- **HTTP 200 不代表业务一定成功**，还要检查响应体中的业务码和业务数据。

### 4. HTTP 请求由哪些部分组成？

一个常见 HTTP 请求包含：

1. **请求行**：请求方法、URI、HTTP 版本。
2. **请求头（Headers）**：请求的附加信息。
3. **空行**：分隔请求头和请求体。
4. **请求体（Body）**：提交的数据，可选。

示例：

```http
POST /api/login HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123

{
  "username": "admin",
  "password": "123456"
}
```

- `POST /api/login HTTP/1.1`：请求行。
- `Host`、`Content-Type`、`Authorization`：请求头。
- JSON 对象：请求体。
- `Content-Type`：声明请求体的数据格式，例如 `application/json`、`application/x-www-form-urlencoded`、`multipart/form-data`。

---

## 二、Python Requests 接口自动化

### 5. `json=data` 和 `data=data` 有什么区别？

```python
requests.post(url, json=data)
requests.post(url, data=data)
```

当 `data` 是 Python 字典时：

| 参数 | 常见发送格式 | 常见 Content-Type |
|---|---|---|
| `json=data` | 自动序列化为 JSON | `application/json` |
| `data=data` | 表单键值对编码 | `application/x-www-form-urlencoded` |

具体使用哪一种，要根据接口文档要求决定。

### 6. Requests 常用响应属性和方法

```python
response.status_code  # 获取 HTTP 状态码
response.json()       # 将响应 JSON 解析为 Python 对象
response.text         # 获取响应文本
response.headers      # 获取响应头
```

`response.json()` 返回的可能是字典、列表等 Python 对象，不一定总是字典。

### 7. 如何设计登录接口断言？

不能只判断 HTTP 状态码，还要检查业务结果。

```python
assert response.status_code == 200

result = response.json()
assert result["code"] == 0
assert result.get("token")
```

如果要验证 Token 是否真的有效，还应使用该 Token 请求一个需要登录的业务接口。

记忆：**HTTP 请求成功 ≠ 业务执行成功 ≠ 测试目标达成。**

---

## 三、Cookie、Session 和 Token

### 8. 三者分别是什么？

| 概念 | 本质 | 常见作用 |
|---|---|---|
| Cookie | 客户端保存和传递少量数据的机制 | 保存 Session ID、Token、偏好设置等 |
| Session | 服务端会话管理机制 | 保存用户会话状态 |
| Token | 身份认证凭证 | 请求时证明用户身份、承载授权信息 |

### 9. Cookie 和 Session 如何配合？

传统 Cookie + Session 流程：

1. 用户提交账号密码。
2. 服务端验证成功后创建 Session。
3. 服务端生成 Session ID，并通过 `Set-Cookie` 返回给客户端。
4. 客户端保存 Cookie，通常其中包含 Session ID。
5. 后续请求自动携带 Cookie。
6. 服务端根据 Session ID 找到对应 Session，识别用户。

记忆：**Cookie 是载体，Session ID 是凭证，Session 是服务端保存的会话数据。**

Cookie 不只保存 Session ID，也可以保存 Token 或其他数据。

### 10. Token 是否依赖 Session 和 Cookie？

**不依赖。** Token 可以独立使用，客户端可以把它放在 HTTP 请求头中：

```http
Authorization: Bearer abc123
```

JWT 常见声明：

| 字段 | 含义 |
|---|---|
| `iat` | 签发时间 |
| `exp` | 过期时间 |
| `nbf` | 最早生效时间 |

注意：
- Token 通常由服务端签发，客户端保存并在请求时携带。
- JWT 可以在不查询 Session 的情况下进行签名和有效期验证。
- 并非所有 Token 都能无状态验证；不透明 Token 通常需要服务端查询。
- Token 未过期，不代表退出登录后一定仍有效。若要求退出后立即失效，服务端需要撤销、黑名单或其他失效控制机制。

### 11. Token 鉴权测试场景

| 测试场景 | 预期结果 |
|---|---|
| 携带有效 Token | 请求成功 |
| 不携带 Token | 拒绝访问，通常返回 401 |
| Token 为空 | 拒绝访问 |
| Token 被篡改 | 拒绝访问 |
| Token 已过期 | 拒绝访问 |
| Token 有效但权限不足 | 通常返回 403 |
| 退出登录后使用旧 Token | 若要求立即失效，应拒绝访问 |
| A 用户访问 B 用户的私有数据 | 拒绝越权访问 |

---

## 四、接口异常与超时定位

### 12. 接口偶尔返回 500，如何排查？

可能原因：
- 服务端代码异常或未捕获异常。
- 数据库慢查询、死锁、连接池耗尽。
- Redis 或第三方服务异常。
- 高并发导致线程池、连接池或系统资源不足。
- 下游服务调用超时。

建议排查顺序：

1. **客户端**：记录请求 URL、参数、请求头、时间、响应和 Request ID。
2. **网关**：检查转发、超时和网关日志。
3. **服务端**：根据 Request ID 查找异常日志和调用堆栈。
4. **依赖服务**：检查数据库、Redis、第三方接口。
5. **系统资源**：检查 CPU、内存、线程池、连接池。

提高复现概率：
- 重复发送相同请求。
- 使用 JMeter 增加并发和持续时间。
- 模拟弱网、依赖服务超时等异常条件。
- 保留请求参数、时间戳、日志和环境信息。

### 13. 只有一个接口超时，其他接口正常，还可能是网络问题吗？

**可能，但公共网络故障的优先级相对较低。**

优先排查：
- 该接口独有的业务逻辑。
- 数据库慢查询或锁等待。
- 该接口调用的下游服务。
- 独立的网关路由或网络链路。
- 接口独有的线程池、连接池资源问题。

其他接口正常只能说明公共链路大概率正常，不能完全排除该接口访问的独立下游网络异常。

---

## 五、Linux 日志与故障排查命令

### 14. 常用日志命令

| 需求 | 命令 |
|---|---|
| 查看最后 100 行 | `tail -n 100 server.log` |
| 实时监控日志 | `tail -f server.log` |
| 搜索 ERROR | `grep "ERROR" server.log` |
| 查看匹配行前后各 5 行 | `grep -C 5 "ERROR" server.log` |
| 只显示匹配行及后 5 行 | `grep -A 5 "ERROR" server.log` |
| 只显示匹配行及前 5 行 | `grep -B 5 "ERROR" server.log` |
| 忽略大小写 | `grep -i "error" server.log` |
| 显示行号 | `grep -n "ERROR" server.log` |

实时查看新增 ERROR：

```bash
tail -f server.log | grep "ERROR"
```

管道符 `|` 会把前一个命令的输出传给后一个命令。

### 15. 端口被占用如何排查？

错误示例：

```text
OSError: [Errno 98] Address already in use
```

含义：程序要绑定的端口已经被其他进程占用。

查看 8000 端口：

```bash
sudo ss -lntp 'sport = :8000'
```

终止进程：

```bash
kill PID       # 发送 SIGTERM，允许进程正常清理
kill -9 PID    # 发送 SIGKILL，强制终止
```

优先使用 `kill PID`，确认无法正常退出时再考虑 `kill -9`。

### 16. Linux 性能和资源排查命令

| 排查内容 | 命令 |
|---|---|
| 实时查看进程资源 | `top` |
| 按 CPU 使用率排序查看进程 | `ps aux --sort=-%cpu \| head -10` |
| 查看指定进程的线程 | `top -H -p PID` |
| 查看内存 | `free -h` |
| 查看磁盘空间 | `df -h` |
| 查看进程 | `ps aux` |
| 查看 TCP 监听端口 | `ss -lntp` |
| 测试网络连通性 | `ping host` |
| 发送 HTTP 请求 | `curl URL` |

CPU 高、接口变慢时：
1. 用 `top` 或 `ps` 找到高 CPU 进程。
2. 用 `top -H -p PID` 查看该进程内的线程。
3. 结合应用日志、线程堆栈和性能分析工具定位代码。

---

## 六、测试理论与 Bug 管理

### 17. Bug 生命周期

常见流程：

**发现/新建 → 分配 → 修复中 → 已修复 → 回归验证 → 关闭**

- 回归验证失败：重新打开原 Bug（Reopen），补充证据并交给开发继续修复。
- 如果发现的是另一个独立问题：新建 Bug。
- Bug 与需求是否一致有争议时，结合需求文档、复现证据和产品确认结果处理。

### 18. Severity 和 Priority 的区别

| 概念 | 含义 |
|---|---|
| Severity（严重程度） | Bug 对功能、数据和业务造成的影响程度 |
| Priority（修复优先级） | Bug 应该多快被修复 |

例如：
- 支付功能崩溃：严重程度高，通常优先级也高。
- 首页公司名称写错：严重程度低，但如果马上要发布，修复优先级可能很高。

记忆：**严重程度看影响，修复优先级看紧迫性。**

### 19. 等价类划分法

将输入数据划分为若干有效等价类和无效等价类，从每类中选取代表性数据测试，以减少冗余用例。

示例：用户名要求长度 6～18 位，只允许英文字母和数字，不能为空。

| 等价类 | 示例 | 预期结果 |
|---|---|---|
| 有效：纯数字 | `12345678` | 通过 |
| 有效：纯字母 | `abcdefgh` | 通过 |
| 有效：字母数字组合 | `zxj1245678` | 通过 |
| 无效：包含特殊字符 | `@12345678` | 拒绝 |
| 无效：空字符串 | `""` | 拒绝 |
| 无效：包含中文 | `汉字12345678` | 拒绝 |
| 无效：包含空格 | `123 45678` | 拒绝 |

边界值分析已掌握，本次不重复展开。

---

## 七、Redis 缓存

### 20. 为什么使用 Redis，而不是每次直接查询 MySQL？

Redis 通常基于内存存储，读取速度快。将热点数据放入缓存，可以减少数据库访问次数、降低数据库压力并改善响应速度。

### 21. Redis 和 MySQL 数据不一致怎么办？

常见 Cache Aside（旁路缓存）模式：

**读取：**
1. 先查询 Redis。
2. 命中则直接返回。
3. 未命中则查询 MySQL。
4. 将查询结果写入 Redis，再返回。

**更新：**
1. 更新 MySQL。
2. 数据库更新成功后删除对应 Redis 缓存。
3. 后续请求缓存未命中，再从 MySQL 读取最新数据并重建缓存。

可以配合 TTL、删除失败重试、消息队列或补偿机制降低不一致风险。

注意：该模式通常追求最终一致性，不能保证所有并发时刻都绝对一致；加锁也不能单独解决 Redis 与 MySQL 的一致性问题。

### 22. 缓存穿透、击穿、雪崩

| 问题 | 含义 | 常见解决方案 |
|---|---|---|
| 缓存穿透 | 查询的数据在缓存和数据库中都不存在 | 缓存空值、布隆过滤器、参数校验 |
| 缓存击穿 | 一个热点 Key 过期，大量请求同时访问数据库 | 互斥锁、逻辑过期、提前刷新 |
| 缓存雪崩 | 大量 Key 同时过期，或缓存服务整体不可用 | TTL 随机化、高可用、限流、降级 |

记忆：
- 穿透：查不存在的数据。
- 击穿：单个热点 Key 失效。
- 雪崩：大量缓存同时失效。

### 23. Redis 的 Key、Value 和 TTL 是什么？

Redis 使用 Key-Value 结构：

```text
Key:   product:1001
Value: {"name": "手机", "price": 3999}
TTL:   60 秒
```

- **Key**：键，用来定位一条缓存数据。
- **Value**：值，保存实际数据。
- **TTL**：剩余有效时间。

常用命令：

```redis
SET product:1001 3999
GET product:1001
EXPIRE product:1001 60
TTL product:1001
EXISTS product:1001
DEL product:1001
```

Key 过期只表示缓存数据失效，不代表 MySQL 中的原始数据被删除。

### 24. Redis Key 和 MySQL 索引有什么区别？

| 概念 | 作用 |
|---|---|
| Redis Key | 标识并定位 Redis 中的 Value |
| MySQL 主键 | 唯一标识表中的一行数据，并建立主键索引 |
| MySQL 普通索引 | 辅助数据库快速查找数据 |

MySQL InnoDB 通常使用 B+ 树组织索引；Redis 普通 Key 查找通常通过哈希表实现，平均查找时间复杂度为 O(1)。

记忆：
- Key：数据的名字。
- 主键：数据的唯一标识。
- 索引：帮助数据库更快查找数据的结构。

---

## 八、待补充学习内容

### 25. MySQL 事务与 ACID

本次已经开始学习转账事务场景，但尚未完成作答，列入后续学习：

- 什么是数据库事务？
- 为什么转账操作需要事务？
- ACID 四大特性分别是什么？
  - Atomicity：原子性
  - Consistency：一致性
  - Isolation：隔离性
  - Durability：持久性
- 如何设计转账接口的事务测试？

---

## 九、Day 3 自我评估

### 已有基础
- HTTP 和 HTTPS 的基本区别。
- GET、POST 的基本用途。
- HTTP 请求结构。
- Bug 生命周期基本流程。
- 等价类划分与边界值分析。
- Cookie、Session、Token 的基本概念。

### 需要重点加强
- HTTP 状态码，尤其是 401、403、502、504。
- Requests 的 `json`、`data` 和断言写法。
- Token 鉴权测试场景。
- Linux 日志、端口和进程排查命令。
- 500、接口超时的系统化定位。
- Redis 穿透、击穿、雪崩及缓存一致性。
- MySQL 事务和 ACID。

### 建议复习顺序

1. HTTP 状态码与请求结构。
2. Requests 接口自动化与断言。
3. Token 鉴权测试。
4. Linux 日志与进程排查。
5. Redis 缓存问题。
6. MySQL 事务与 ACID。

**Day 3 核心目标：** 不仅能解释概念，还要能够结合接口请求、服务端日志、数据库和缓存，说明如何设计测试、定位问题并验证修复。
