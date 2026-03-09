# 通信协议与消息格式

## 协议概述

GoChat 使用 JSON 格式进行客户端与服务器之间的通信。所有消息都包含一个 `msgid` 字段用于标识消息类型。

### 消息类型定义

**文件位置**: [include/public.h](../include/public.h)

```cpp
enum EnMsgType {
    LOGIN_MSG,         // 登录请求
    LOGIN_MSG_ACK,     // 登录响应
    SIGNUP_MSG,        // 注册请求
    SIGNUP_MSG_ACK,    // 注册响应
    ADD_FRIEND_MSG,    // 添加好友请求
    CREATE_GROUP_MSG,  // 创建群组请求
    ADD_GROUP_MSG,     // 加入群组请求
    CHAT_MSG,          // 一对一聊天消息
    GROUP_CHAT_MSG,    // 群聊消息
    UPDATE_MSG,        // 更新用户信息请求
    UPDATE_MSG_ACK,    // 更新用户信息响应
    LOGOUT_MSG,        // 登出请求
    LOGOUT_MSG_ACK     // 登出响应
};
```

---

## 消息格式详解

### 1. 登录 (LOGIN_MSG / LOGIN_MSG_ACK)

#### 请求格式

```json
{
    "msgid": 0,
    "id": 1001,
    "password": "user_password"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 0 (LOGIN_MSG) |
| id | int | 是 | 用户 ID |
| password | string | 是 | 用户密码 |

#### 响应格式 - 成功

```json
{
    "msgid": 1,
    "errid": 0,
    "id": 1001,
    "name": "alice",
    "offlinemsg": [
        "{\"msgid\":8,\"id\":1002,\"name\":\"bob\",\"to\":1001,\"msg\":\"Hello\",\"time\":\"10:30:00\"}"
    ],
    "friends": [
        "{\"id\":1002,\"name\":\"bob\",\"state\":\"online\"}",
        "{\"id\":1003,\"name\":\"charlie\",\"state\":\"offline\"}"
    ],
    "groups": [
        "{\"id\":1,\"groupname\":\"Developers\",\"groupdesc\":\"Dev team\",\"users\":[\"{\\\"id\\\":1001,\\\"name\\\":\\\"alice\\\",\\\"state\\\":\\\"online\\\",\\\"role\\\":\\\"Owner\\\"}\"]}"
    ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| msgid | int | 消息类型，固定为 1 (LOGIN_MSG_ACK) |
| errid | int | 错误码，0 表示成功 |
| id | int | 用户 ID |
| name | string | 用户名 |
| offlinemsg | array | 离线消息列表 (JSON 字符串数组) |
| friends | array | 好友列表 (JSON 字符串数组) |
| groups | array | 群组列表 (JSON 字符串数组) |

#### 响应格式 - 失败

```json
{
    "msgid": 1,
    "errid": 1,
    "errmsg": "Invalid ID or password"
}
```

```json
{
    "msgid": 1,
    "errid": 2,
    "errmsg": "User already login"
}
```

| errid | 说明 |
|-------|------|
| 0 | 登录成功 |
| 1 | 用户名或密码错误 |
| 2 | 用户已登录 |

---

### 2. 注册 (SIGNUP_MSG / SIGNUP_MSG_ACK)

#### 请求格式

```json
{
    "msgid": 2,
    "name": "alice",
    "password": "user_password"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 2 (SIGNUP_MSG) |
| name | string | 是 | 用户名 |
| password | string | 是 | 密码 |

#### 响应格式 - 成功

```json
{
    "msgid": 3,
    "errid": 0,
    "id": 1001
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| msgid | int | 消息类型，固定为 3 (SIGNUP_MSG_ACK) |
| errid | int | 错误码，0 表示成功 |
| id | int | 新创建的用户 ID |

#### 响应格式 - 失败

```json
{
    "msgid": 3,
    "errid": 1,
    "errmsg": "User already exists"
}
```

---

### 3. 添加好友 (ADD_FRIEND_MSG)

#### 请求格式

```json
{
    "msgid": 4,
    "id": 1001,
    "friend": 1002
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 4 (ADD_FRIEND_MSG) |
| id | int | 是 | 当前用户 ID |
| friend | int | 是 | 要添加的好友 ID |

#### 响应

此消息无专门响应，服务器静默处理。

---

### 4. 创建群组 (CREATE_GROUP_MSG)

#### 请求格式

```json
{
    "msgid": 5,
    "id": 1001,
    "groupname": "Developers",
    "groupdesc": "Development team"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 5 (CREATE_GROUP_MSG) |
| id | int | 是 | 创建者用户 ID |
| groupname | string | 是 | 群组名称 |
| groupdesc | string | 是 | 群组描述 |

#### 响应

此消息无专门响应，服务器静默处理。

---

### 5. 加入群组 (ADD_GROUP_MSG)

#### 请求格式

```json
{
    "msgid": 6,
    "id": 1001,
    "groupid": 1
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 6 (ADD_GROUP_MSG) |
| id | int | 是 | 用户 ID |
| groupid | int | 是 | 要加入的群组 ID |

#### 响应

此消息无专门响应，服务器静默处理。

---

### 6. 一对一聊天 (CHAT_MSG)

#### 请求格式

```json
{
    "msgid": 8,
    "id": 1001,
    "name": "alice",
    "to": 1002,
    "msg": "Hello, Bob!",
    "time": "14:30:00"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 8 (CHAT_MSG) |
| id | int | 是 | 发送者 ID |
| name | string | 是 | 发送者名称 |
| to | int | 是 | 接收者 ID |
| msg | string | 是 | 消息内容 |
| time | string | 是 | 发送时间 (HH:MM:SS) |

#### 服务器处理逻辑

```
发送者 ──────► 服务器 ──────► 接收者
                    │
                    ├── 接收者在线 (本服务器) ──► 直接转发
                    ├── 接收者在线 (其他服务器) ──► Redis 发布
                    └── 接收者离线 ──► 存储离线消息
```

---

### 7. 群聊消息 (GROUP_CHAT_MSG)

#### 请求格式

```json
{
    "msgid": 9,
    "id": 1001,
    "name": "alice",
    "groupid": 1,
    "groupname": "Developers",
    "msg": "Hello everyone!",
    "time": "14:30:00"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 9 (GROUP_CHAT_MSG) |
| id | int | 是 | 发送者 ID |
| name | string | 是 | 发送者名称 |
| groupid | int | 是 | 群组 ID |
| groupname | string | 是 | 群组名称 |
| msg | string | 是 | 消息内容 |
| time | string | 是 | 发送时间 |

#### 服务器处理逻辑

```
发送者 ──────► 服务器 ──────► 群成员 1
                    │
                    ├── 在线 (本服务器) ──► 直接转发
                    ├── 在线 (其他服务器) ──► Redis 发布
                    └── 离线 ──► 存储离线消息
```

---

### 8. 更新用户信息 (UPDATE_MSG / UPDATE_MSG_ACK)

#### 请求格式

```json
{
    "msgid": 10,
    "id": 1001
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 10 (UPDATE_MSG) |
| id | int | 是 | 用户 ID |

#### 响应格式

```json
{
    "msgid": 11,
    "id": 1001,
    "name": "alice",
    "friends": [
        "{\"id\":1002,\"name\":\"bob\",\"state\":\"online\"}"
    ],
    "groups": [
        "{\"id\":1,\"groupname\":\"Developers\",\"groupdesc\":\"Dev team\",\"users\":[...]}"
    ]
}
```

---

### 9. 登出 (LOGOUT_MSG / LOGOUT_MSG_ACK)

#### 请求格式

```json
{
    "msgid": 12,
    "id": 1001,
    "name": "alice"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | int | 是 | 消息类型，固定为 12 (LOGOUT_MSG) |
| id | int | 是 | 用户 ID |
| name | string | 是 | 用户名 |

#### 响应格式

```json
{
    "msgid": 13
}
```

---

## 数据结构详解

### User 对象

```json
{
    "id": 1001,
    "name": "alice",
    "state": "online"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 用户 ID |
| name | string | 用户名 |
| state | string | 在线状态 (online/offline) |

### Group 对象

```json
{
    "id": 1,
    "groupname": "Developers",
    "groupdesc": "Development team",
    "users": [
        "{\"id\":1001,\"name\":\"alice\",\"state\":\"online\",\"role\":\"Owner\"}",
        "{\"id\":1002,\"name\":\"bob\",\"state\":\"offline\",\"role\":\"Member\"}"
    ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 群组 ID |
| groupname | string | 群组名称 |
| groupdesc | string | 群组描述 |
| users | array | 群成员列表 (JSON 字符串数组) |

### GroupUser 对象

```json
{
    "id": 1001,
    "name": "alice",
    "state": "online",
    "role": "Owner"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 用户 ID |
| name | string | 用户名 |
| state | string | 在线状态 |
| role | string | 群内角色 (Owner/Admin/Member) |

---

## 消息流程图

### 登录流程

```
Client                                    Server
   │                                        │
   │──── {msgid:0, id:1001, password:"xx"} ─►│
   │                                        │
   │                                        ├── 查询用户信息
   │                                        ├── 验证密码
   │                                        ├── 检查登录状态
   │                                        ├── 记录连接
   │                                        ├── 订阅 Redis 频道
   │                                        ├── 更新在线状态
   │                                        ├── 查询离线消息
   │                                        ├── 查询好友列表
   │                                        └── 查询群组列表
   │                                        │
   │◄─── {msgid:1, errid:0, ...} ───────────│
   │                                        │
```

### 一对一聊天流程

```
Sender          Server              Redis           Receiver
   │              │                   │                │
   │── CHAT_MSG ─►│                   │                │
   │              │                   │                │
   │              ├── 查找接收者连接    │                │
   │              │                   │                │
   │              │ [本服务器在线]      │                │
   │              ├─────────────────────────────────────►│
   │              │                   │                │
   │              │ [其他服务器在线]    │                │
   │              │──── PUBLISH ─────►│                │
   │              │                   │──── 消息 ─────►│
   │              │                   │                │
   │              │ [离线]             │                │
   │              ├── 存储离线消息      │                │
   │              │                   │                │
   │◄── 回显 ─────┤                   │                │
```

---

## 错误码汇总

| 错误码 | 含义 | 适用消息 |
|--------|------|----------|
| 0 | 成功 | 所有响应 |
| 1 | 用户名或密码错误 | LOGIN_MSG_ACK |
| 1 | 用户已存在 | SIGNUP_MSG_ACK |
| 2 | 用户已登录 | LOGIN_MSG_ACK |

---

## 协议设计说明

### 设计特点

1. **JSON 格式**: 易于解析和扩展
2. **消息类型标识**: 通过 `msgid` 区分不同消息类型
3. **嵌套 JSON**: 复杂数据（如好友列表）使用 JSON 字符串数组传输
4. **时间戳**: 聊天消息包含发送时间

### 改进建议

| 问题 | 建议 |
|------|------|
| 无消息校验 | 添加消息签名或校验和 |
| 无版本控制 | 添加协议版本字段 |
| 无压缩 | 大消息考虑压缩传输 |
| 无加密 | 敏感数据加密传输 |
| 嵌套 JSON 解析复杂 | 使用扁平化结构 |

### 扩展新消息类型

1. 在 `public.h` 中添加新的消息类型枚举
2. 在 `ChatService` 构造函数中注册新的处理器
3. 实现处理方法
4. 文档化消息格式
