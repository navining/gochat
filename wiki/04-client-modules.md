# 客户端模块详解

## 模块概览

客户端代码位于 `src/client/` 和 `include/client/` 目录下，采用命令行界面设计：

```
┌─────────────────────────────────────────────────────────────┐
│                      主线程 (Main Thread)                    │
│  ┌─────────────────┐    ┌─────────────────┐                │
│  │   login_menu    │ ──►│   main_menu     │                │
│  │   (登录菜单)     │    │   (主菜单)       │                │
│  └─────────────────┘    └─────────────────┘                │
│          │                      │                           │
│          │                      │ detach()                  │
│          │                      ▼                           │
│          │              ┌─────────────────┐                │
│          │              │  recvHandler    │                │
│          │              │  (接收线程)      │                │
│          │              └─────────────────┘                │
│          │                      │                           │
│          └──────────────────────┤                           │
│                                 ▼                           │
│                        ┌─────────────────┐                 │
│                        │   Socket I/O    │                 │
│                        │   (网络通信)     │                 │
│                        └─────────────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. 程序入口 (main.cpp)

**文件位置**: [src/client/main.cpp](../src/client/main.cpp)

### 功能描述

客户端程序入口，负责建立与服务器的 TCP 连接，然后进入登录菜单。

### 关键代码

```cpp
int clientfd = -1;  // 全局客户端 socket 文件描述符

int main(int argc, char **argv) {
    if (argc < 3) {
        cerr << "Invalid input!\nExample: ./gochat-client 127.0.0.1 8888" << endl;
        exit(-1);
    }
    
    char *ip = argv[1];
    uint16_t port = atoi(argv[2]);
    
    // 创建 socket
    clientfd = socket(AF_INET, SOCK_STREAM, 0);
    if (clientfd == -1) {
        cerr << "Create socket: failed!" << endl;
        exit(-1);
    }
    
    // 配置服务器地址
    sockaddr_in server;
    memset(&server, 0, sizeof(sockaddr_in));
    server.sin_family = AF_INET;
    server.sin_port = htons(port);
    server.sin_addr.s_addr = inet_addr(ip);
    
    // 连接服务器
    if (connect(clientfd, (sockaddr *)&server, sizeof(sockaddr_in)) == -1) {
        cerr << "Connect server: failed!" << endl;
        close(clientfd);
        exit(-1);
    }
    
    // 进入登录菜单
    loginMenu();
    
    return 0;
}
```

### 流程图

```
开始
  │
  ▼
解析命令行参数 (IP, Port)
  │
  ▼
创建 TCP Socket
  │
  ▼
连接服务器
  │
  ├──── 失败 ────► 退出程序
  │
  ▼
进入登录菜单 (loginMenu)
  │
  ▼
结束
```

---

## 2. 全局定义 (global.h)

**文件位置**: [include/client/global.h](../include/client/global.h)

### 内容

```cpp
#pragma once

#include <vector>
#include "Group.hpp"
#include "User.hpp"
#include "public.h"

using namespace std;

#define BUFFER_SIZE 4096

extern int clientfd;  // 全局客户端 socket
```

### 说明

- `BUFFER_SIZE`: 定义接收缓冲区大小为 4096 字节
- `clientfd`: 全局 socket 文件描述符，供所有模块使用

---

## 3. 登录菜单模块 (login_menu)

**头文件**: [include/client/login_menu.h](../include/client/login_menu.h)  
**源文件**: [src/client/login_menu.cpp](../src/client/login_menu.cpp)

### 功能描述

提供用户登录和注册界面，处理用户认证流程。

### 全局变量

```cpp
extern bool g_mainFlag;  // 主菜单退出标志
```

### 主要函数

| 函数 | 功能 |
|------|------|
| `loginMenu()` | 显示登录菜单，处理用户选择 |
| `login()` | 处理登录请求 |
| `signup()` | 处理注册请求 |
| `printMenu()` | 打印菜单界面 |

### 登录菜单界面

```
     GoChat v1.0     
=====================
|    1 - Log In     |
|    2 - Sign Up    |
|    3 - Quit       |
=====================
```

### 登录流程

```cpp
void login() {
    printMenu("[Log In]\n");
    
    int id = 0;
    char pwd[50] = {0};
    
    cout << "User ID: ";
    cin >> id;
    cin.get();
    
    cout << "Password: ";
    cin.getline(pwd, 50);
    
    // 构造登录请求
    json js;
    js["msgid"] = LOGIN_MSG;
    js["id"] = id;
    js["password"] = pwd;
    string request = js.dump();
    
    // 发送请求
    int len = send(clientfd, request.c_str(), strlen(request.c_str()) + 1, 0);
    if (len == -1) {
        printMenu("Send request: failed!\n");
        return;
    }
    
    // 接收响应
    char buffer[BUFFER_SIZE] = {0};
    len = recv(clientfd, buffer, BUFFER_SIZE, 0);
    if (len == -1) {
        printMenu("Receive response: failed!\n");
        return;
    }
    
    json response = json::parse(buffer);
    if (response["errid"].get<int>() != 0) {
        // 登录失败
        printMenu();
        cout << response["errmsg"].get<string>() << endl;
    } else {
        // 登录成功，进入主菜单
        g_mainFlag = true;
        mainMenu(response);
    }
}
```

### 注册流程

```cpp
void signup() {
    printMenu("[Sign Up]\n");
    
    char name[50] = {0};
    char pwd[50] = {0};
    
    cout << "Username: ";
    cin.getline(name, 50);
    
    cout << "Password: ";
    cin.getline(pwd, 50);
    
    // 构造注册请求
    json js;
    js["msgid"] = SIGNUP_MSG;
    js["name"] = name;
    js["password"] = pwd;
    string request = js.dump();
    
    // 发送请求并接收响应
    send(clientfd, request.c_str(), strlen(request.c_str()) + 1, 0);
    
    char buffer[BUFFER_SIZE] = {0};
    recv(clientfd, buffer, BUFFER_SIZE, 0);
    
    json response = json::parse(buffer);
    if (response["errid"].get<int>() != 0) {
        cout << name << " already exists!" << endl;
    } else {
        cout << "Sign up success, your user ID is: " << response["id"]
             << ", do not forget it!" << endl;
    }
}
```

---

## 4. 主菜单模块 (main_menu)

**头文件**: [include/client/main_menu.h](../include/client/main_menu.h)  
**源文件**: [src/client/main_menu.cpp](../src/client/main_menu.cpp)

### 功能描述

提供聊天主界面，支持各种聊天命令和操作。

### 全局变量

```cpp
User g_user;                  // 当前用户信息
vector<User> g_friendList;    // 好友列表
vector<Group> g_groupList;    // 群组列表
```

### 命令系统

客户端使用命令行交互方式，支持以下命令：

| 命令 | 别名 | 格式 | 功能 |
|------|------|------|------|
| `help` | `h` | `help` | 显示帮助信息 |
| `chat` | `c` | `chat:id:message` | 一对一聊天 |
| `addfriend` | `af` | `addfriend:id` | 添加好友 |
| `creategroup` | `cg` | `creategroup:name:desc` | 创建群组 |
| `addgroup` | `ag` | `addgroup:id` | 加入群组 |
| `groupchat` | `gc` | `groupchat:id:message` | 群聊 |
| `quit` | `q` | `quit` | 登出 |
| `clear` | `cl` | `clear` | 清屏并刷新信息 |
| `show` | `s` | `show` | 显示好友和群组 |

### 命令映射实现

```cpp
unordered_map<string, string> commandMap = {
    {"help (h)", "Show all commands.\n\t[help]"},
    {"chat (c)", "One-to-one chat.\n\t[chat:id:message]"},
    {"addfriend (af)", "Add a friend.\n\t[addfriend:id]"},
    {"creategroup (cg)", "Create a group\n\t[creategroup:name:description]"},
    {"addgroup (ag)", "Add into a group.\n\t[addgroup:id]"},
    {"groupchat (gc)", "Group chat.\n\t[groupchat:id:message]"},
    {"quit (q)", "Log out.\n\t[quit]"},
    {"clear (cl)", "Clear the screen.\n\t[clear]"},
    {"show (s)", "Show friends and groups.\n\t[show]"}
};

unordered_map<string, function<void(string)>> commandHandlerMap = {
    {"help", help},
    {"chat", chat},
    {"addfriend", addFriend},
    {"creategroup", createGroup},
    {"addgroup", addGroup},
    {"groupchat", groupChat},
    {"quit", quit},
    {"clear", clear},
    {"show", show},
    // 别名
    {"h", help},
    {"c", chat},
    {"af", addFriend},
    {"cg", createGroup},
    {"ag", addGroup},
    {"gc", groupChat},
    {"q", quit},
    {"cl", clear},
    {"s", show}
};
```

### 主菜单流程

```cpp
void mainMenu(const json &response) {
    // 启动接收线程
    thread recvTask(recvHandler, clientfd);
    recvTask.detach();
    
    // 获取用户信息
    getUserInfo(response);
    
    // 显示用户信息
    system("clear");
    printUserInfo();
    
    // 显示离线消息
    if (response.contains("offlinemsg")) {
        vector<string> offlinemsg = response["offlinemsg"];
        for (string &msg : offlinemsg) {
            json js = json::parse(msg);
            // 显示历史消息...
        }
    }
    
    // 命令循环
    char buffer[BUFFER_SIZE] = {0};
    while (g_mainFlag) {
        cin.getline(buffer, BUFFER_SIZE);
        string cmdBuffer(buffer);
        
        // 解析命令
        int idx = cmdBuffer.find(":");
        string cmd = (idx == -1) ? cmdBuffer : cmdBuffer.substr(0, idx);
        
        // 查找并执行命令处理器
        auto it = commandHandlerMap.find(cmd);
        if (it == commandHandlerMap.end()) {
            cerr << "Invalid input! Try \"help\"." << endl;
            continue;
        }
        
        string arg = cmdBuffer.substr(idx + 1, cmdBuffer.size() - idx);
        it->second(arg);
    }
    
    printMenu("");
}
```

### 接收线程

```cpp
void recvHandler(int clientfd) {
    for (;;) {
        char buffer[BUFFER_SIZE] = {0};
        int len = recv(clientfd, buffer, BUFFER_SIZE, 0);
        
        if (len == -1 || len == 0) {
            close(clientfd);
            exit(-1);
        }
        
        json js = json::parse(buffer);
        
        if (js["msgid"].get<int>() == CHAT_MSG) {
            // 一对一聊天消息
            cout << "\n\t" << js["time"].get<string>() 
                 << " [" << js["id"] << "]" << js["name"].get<string>()
                 << ": " << js["msg"].get<string>() << "\n";
        }
        
        if (js["msgid"].get<int>() == GROUP_CHAT_MSG) {
            // 群聊消息
            cout << "\n\t" << js["time"].get<string>()
                 << " <[" << js["groupid"] << "]" << js["groupname"].get<string>()
                 << "> [" << js["id"] << "]" << js["name"].get<string>()
                 << ": " << js["msg"].get<string>() << "\n";
        }
        
        if (js["msgid"].get<int>() == UPDATE_MSG_ACK) {
            // 更新用户信息
            getUserInfo(js);
        }
        
        if (js["msgid"].get<int>() == LOGOUT_MSG) {
            // 登出响应
            return;
        }
    }
}
```

### 用户信息显示

```cpp
void printUserInfo() {
    cout << "                   GoChat v1.0                  " << endl;
    cout << "===================== User =====================" << endl;
    cout << "  [" << g_user.getId() << "]\t" << g_user.getName() << endl;
    cout << "==================== Friends ===================" << endl;
    
    if (!g_friendList.empty()) {
        for (User &user : g_friendList) {
            cout << "  [" << user.getId() << "]\t" << user.getName()
                 << "\t" << user.getState() << endl;
        }
    }
    
    cout << "==================== Groups ====================" << endl;
    if (!g_groupList.empty()) {
        for (Group &group : g_groupList) {
            cout << "- [" << group.getId() << "]\t" << group.getName()
                 << "\t[" << group.getDesc() << "]" << endl;
            for (GroupUser &user : group.getUsers()) {
                cout << "  [" << user.getId() << "]\t" << user.getName()
                     << "\t" << user.getState() << "\t" << user.getRole() << endl;
            }
        }
    }
    cout << "================================================" << endl;
}
```

### 示例界面

```
                   GoChat v1.0                  
===================== User =====================
  [1001]	alice
==================== Friends ===================
  [1002]	bob	online
  [1003]	charlie	offline
==================== Groups ====================
- [1]	Developers	[Dev team]
  [1001]	alice	online	Owner
  [1002]	bob	online	Member
================================================
(Try "help")
```

---

## 5. 命令处理函数详解

### 5.1 一对一聊天 (chat)

```cpp
void chat(string str) {
    int idx = str.find(":");
    if (idx == -1) {
        cerr << "Invaild input! Try \"help\"." << endl;
        return;
    }
    
    int friendid = atoi(str.substr(0, idx).c_str());
    string message = str.substr(idx + 1, str.size() - idx);
    
    // 检查好友是否存在
    User user(friendid);
    auto it = find(g_friendList.begin(), g_friendList.end(), user);
    if (it == g_friendList.end() && friendid != g_user.getId()) {
        cerr << "Friend not added. Use addfriend first." << endl;
        return;
    }
    
    // 构造并发送消息
    json js;
    js["msgid"] = CHAT_MSG;
    js["id"] = g_user.getId();
    js["name"] = g_user.getName();
    js["to"] = friendid;
    js["msg"] = message;
    js["time"] = getTime();
    
    string buffer = js.dump();
    send(clientfd, buffer.c_str(), strlen(buffer.c_str()) + 1, 0);
}
```

### 5.2 添加好友 (addFriend)

```cpp
void addFriend(string str) {
    int friendid = atoi(str.c_str());
    
    if (friendid == 0) {
        cerr << "Invalid input!" << endl;
        return;
    } else if (friendid == g_user.getId()) {
        cerr << "You can not add yourself!" << endl;
        return;
    }
    
    json js;
    js["msgid"] = ADD_FRIEND_MSG;
    js["id"] = g_user.getId();
    js["friend"] = friendid;
    
    string buffer = js.dump();
    send(clientfd, buffer.c_str(), strlen(buffer.c_str()) + 1, 0);
    
    cout << "New friend added!" << endl;
    updateUserInfo();  // 刷新用户信息
}
```

### 5.3 创建群组 (createGroup)

```cpp
void createGroup(string str) {
    int idx = str.find(":");
    if (idx == -1) {
        cerr << "Invaild input! Try \"help\"." << endl;
        return;
    }
    
    string groupname = str.substr(0, idx);
    string groupdesc = str.substr(idx + 1, str.size() - idx);
    
    json js;
    js["msgid"] = CREATE_GROUP_MSG;
    js["id"] = g_user.getId();
    js["groupname"] = groupname;
    js["groupdesc"] = groupdesc;
    
    string buffer = js.dump();
    send(clientfd, buffer.c_str(), strlen(buffer.c_str()) + 1, 0);
    
    cout << "New group created!" << endl;
    updateUserInfo();
}
```

### 5.4 群聊 (groupChat)

```cpp
void groupChat(string str) {
    int idx = str.find(":");
    if (idx == -1) {
        cerr << "Invaild input! Try \"help\"." << endl;
        return;
    }
    
    int groupid = atoi(str.substr(0, idx).c_str());
    string message = str.substr(idx + 1, str.size() - idx);
    
    // 检查群组是否存在
    Group group(groupid);
    auto it = find(g_groupList.begin(), g_groupList.end(), group);
    if (it == g_groupList.end()) {
        cerr << "Group not added. Use addgroup first." << endl;
        return;
    }
    
    json js;
    js["msgid"] = GROUP_CHAT_MSG;
    js["id"] = g_user.getId();
    js["name"] = g_user.getName();
    js["groupid"] = groupid;
    js["groupname"] = it->getName();
    js["msg"] = message;
    js["time"] = getTime();
    
    string buffer = js.dump();
    send(clientfd, buffer.c_str(), strlen(buffer.c_str()) + 1, 0);
}
```

### 5.5 登出 (quit)

```cpp
void quit(string str) {
    json js;
    js["msgid"] = LOGOUT_MSG;
    js["id"] = g_user.getId();
    js["name"] = g_user.getName();
    
    string buffer = js.dump();
    send(clientfd, buffer.c_str(), strlen(buffer.c_str()) + 1, 0);
    
    g_mainFlag = false;  // 退出主菜单循环
}
```

---

## 6. 辅助函数

### 获取当前时间

```cpp
string getTime() {
    auto tt = chrono::system_clock::to_time_t(chrono::system_clock::now());
    struct tm *ptm = localtime(&tt);
    char date[60] = {0};
    sprintf(date, "%02d:%02d:%02d",
            (int)ptm->tm_hour, (int)ptm->tm_min, (int)ptm->tm_sec);
    return string(date);
}
```

### 更新用户信息

```cpp
void updateUserInfo() {
    json js;
    js["msgid"] = UPDATE_MSG;
    js["id"] = g_user.getId();
    
    string buffer = js.dump();
    send(clientfd, buffer.c_str(), strlen(buffer.c_str()) + 1, 0);
}
```

---

## 线程模型

```
┌─────────────────────────────────────────────────────────────┐
│                      主线程 (Main Thread)                    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    命令循环                          │   │
│  │  while (g_mainFlag) {                               │   │
│  │      cin.getline(buffer, BUFFER_SIZE);              │   │
│  │      解析命令                                         │   │
│  │      执行命令处理器                                   │   │
│  │  }                                                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ detach()
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    接收线程 (Recv Thread)                    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    消息循环                          │   │
│  │  for (;;) {                                         │   │
│  │      recv(clientfd, buffer, BUFFER_SIZE, 0);        │   │
│  │      解析消息                                         │   │
│  │      显示聊天消息                                     │   │
│  │  }                                                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**设计说明**：
- 主线程负责用户输入和发送请求
- 接收线程独立运行，负责接收并显示服务器消息
- 两个线程通过共享的全局变量进行简单通信
