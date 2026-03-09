# 依赖与部署指南

## 系统依赖

### 核心依赖列表

| 依赖 | 版本要求 | 用途 |
|------|----------|------|
| **muduo** | 2.0.1 | 高性能 C++ 网络库 |
| **boost** | 1.69.0+ | muduo 依赖 (boost::any) |
| **MySQL** | 8.0 | 数据存储 |
| **Redis** | 5.x | 集群通信/消息队列 |
| **hiredis** | latest | Redis C++ 客户端 |
| **Nginx** | 1.12.2+ | TCP 负载均衡 (可选) |
| **CMake** | 3.0+ | 构建系统 |
| **GCC** | C++11 支持 | 编译器 |

---

## 依赖安装

### Ubuntu/Debian

```bash
# 更新包管理器
sudo apt update

# 安装基础工具
sudo apt install -y build-essential cmake git

# 安装 MySQL
sudo apt install -y mysql-server mysql-client libmysqlclient-dev

# 安装 Redis
sudo apt install -y redis-server

# 安装 hiredis
sudo apt install -y libhiredis-dev

# 安装 Nginx (可选，用于集群部署)
sudo apt install -y nginx

# 安装 boost
sudo apt install -y libboost-all-dev
```

### 安装 muduo

muduo 需要从源码编译安装：

```bash
# 克隆 muduo 仓库
git clone https://github.com/chenshuo/muduo.git
cd muduo

# 编译安装
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
sudo make install
```

### CentOS/RHEL

```bash
# 安装 EPEL 仓库
sudo yum install -y epel-release

# 安装基础工具
sudo yum groupinstall -y "Development Tools"
sudo yum install -y cmake git

# 安装 MySQL
sudo yum install -y mysql-server mysql-devel

# 安装 Redis
sudo yum install -y redis

# 安装 hiredis
sudo yum install -y hiredis hiredis-devel

# 安装 boost
sudo yum install -y boost boost-devel
```

---

## 数据库配置

### 1. 创建数据库和表

```bash
# 登录 MySQL
mysql -u root -p

# 创建数据库
CREATE DATABASE gochat;

# 使用数据库
USE gochat;
```

### 2. 创建数据表

```sql
-- 用户表
CREATE TABLE user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    password VARCHAR(50) NOT NULL,
    state VARCHAR(10) DEFAULT 'offline'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 好友关系表
CREATE TABLE friend (
    userid INT NOT NULL,
    friendid INT NOT NULL,
    PRIMARY KEY(userid, friendid),
    FOREIGN KEY(userid) REFERENCES user(id),
    FOREIGN KEY(friendid) REFERENCES user(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 群组表
CREATE TABLE `group` (
    id INT PRIMARY KEY AUTO_INCREMENT,
    groupname VARCHAR(50) NOT NULL,
    groupdesc VARCHAR(200) DEFAULT ''
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 群组成员表
CREATE TABLE groupuser (
    groupid INT NOT NULL,
    userid INT NOT NULL,
    grouprole VARCHAR(20) DEFAULT 'Member',
    PRIMARY KEY(groupid, userid),
    FOREIGN KEY(groupid) REFERENCES `group`(id),
    FOREIGN KEY(userid) REFERENCES user(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 离线消息表
CREATE TABLE offlinemessage (
    userid INT NOT NULL,
    message TEXT NOT NULL,
    FOREIGN KEY(userid) REFERENCES user(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 3. 创建数据库用户 (可选)

```sql
CREATE USER 'gochat'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON gochat.* TO 'gochat'@'localhost';
FLUSH PRIVILEGES;
```

### 4. 修改代码中的数据库配置

编辑 [src/server/database/Database.cpp](../src/server/database/Database.cpp)：

```cpp
static string server = "127.0.0.1";
static string user = "gochat";           // 修改为你的用户名
static string password = "your_password"; // 修改为你的密码
static string dbname = "gochat";
```

---

## Redis 配置

### 1. 启动 Redis 服务

```bash
# Ubuntu/Debian
sudo systemctl start redis-server
sudo systemctl enable redis-server

# CentOS/RHEL
sudo systemctl start redis
sudo systemctl enable redis
```

### 2. 验证 Redis 连接

```bash
redis-cli ping
# 应返回: PONG
```

### 3. Redis 配置文件 (可选)

编辑 `/etc/redis/redis.conf`：

```conf
# 绑定地址 (根据需要修改)
bind 127.0.0.1

# 端口
port 6379

# 密码 (生产环境建议设置)
# requirepass your_redis_password

# 持久化
appendonly yes
```

---

## 项目构建

### 1. 克隆项目

```bash
git clone <repository-url>
cd GoChat
```

### 2. 创建构建目录

```bash
mkdir -p build
```

### 3. 执行构建脚本

```bash
chmod +x build.sh
./build.sh
```

### 构建脚本内容

```bash
#!/bin/bash
set -x
rm -rf `pwd`/build/*
cd `pwd`/build && cmake .. && make
```

### 手动构建

```bash
cd build
cmake ..
make -j$(nproc)
```

### 构建输出

构建成功后，可执行文件位于 `bin/` 目录：

```
bin/
├── gochat-client  # 客户端
└── gochat-server  # 服务端
```

---

## 运行服务

### 单机模式

#### 启动服务端

```bash
./bin/gochat-server 127.0.0.1 8888
```

#### 启动客户端

```bash
./bin/gochat-client 127.0.0.1 8888
```

### 后台运行服务端

```bash
# 使用 nohup
nohup ./bin/gochat-server 0.0.0.0 8888 > server.log 2>&1 &

# 或使用 screen
screen -S gochat-server
./bin/gochat-server 0.0.0.0 8888
# Ctrl+A+D 分离会话
```

---

## 集群部署 (Nginx 负载均衡)

### 1. Nginx TCP 负载均衡配置

编辑 `/etc/nginx/nginx.conf` 或创建 `/etc/nginx/conf.d/gochat.conf`：

```nginx
stream {
    upstream gochat_backend {
        # 负载均衡策略: least_conn (最少连接)
        least_conn;
        
        # 后端服务器列表
        server 192.168.1.101:8888;
        server 192.168.1.102:8888;
        server 192.168.1.103:8888;
    }
    
    server {
        listen 9999;
        proxy_pass gochat_backend;
        proxy_connect_timeout 1s;
    }
}
```

### 2. 启动 Nginx

```bash
# 测试配置
sudo nginx -t

# 重载配置
sudo nginx -s reload

# 或重启服务
sudo systemctl restart nginx
```

### 3. 集群架构图

```
                    ┌─────────────────┐
                    │     Nginx       │
                    │  (TCP 负载均衡)  │
                    │   Port: 9999    │
                    └─────────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
         ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  ChatServer 1   │ │  ChatServer 2   │ │  ChatServer 3   │
│ 192.168.1.101   │ │ 192.168.1.102   │ │ 192.168.1.103   │
│   Port: 8888    │ │   Port: 8888    │ │   Port: 8888    │
└─────────────────┘ └─────────────────┘ └─────────────────┘
         │                  │                  │
         └──────────────────┼──────────────────┘
                            │
         ┌──────────────────┴──────────────────┐
         │                                     │
         ▼                                     ▼
┌─────────────────┐                   ┌─────────────────┐
│     MySQL       │                   │     Redis       │
│  (共享数据库)    │                   │  (消息中转)      │
└─────────────────┘                   └─────────────────┘
```

### 4. 客户端连接

```bash
./bin/gochat-client <nginx-ip> 9999
```

---

## 常见问题排查

### 1. 编译错误

**问题**: 找不到 muduo 头文件

```bash
# 检查 muduo 安装路径
ls /usr/local/include/muduo

# 如果未安装，执行 muduo 安装步骤
```

**问题**: MySQL 头文件找不到

```bash
# Ubuntu
sudo apt install libmysqlclient-dev

# CentOS
sudo yum install mysql-devel
```

### 2. 运行时错误

**问题**: 无法连接 MySQL

```bash
# 检查 MySQL 服务状态
sudo systemctl status mysql

# 检查连接
mysql -u root -p -h 127.0.0.1
```

**问题**: 无法连接 Redis

```bash
# 检查 Redis 服务状态
sudo systemctl status redis

# 测试连接
redis-cli ping
```

**问题**: 端口被占用

```bash
# 查看端口占用
netstat -tlnp | grep 8888

# 或
lsof -i :8888

# 终止占用进程
kill -9 <pid>
```

### 3. 集群问题

**问题**: 跨服务器消息无法送达

- 检查 Redis 连接是否正常
- 确认所有服务器都能访问同一个 Redis 实例
- 检查防火墙是否开放 Redis 端口 (6379)

---

## 系统要求

### 最低配置

| 组件 | 要求 |
|------|------|
| CPU | 2 核 |
| 内存 | 2 GB |
| 磁盘 | 10 GB |
| 网络 | 100 Mbps |

### 推荐配置 (生产环境)

| 组件 | 要求 |
|------|------|
| CPU | 4 核+ |
| 内存 | 8 GB+ |
| 磁盘 | 50 GB+ SSD |
| 网络 | 1 Gbps |

---

## 安全建议

1. **数据库安全**
   - 使用强密码
   - 限制远程访问
   - 定期备份

2. **Redis 安全**
   - 设置密码认证
   - 禁用危险命令
   - 绑定内网地址

3. **网络安全**
   - 使用防火墙限制端口访问
   - 内网部署，不暴露公网
   - 考虑使用 TLS 加密

4. **应用安全**
   - 密码加密存储 (当前为明文，建议改进)
   - 输入验证防止 SQL 注入
   - 日志审计
