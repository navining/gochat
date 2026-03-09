# 服务端模块详解

## 模块概览

服务端代码位于 `src/server/` 和 `include/server/` 目录下，采用分层架构设计：

```
┌─────────────────────────────────────────────────────────────┐
│                      网络层 (Network Layer)                  │
│                         ChatServer                           │
│              基于 muduo 网络库的 TCP 服务                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      业务层 (Service Layer)                  │
│                        ChatService                           │
│              消息分发、业务逻辑处理                            │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   数据访问层     │ │   缓存/消息层    │ │   公共定义层     │
│   (Model)       │ │   (Redis)       │ │   (public.h)    │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## 1. 程序入口 (main.cpp)

**文件位置**: [src/server/main.cpp](../src/server/main.cpp)

### 功能描述

服务端程序入口，负责初始化服务器并启动事件循环。

### 关键代码

```cpp
int main(int argc, char **argv) {
    if (argc < 3) {
        cerr << "Invalid input!\nExample: ./gochat-server 127.0.0.1 8888" << endl;
        exit(-1);
    }

    char *ip = argv[1];
    uint16_t port = atoi(argv[2]);

    signal(SIGINT, resetHandler);  // 注册信号处理

    EventLoop loop;
    InetAddress addr(ip, port);
    ChatServer server(&loop, addr, "GoChat-Server");

    server.start();
    loop.loop();

    return 0;
}
```

### 信号处理

```cpp
void resetHandler(int) {
    ChatService::instance()->reset();  // 将所有用户状态设为离线
    exit(0);
}
```

当服务器收到 `SIGINT` (Ctrl+C) 信号时，会先将所有在线用户状态重置为离线，然后退出程序。

---

## 2. 网络服务层 (ChatServer)

**头文件**: [include/server/ChatServer.h](../include/server/ChatServer.h)  
**源文件**: [src/server/ChatServer.cpp](../src/server/ChatServer.cpp)

### 类定义

```cpp
class ChatServer {
public:
    ChatServer(EventLoop* loop, const InetAddress& listenAddr, const string& nameArg);
    void start();

private:
    TcpServer _server;
    EventLoop* _loop;
    
    void onConnection(const TcpConnectionPtr& conn);
    void onMessage(const TcpConnectionPtr& conn, Buffer* buffer, Timestamp time);
};
```

### 核心职责

| 方法 | 职责 |
|------|------|
| `ChatServer()` | 初始化 TCP 服务器，注册回调函数，设置线程数 |
| `start()` | 启动服务器，重置用户状态 |
| `onConnection()` | 处理连接建立/断开事件 |
| `onMessage()` | 处理接收到的消息，反序列化并分发 |

### 初始化流程

```cpp
ChatServer::ChatServer(EventLoop* loop, const InetAddress& listenAddr, const string& nameArg)
    : _server(loop, listenAddr, nameArg), _loop(loop) {
    _server.setConnectionCallback(bind(&ChatServer::onConnection, this, _1));
    _server.setMessageCallback(bind(&ChatServer::onMessage, this, _1, _2, _3));
    _server.setThreadNum(8);  // 8 个工作线程
}
```

### 消息处理流程

```cpp
void ChatServer::onMessage(const TcpConnectionPtr& conn, Buffer* buffer, Timestamp time) {
    string buf = buffer->retrieveAllAsString();
    json js = json::parse(buf);  // JSON 反序列化
    auto msgHandler = ChatService::instance()->getHandler(js["msgid"].get<int>());
    msgHandler(conn, js, time);  // 调用对应的处理器
}
```

---

## 3. 业务服务层 (ChatService)

**头文件**: [include/server/ChatService.h](../include/server/ChatService.h)  
**源文件**: [src/server/ChatService.cpp](../src/server/ChatService.cpp)

### 类定义

```cpp
using msgHandler = function<void(const TcpConnectionPtr &conn, json &js, Timestamp &time)>;

class ChatService {
public:
    static ChatService* instance();  // 单例模式
    
    msgHandler getHandler(int msgid);
    void login(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void signup(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void chat(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void addFriend(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void createGroup(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void addGroup(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void groupChat(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void logout(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void update(const TcpConnectionPtr &conn, json &js, Timestamp &time);
    void clientCloseException(const TcpConnectionPtr &conn);
    void reset();
    void handleRedisMessage(int id, string message);

private:
    ChatService();
    
    unordered_map<int, msgHandler> _msgHandlerMap;      // 消息处理器映射
    unordered_map<int, TcpConnectionPtr> _userConnMap;  // 用户连接映射
    mutex _connMutex;                                   // 连接映射互斥锁
    
    UserModel _userModel;
    OfflineMsgModel _offlineMsgModel;
    FriendModel _friendModel;
    GroupModel _groupModel;
    Redis _redis;
};
```

### 消息处理器注册

在构造函数中注册所有消息处理器：

```cpp
ChatService::ChatService() {
    _msgHandlerMap.insert({LOGIN_MSG, bind(&ChatService::login, this, _1, _2, _3)});
    _msgHandlerMap.insert({SIGNUP_MSG, bind(&ChatService::signup, this, _1, _2, _3)});
    _msgHandlerMap.insert({CHAT_MSG, bind(&ChatService::chat, this, _1, _2, _3)});
    _msgHandlerMap.insert({ADD_FRIEND_MSG, bind(&ChatService::addFriend, this, _1, _2, _3)});
    _msgHandlerMap.insert({CREATE_GROUP_MSG, bind(&ChatService::createGroup, this, _1, _2, _3)});
    _msgHandlerMap.insert({ADD_GROUP_MSG, bind(&ChatService::addGroup, this, _1, _2, _3)});
    _msgHandlerMap.insert({GROUP_CHAT_MSG, bind(&ChatService::groupChat, this, _1, _2, _3)});
    _msgHandlerMap.insert({UPDATE_MSG, bind(&ChatService::update, this, _1, _2, _3)});
    _msgHandlerMap.insert({LOGOUT_MSG, bind(&ChatService::logout, this, _1, _2, _3)});
    
    if (_redis.connect()) {
        _redis.init_notify_handler(bind(&ChatService::handleRedisMessage, this, _1, _2));
    }
}
```

### 核心业务方法详解

#### 3.1 登录处理 (login)

```cpp
void ChatService::login(const TcpConnectionPtr& conn, json& js, Timestamp& time) {
    int id = js["id"].get<int>();
    string pwd = js["password"];
    
    User user = _userModel.query(id);
    
    if (user.getId() == id && user.getPwd() == pwd) {
        if (user.getState() == "online") {
            // 用户已登录
            json response;
            response["msgid"] = LOGIN_MSG_ACK;
            response["errid"] = 2;
            response["errmsg"] = "User already login";
            conn->send(response.dump());
        } else {
            // 登录成功
            {
                lock_guard<mutex> lock(_connMutex);
                _userConnMap.insert({user.getId(), conn});
            }
            
            _redis.subscribe(id);  // 订阅 Redis 频道
            
            user.setState("online");
            _userModel.updateState(user);
            
            json response;
            response["msgid"] = LOGIN_MSG_ACK;
            response["errid"] = 0;
            response["id"] = user.getId();
            response["name"] = user.getName();
            
            // 查询离线消息
            vector<string> offlineMsgVec = _offlineMsgModel.query(user.getId());
            if (!offlineMsgVec.empty()) {
                response["offlinemsg"] = offlineMsgVec;
                _offlineMsgModel.remove(user.getId());
            }
            
            // 查询好友列表
            vector<User> friendVec = _friendModel.query(user.getId());
            // ... 添加到响应
            
            // 查询群组列表
            vector<Group> groupsVec = _groupModel.query(user.getId());
            // ... 添加到响应
            
            conn->send(response.dump());
        }
    } else {
        // 登录失败
        json response;
        response["msgid"] = LOGIN_MSG_ACK;
        response["errid"] = 1;
        response["errmsg"] = "Invalid ID or password";
        conn->send(response.dump());
    }
}
```

#### 3.2 注册处理 (signup)

```cpp
void ChatService::signup(const TcpConnectionPtr& conn, json& js, Timestamp& time) {
    string name = js["name"];
    string pwd = js["password"];
    
    User user;
    user.setName(name);
    user.setPwd(pwd);
    
    bool state = _userModel.insert(user);
    if (state) {
        json response;
        response["msgid"] = SIGNUP_MSG_ACK;
        response["errid"] = 0;
        response["id"] = user.getId();
        conn->send(response.dump());
    } else {
        json response;
        response["msgid"] = SIGNUP_MSG_ACK;
        response["errid"] = 1;
        response["errmsg"] = "User already exists";
        conn->send(response.dump());
    }
}
```

#### 3.3 一对一聊天 (chat)

```cpp
void ChatService::chat(const TcpConnectionPtr& conn, json& js, Timestamp& time) {
    int toId = js["to"].get<int>();
    
    // 回显给发送者
    if (toId != js["id"].get<int>()) {
        conn->send(js.dump());
    }
    
    {
        lock_guard<mutex> lock(_connMutex);
        auto it = _userConnMap.find(toId);
        if (it != _userConnMap.end()) {
            // 用户在线，直接发送
            it->second->send(js.dump());
            return;
        }
    }
    
    // 检查用户是否在其他服务器
    User user = _userModel.query(toId);
    if (user.getState() == "online") {
        _redis.publish(toId, js.dump());  // 通过 Redis 转发
        return;
    }
    
    // 用户离线，存储离线消息
    _offlineMsgModel.insert(toId, js.dump());
}
```

#### 3.4 群聊处理 (groupChat)

```cpp
void ChatService::groupChat(const TcpConnectionPtr& conn, json& js, Timestamp& time) {
    int userid = js["id"].get<int>();
    int groupid = js["groupid"].get<int>();
    vector<int> useridVec = _groupModel.queryUsers(userid, groupid);
    
    lock_guard<mutex> lock(_connMutex);
    for (int id : useridVec) {
        auto it = _userConnMap.find(id);
        if (it != _userConnMap.end()) {
            it->second->send(js.dump());
        } else {
            User user = _userModel.query(id);
            if (user.getState() == "online") {
                _redis.publish(id, js.dump());
            } else {
                _offlineMsgModel.insert(id, js.dump());
            }
        }
    }
}
```

#### 3.5 Redis 消息处理 (handleRedisMessage)

```cpp
void ChatService::handleRedisMessage(int id, string message) {
    lock_guard<mutex> lock(_connMutex);
    auto it = _userConnMap.find(id);
    if (it != _userConnMap.end()) {
        it->second->send(message);
        return;
    }
    _offlineMsgModel.insert(id, message);
}
```

---

## 4. 数据库访问层 (Database)

**头文件**: [include/server/database/Database.h](../include/server/database/Database.h)  
**源文件**: [src/server/database/Database.cpp](../src/server/database/Database.cpp)

### 类定义

```cpp
class MySQL {
public:
    MySQL();
    ~MySQL();
    
    bool connect();
    bool update(string sql);
    MYSQL_RES* query(string sql);
    MYSQL* getConnection();

private:
    MYSQL* _conn;
};
```

### 数据库配置

```cpp
static string server = "127.0.0.1";
static string user = "root";
static string password = "123456";
static string dbname = "gochat";
```

### 关键方法

| 方法 | 功能 |
|------|------|
| `connect()` | 连接 MySQL 数据库，设置字符编码为 GBK |
| `update()` | 执行 INSERT/UPDATE/DELETE 等 SQL |
| `query()` | 执行 SELECT 查询，返回结果集 |
| `getConnection()` | 获取底层 MYSQL 连接指针 |

---

## 5. Redis 通信层

**头文件**: [include/server/redis/redis.h](../include/server/redis/redis.h)  
**源文件**: [src/server/redis/redis.cpp](../src/server/redis/redis.cpp)

### 类定义

```cpp
class Redis {
public:
    Redis();
    ~Redis();
    
    bool connect();
    bool publish(int channel, string message);
    bool subscribe(int channel);
    bool unsubscribe(int channel);
    void observer_channel_message();
    void init_notify_handler(function<void(int, string)> fn);

private:
    redisContext* _publish_context;   // 发布上下文
    redisContext* _subcribe_context;  // 订阅上下文
    function<void(int, string)> _notify_message_handler;  // 消息回调
};
```

### 设计说明

Redis 类使用两个独立的连接上下文：

1. **发布上下文 (`_publish_context`)**: 用于发布消息
2. **订阅上下文 (`_subcribe_context`)**: 用于订阅频道，在独立线程中监听

### 连接初始化

```cpp
bool Redis::connect() {
    _publish_context = redisConnect("127.0.0.1", 6379);
    _subcribe_context = redisConnect("127.0.0.1", 6379);
    
    // 启动独立线程监听订阅消息
    thread t([&]() { observer_channel_message(); });
    t.detach();
    
    return true;
}
```

### 消息监听

```cpp
void Redis::observer_channel_message() {
    redisReply* reply = nullptr;
    while (REDIS_OK == redisGetReply(this->_subcribe_context, (void**)&reply)) {
        if (reply != nullptr && reply->element[2] != nullptr) {
            // 回调业务层处理消息
            _notify_message_handler(atoi(reply->element[1]->str), reply->element[2]->str);
        }
        freeReplyObject(reply);
    }
}
```

---

## 6. 数据模型层 (Model)

### 6.1 UserModel

**头文件**: [include/server/model/UserModel.h](../include/server/model/UserModel.h)  
**源文件**: [src/server/model/UserModel.cpp](../src/server/model/UserModel.cpp)

```cpp
class UserModel {
public:
    bool insert(User &user);      // 插入新用户
    User query(int id);           // 查询用户信息
    bool updateState(User user);  // 更新用户状态
    void resetState();            // 重置所有用户状态为离线
};
```

### 6.2 FriendModel

**头文件**: [include/server/model/FriendModel.h](../include/server/model/FriendModel.h)  
**源文件**: [src/server/model/FriendModel.cpp](../src/server/model/FriendModel.cpp)

```cpp
class FriendModel {
public:
    void insert(int userid, int friendid);  // 添加好友关系
    vector<User> query(int userid);         // 查询好友列表
};
```

### 6.3 GroupModel

**头文件**: [include/server/model/GroupModel.h](../include/server/model/GroupModel.h)  
**源文件**: [src/server/model/GroupModel.cpp](../src/server/model/GroupModel.cpp)

```cpp
class GroupModel {
public:
    bool create(Group &group);              // 创建群组
    void add(int userid, int groupid, string role);  // 添加群成员
    vector<Group> query(int userid);        // 查询用户所在群组
    vector<int> queryUsers(int userid, int groupid); // 查询群成员ID
};
```

### 6.4 OfflineMsgModel

**头文件**: [include/server/model/OfflineMsgModel.h](../include/server/model/OfflineMsgModel.h)  
**源文件**: [src/server/model/OfflineMsgModel.cpp](../src/server/model/OfflineMsgModel.cpp)

```cpp
class OfflineMsgModel {
public:
    void insert(int id, string msg);    // 存储离线消息
    void remove(int id);                // 删除离线消息
    vector<string> query(int id);       // 查询离线消息
};
```

---

## 7. 公共定义 (public.h)

**文件位置**: [include/public.h](../include/public.h)

### 消息类型枚举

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

## 模块依赖关系图

```
main.cpp
    │
    ├── ChatServer (网络层)
    │       │
    │       ├── muduo::net::TcpServer
    │       ├── muduo::net::EventLoop
    │       └── ChatService (业务层)
    │               │
    │               ├── UserModel
    │               │       └── MySQL
    │               ├── FriendModel
    │               │       └── MySQL
    │               ├── GroupModel
    │               │       └── MySQL
    │               ├── OfflineMsgModel
    │               │       └── MySQL
    │               └── Redis
    │                       └── hiredis
    │
    └── public.h (消息类型定义)
```
