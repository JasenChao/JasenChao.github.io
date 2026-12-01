---
layout: post
title: RESTful API
tags: [Backend, API]
categories: 文章
---

* TOC
{:toc}

# RESTful API

## 1. REST 六大约束

| 约束 | 要点 |
|---|---|
| 客户端-服务器 | 前后端分离，接口独立演进 |
| 无状态 | 每个请求自带认证/参数，服务端不存会话上下文 |
| 可缓存 | 响应标明 Cache-Control、ETag 等 |
| 统一接口 | 资源标识 + HTTP 方法 + 自描述消息 + HATEOAS |
| 分层系统 | 网关、代理、负载均衡对客户端透明 |
| 按需代码（可选） | 服务端可下发可执行代码 |

> 成熟度：Level 0 全 POST → Level 1 资源 URI → Level 2 正确用 HTTP 方法/状态码 → Level 3 HATEOAS。多数 API 在 Level 2。

---

## 2. HTTP 方法总表

| 方法 | 语义 | 安全 | 幂等 | 可缓存 | 典型用途 |
|---|---|---:|---:|---:|---|
| GET | 获取资源 | 是 | 是 | 是 | 查询、列表、详情 |
| HEAD | 同 GET 但无响应体 | 是 | 是 | 是 | 检查存在、取元信息 |
| POST | 创建/提交/处理 | 否 | 否 | 一般否 | 创建、非幂等操作 |
| PUT | 全量替换资源 | 否 | 是 | 一般否 | 替换/创建指定 URI 资源 |
| PATCH | 部分更新 | 否 | 不一定 | 一般否 | 局部更新 |
| DELETE | 删除资源 | 否 | 是 | 一般否 | 删除 |
| OPTIONS | 查支持方法/CORS 预检 | 是 | 是 | 否 | 预检、Allow |
| TRACE | 回显请求诊断 | 是 | 是 | 否 | 少用，常禁用 |
| CONNECT | 建立隧道 | 否 | 否 | 否 | HTTPS 代理 |

**安全**：只读不改状态。  
**幂等**：执行一次和多次，资源副作用相同，响应码可不同。

> 高频：POST 不幂等；PUT 幂等；DELETE 幂等；PATCH 不一定幂等；GET/HEAD/OPTIONS 安全且幂等。

---

## 3. 方法辨析

### GET vs POST

| 维度 | GET | POST |
|---|---|---|
| 语义 | 查询 | 创建/提交 |
| 安全/幂等 | 安全、幂等 | 不安全、不幂等 |
| 参数 | 通常 query | 通常 body |
| 缓存 | 可缓存 | 默认一般不缓存 |
| 敏感数据 | 不放 URL | 放 body 更好，但仍需 HTTPS |
| 长度限制 | 浏览器/服务器限制，非 HTTP 规范 | body 一般更大 |

### PUT vs POST

| 维度 | PUT | POST |
|---|---|---|
| URI | 客户端知道目标 URI | 通常提交到集合 |
| 语义 | 全量替换/创建指定资源 | 创建新资源/处理 |
| 幂等 | 是 | 否 |
| 重复请求 | 结果一致 | 可能重复创建 |

### PUT vs PATCH

| 维度 | PUT | PATCH |
|---|---|---|
| 更新 | 全量替换 | 部分更新 |
| 幂等 | 是 | 不一定 |
| 风险 | 漏字段可能被置空 | 补丁语义要明确 |

---

## 4. 状态码速查

| 码 | 含义 | 场景 |
|---|---|---|
| 200 | OK | 成功返回内容 |
| 201 | Created | POST 创建成功，配 Location |
| 202 | Accepted | 异步任务已接受 |
| 204 | No Content | 成功无响应体，DELETE/PUT/PATCH |
| 206 | Partial Content | Range/断点续传 |
| 301/308 | 永久重定向 | 308 保持方法 |
| 302/307 | 临时重定向 | 307 保持方法 |
| 304 | Not Modified | 条件缓存命中 |
| 400 | Bad Request | 语法/格式错误 |
| 401 | Unauthorized | 未认证/Token 无效 |
| 403 | Forbidden | 已认证但无权限 |
| 404 | Not Found | 资源不存在 |
| 405 | Method Not Allowed | 方法不允许，配 Allow |
| 409 | Conflict | 唯一键/状态/版本冲突 |
| 412 | Precondition Failed | If-Match 失败 |
| 415 | Unsupported Media Type | Content-Type 不支持 |
| 422 | Unprocessable Entity | 格式对但业务校验失败 |
| 428 | Precondition Required | 强制条件请求 |
| 429 | Too Many Requests | 限流，配 Retry-After |
| 500 | Internal Server Error | 未捕获异常 |
| 502 | Bad Gateway | 上游无效响应 |
| 503 | Service Unavailable | 维护/过载，配 Retry-After |
| 504 | Gateway Timeout | 上游超时 |

**辨析**：401 未认证 vs 403 无权限；400 语法错 vs 422 语义错；404 不存在 vs 410 永久删除；409 冲突；412 条件失败；429 限流。

---

## 5. URI 设计规范

- 用名词表示资源：/users、/orders
- 资源用复数：/users/123
- 层级表关系：/users/123/orders
- 用 HTTP 方法表动作，不用 URI 动词：
  - 好：DELETE /users/123
  - 差：POST /deleteUser
- 小写 + 连字符：/user-profiles
- 查询参数用于过滤/排序/分页/字段选择
- 避免文件扩展名：/users/123 而非 /users/123.json

常用示例：

    GET    /users              列表
    GET    /users/123          详情
    POST   /users              创建
    PUT    /users/123          全量替换
    PATCH  /users/123          部分更新
    DELETE /users/123          删除
    GET    /users/123/orders   子资源
    GET    /orders?status=paid&sort=-created_at&page=1&size=20

动作型例外：POST /orders/123/cancel、POST /payments/123/refund，要克制。

---

## 6. 分页/排序/过滤

- 普通分页：/users?page=1&size=20
- Offset 分页：/users?offset=0&limit=20
- Cursor 分页：/users?cursor=abc123&limit=20
- 排序：/users?sort=created_at,-name
- 字段选择：/users?fields=id,name,email
- 搜索：/users?q=tom

Offset 分页：简单可跳页，深分页慢，数据变动可能重复/遗漏。  
Cursor 分页：稳定性能好，不能随意跳页。  
响应建议：items、page、size、total、next、has_more。

---

## 7. 内容协商与版本

| 头 | 作用 |
|---|---|
| Content-Type | 请求体类型 |
| Accept | 期望响应类型 |
| Accept-Language | 期望语言 |
| Accept-Encoding | 期望压缩 |

常见类型：application/json、application/problem+json、application/json-patch+json、application/merge-patch+json、multipart/form-data。

版本方式：
- URI：/v1/users，简单常用
- Header：Accept: application/vnd.company.v1+json，更 REST
- Query：?version=1，不推荐

---

## 8. 缓存与条件请求

常用缓存头：

    Cache-Control: public, max-age=3600
    Cache-Control: private, max-age=60
    Cache-Control: no-store
    Cache-Control: no-cache
    ETag: "etag-abc"
    Last-Modified: Wed, 21 Oct 2025 07:28:00 GMT

条件 GET：

    GET /users/123
    If-None-Match: "etag-abc"

- 命中：304 Not Modified
- 未命中：200 OK

条件更新/乐观锁：

    PUT /users/123
    If-Match: "etag-abc"

- 不匹配：412 Precondition Failed
- 强制带条件：428 Precondition Required

---

## 9. 幂等性设计

为什么需要：超时重试、消息重复、用户重复点击可能导致重复创建/扣款。

方案：
- Idempotency-Key + 去重表/Redis
- 数据库唯一索引
- 乐观锁 version
- 状态机只允许合法迁移
- 分布式锁 + 结果缓存
- 消息队列消费去重

示例：

    POST /payments
    Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

服务端：查 key → 未处理则加锁执行并记录结果 → 已处理直接返回首次结果。key 要有过期时间和作用域。

---

## 10. 错误响应

推荐 RFC 7807：

    Content-Type: application/problem+json

    {
      "type": "https://example.com/problems/validation-error",
      "title": "Validation Error",
      "status": 422,
      "detail": "email 格式不正确",
      "instance": "/users",
      "errors": [{"field": "email", "message": "格式不正确"}]
    }

原则：用正确状态码；错误体含机器可读 code + 人类可读 message；不暴露堆栈/SQL/内网 IP；带 X-Request-Id。

---

## 11. 认证授权与安全

| 方式 | 要点 |
|---|---|
| Basic Auth | Base64 用户名密码，必须 HTTPS |
| Bearer Token | Authorization: Bearer token |
| JWT | 自包含，注意过期、签名、撤销 |
| OAuth2 | 授权框架，常配 JWT |
| API Key | 放 Header 优于 Query |
| Session Cookie | 注意 CSRF、SameSite |

- 认证：你是谁；授权：你能做什么。
- 401 未认证；403 无权限。
- 资源级权限必须校验，防水平/垂直越权。

安全要点：全站 HTTPS；敏感信息不放 URL；写操作防 CSRF；防 XSS/SQL 注入；输入校验；输出脱敏；限流防重放；CORS 不随意 * 配凭证；文件上传校验。

---

## 12. CORS

预检请求：

    OPTIONS /api/users
    Origin: https://a.com
    Access-Control-Request-Method: POST
    Access-Control-Request-Headers: content-type,authorization

响应：

    Access-Control-Allow-Origin: https://a.com
    Access-Control-Allow-Methods: GET,POST,PUT,DELETE
    Access-Control-Allow-Headers: Content-Type,Authorization
    Access-Control-Max-Age: 86400

带 Cookie：

    Access-Control-Allow-Credentials: true

此时 Allow-Origin 不能是 *。

---

## 13. 高频面试速答

**RESTful 特点**：资源导向、HTTP 方法表操作、无状态、可缓存、统一接口、分层、自描述。

**PUT 和 POST**：PUT 幂等、全量替换已知 URI；POST 不幂等、通常向集合创建。

**PATCH 和 PUT**：PUT 全量替换且幂等；PATCH 局部更新且不一定幂等。

**GET 和 POST**：GET 安全幂等可缓存、参数在 URL；POST 不安全不幂等、数据在 body；GET 长度限制来自实现非规范。

**DELETE 为什么幂等**：多次删除最终都是“不存在”，副作用一致，响应码可不同。

**401 vs 403**：未认证 vs 已认证无权限。

**400 vs 422**：语法/格式错 vs 业务语义校验失败。

**如何分页**：普通用 page/size 或 offset/limit；大数据/稳定排序用 cursor；响应带 total/next/has_more。

**如何保证幂等**：幂等键+去重表、唯一索引、乐观锁、状态机、分布式锁、消息去重。

**如何版本管理**：URI 版本最常用；Header 版本更 REST；Query 版本不推荐。

**创建返回什么**：201 Created + Location: /users/123。

**乐观锁**：资源带 version 或 ETag；更新校验 If-Match 或 WHERE version=?；失败 409/412。

**什么是无状态**：服务端不保存会话上下文，每请求自带认证和参数；不等于不能用数据库。

**REST 必须 JSON/HTTP 吗**：不必须；REST 是架构风格，JSON/HTTP 只是常用实现。

**常见设计错误**：URI 用动词、全用 POST、全返回 200、GET 有副作用、PUT 做局部更新、返回裸数组、单复数混用、敏感信息放 URL、错误暴露内部细节、不校验资源归属。

---

## 14. 一页速背

    GET：查，安全、幂等、可缓存
    POST：建/提交，不安全、不幂等
    PUT：全量替换，不安全、幂等
    PATCH：部分更新，不安全、不一定幂等
    DELETE：删，不安全、幂等
    HEAD：同 GET 无 body，安全幂等可缓存
    OPTIONS：查方法/CORS 预检，安全幂等
    TRACE：诊断，少用
    CONNECT：隧道

    201 Created + Location
    204 No Content
    304 Not Modified
    400 格式错
    401 未认证
    403 无权限
    404 不存在
    405 方法不允许 + Allow
    409 冲突
    412 条件失败
    415 媒体类型不支持
    422 语义校验失败
    429 限流 + Retry-After
    500 服务端错
    503 不可用 + Retry-After

    幂等：一次和多次副作用相同
    安全：只读不改状态
    PUT/POST：幂等 vs 非幂等，替换/创建
    PUT/PATCH：全量 vs 局部
    401/403：未认证 vs 无权限
    400/422：语法 vs 语义