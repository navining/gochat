# GoChat 项目概述

## 项目简介

GoChat 是一个基于 C++ 开发的即时通讯系统，采用 muduo 网络库实现高性能网络通信。该系统支持 Nginx TCP 负载均衡环境下的集群部署，具备完整的即时通讯功能。

## 核心特性

| 功能 | 描述 |
|------|------|
| 用户认证 | 登录与注册功能 |
| 一对一聊天 | 私聊消息收发 |
| 群组聊天 | 创建群组、加入群组、群消息广播 |
| 好友管理 | 添加好友、查看好友列表 |
| 离线消息 | 用户离线时消息存储，上线后自动推送 |
| 集群支持 | 通过 Redis 发布订阅实现跨服务器通信 |

## 项目结构

```
/workspace/
├── assets/                    # 资源文件
│   └── gochat.png
├── bin/                       # 编译输出目录
│   ├── gochat-client          # 客户端可执行文件
│   └── gochat-server          # 服务端可执行文件
├── include/                   # 头文件目录
│   ├── client/                # 客户端头文件
│   │   ├── global.h
│   │   ├── login_menu.h
│   │   └── main_menu.h
│   ├── server/                # 服务端头文件
│   │   ├── database/
│   │   │   └── Database.h
│   │   ├── model/
│   │   │   ├── FriendModel.h
│   │   │   ├── Group.hpp
│   │   │   ├── GroupModel.h
│   │   │   ├── GroupUser.hpp
│   │   │   ├── OfflineMsgModel.h
│   │   │   ├── User.hpp
│   │   │   └── UserModel.h
│   │   ├── redis/
│   │   │   └── redis.h
│   │   ├── ChatServer.h
│   │   └── ChatService.h
│   └── public.h               # 公共定义
├── src/                       # 源文件目录
│   ├── client/
│   │   ├── login_menu.cpp
│   │   ├── main.cpp
│   │   └── main_menu.cpp
│   ├── server/
│   │   ├── database/
│   │   │   └── Database.cpp
│   │   ├── model/
│   │   │   ├── FriendModel.cpp
│   │   │   ├── GroupModel.cpp
│   │   │   ├── OfflineMsgModel.cpp
│   │   │   └── UserModel.cpp
│   │   ├── redis/
│   │   │   └── redis.cpp
│   │   ├── ChatServer.cpp
│   │   ├── ChatService.cpp
│   │   └── main.cpp
│   └── CMakeLists.txt
├── thirdparty/                # 第三方库
│   └── json.hpp               # nlohmann/json 单头文件
├── build.sh                   # 构建脚本
└── CMakeLists.txt             # 根 CMake 配置
```

## 技术栈

- **编程语言**: C++11/14
- **构建系统**: CMake 3.0+
- **网络库**: muduo 2.0.1 (基于 Reactor 模式的多线程网络库)
- **数据库**: MySQL 8.0
- **缓存/消息队列**: Redis 5.x
- **负载均衡**: Nginx 1.12.2 (TCP 模块)
- **JSON 解析**: nlohmann/json

## 快速开始

### 构建

```bash
./build.sh
```

### 运行服务端

```bash
./bin/gochat-server [IP] [Port]
# 示例
./bin/gochat-server 127.0.0.1 8888
```

### 运行客户端

```bash
./bin/gochat-client [IP] [Port]
# 示例
./bin/gochat-client 127.0.0.1 8888
```

## 文档索引

| 文档 | 描述 |
|------|------|
| [02-architecture.md](02-architecture.md) | 系统架构设计 |
| [03-server-modules.md](03-server-modules.md) | 服务端模块详解 |
| [04-client-modules.md](04-client-modules.md) | 客户端模块详解 |
| [05-data-models.md](05-data-models.md) | 数据模型与数据库设计 |
| [06-dependencies.md](06-dependencies.md) | 依赖与部署指南 |
| [07-protocol.md](07-protocol.md) | 通信协议与消息格式 |
