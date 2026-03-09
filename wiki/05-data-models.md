# 数据模型与数据库设计

## ORM 模型概览

GoChat 采用简单的 ORM (对象关系映射) 设计，将数据库表映射为 C++ 类：

```
┌─────────────────────────────────────────────────────────────┐
│                      ORM 模型层                              │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │    User     │  │   Group     │  │    GroupUser        │ │
│  │  (用户表)   │  │  (群组表)   │  │  (群组成员，继承User) │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                    Model 层 (数据访问层)                 ││
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       ││
│  │  │ UserModel   │ │FriendModel  │ │ GroupModel  │       ││
│  │  └─────────────┘ └─────────────┘ └─────────────┘       ││
│  │  ┌───────────────────┐                                 ││
│  │  │ OfflineMsgModel   │                                 ││
│  │  └───────────────────┘                                 ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      MySQL 数据库                            │
│  ┌─────────┐ ┌─────────┐ ┌───────────┐ ┌───────────────┐   │
│  │  user   │ │ friend  │ │   group   │ │  groupuser    │   │
│  └─────────┘ └─────────┘ └───────────┘ └───────────────┘   │
│  ┌───────────────┐                                         │
│  │offlinemessage │                                         │
│  └───────────────┘                                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. User 模型

**头文件**: [include/server/model/User.hpp](../include/server/model/User.hpp)

### 类定义

```cpp
class User {
public:
    User(int id = -1, string name = "", string pwd = "", string state = "offline") {
        this->id = id;
        this->name = name;
        this->password = pwd;
        this->state = state;
    }
    
    void setId(int id);
    void setName(string name);
    void setPwd(string pwd);
    void setState(string state);
    
    int getId();
    string getName();
    string getPwd();
    string getState();
    
    bool operator==(const User& that) { return id == that.id; }

protected:
    int id;
    string name;
    string password;
    string state;
};
```

### 字段说明

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `id` | int | -1 | 用户 ID（主键，自增） |
| `name` | string | "" | 用户名 |
| `password` | string | "" | 密码 |
| `state` | string | "offline" | 在线状态 (online/offline) |

### 对应数据库表

```sql
CREATE TABLE user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    password VARCHAR(50) NOT NULL,
    state VARCHAR(10) DEFAULT 'offline'
);
```

---

## 2. Group 模型

**头文件**: [include/server/model/Group.hpp](../include/server/model/Group.hpp)

### 类定义

```cpp
class Group {
public:
    Group(int id = -1, string name = "", string desc = "") {
        this->id = id;
        this->name = name;
        this->desc = desc;
    }
    
    void setId(int id);
    void setName(string name);
    void setDesc(string desc);
    
    int getId();
    string getName();
    string getDesc();
    vector<GroupUser>& getUsers();
    
    bool operator==(const Group& that) { return id == that.id; }

private:
    int id;
    string name;
    string desc;
    vector<GroupUser> users;
};
```

### 字段说明

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `id` | int | -1 | 群组 ID（主键，自增） |
| `name` | string | "" | 群组名称 |
| `desc` | string | "" | 群组描述 |
| `users` | vector\<GroupUser\> | - | 群成员列表（运行时填充） |

### 对应数据库表

```sql
CREATE TABLE `group` (
    id INT PRIMARY KEY AUTO_INCREMENT,
    groupname VARCHAR(50) NOT NULL,
    groupdesc VARCHAR(200) DEFAULT ''
);
```

---

## 3. GroupUser 模型

**头文件**: [include/server/model/GroupUser.hpp](../include/server/model/GroupUser.hpp)

### 类定义

```cpp
#define ROLE_OWNER "Owner"
#define ROLE_ADMIN "Admin"
#define ROLE_MEMBER "Member"

class GroupUser : public User {
public:
    void setRole(string role);
    string getRole();

private:
    string role;
};
```

### 继承关系

```
┌─────────────────────────────────────┐
│              User                    │
│  - id: int                          │
│  - name: string                     │
│  - password: string                 │
│  - state: string                    │
└─────────────────────────────────────┘
                ▲
                │ 继承
                │
┌─────────────────────────────────────┐
│           GroupUser                  │
│  + role: string (Owner/Admin/Member)│
└─────────────────────────────────────┘
```

### 对应数据库表

```sql
CREATE TABLE groupuser (
    groupid INT NOT NULL,
    userid INT NOT NULL,
    grouprole VARCHAR(20) DEFAULT 'Member',
    PRIMARY KEY(groupid, userid),
    FOREIGN KEY(groupid) REFERENCES `group`(id),
    FOREIGN KEY(userid) REFERENCES user(id)
);
```

---

## 4. 数据访问层 (Model)

### 4.1 UserModel

**头文件**: [include/server/model/UserModel.h](../include/server/model/UserModel.h)  
**源文件**: [src/server/model/UserModel.cpp](../src/server/model/UserModel.cpp)

#### 方法列表

| 方法 | 功能 | SQL 示例 |
|------|------|----------|
| `insert(User&)` | 插入新用户，返回时设置自增 ID | `INSERT INTO user(name, password, state) VALUES(...)` |
| `query(int id)` | 根据 ID 查询用户 | `SELECT * FROM user WHERE id = ?` |
| `updateState(User)` | 更新用户在线状态 | `UPDATE user SET state = ? WHERE id = ?` |
| `resetState()` | 重置所有用户状态为离线 | `UPDATE user SET state = 'offline' WHERE state = 'online'` |

#### 实现示例

```cpp
bool UserModel::insert(User &user) {
    char sql[256] = {0};
    sprintf(sql, "insert into user(name, password, state) values('%s', '%s', '%s')",
            user.getName().c_str(), user.getPwd().c_str(), user.getState().c_str());
    
    MySQL mysql;
    if (mysql.connect()) {
        if (mysql.update(sql)) {
            user.setId(mysql_insert_id(mysql.getConnection()));
            return true;
        }
    }
    return false;
}

User UserModel::query(int id) {
    char sql[256] = {0};
    sprintf(sql, "select * from user where id = %d", id);
    
    MySQL mysql;
    if (mysql.connect()) {
        MYSQL_RES *res = mysql.query(sql);
        if (res != NULL) {
            MYSQL_ROW row = mysql_fetch_row(res);
            if (row != NULL) {
                User user;
                user.setId(atoi(row[0]));
                user.setName(row[1]);
                user.setPwd(row[2]);
                user.setState(row[3]);
                mysql_free_result(res);
                return user;
            }
        }
    }
    return User();
}
```

### 4.2 FriendModel

**头文件**: [include/server/model/FriendModel.h](../include/server/model/FriendModel.h)  
**源文件**: [src/server/model/FriendModel.cpp](../src/server/model/FriendModel.cpp)

#### 方法列表

| 方法 | 功能 | SQL 示例 |
|------|------|----------|
| `insert(userid, friendid)` | 添加好友关系 | `INSERT INTO friend VALUES(?, ?)` |
| `query(userid)` | 查询好友列表 | `SELECT a.id, a.name, a.state FROM user a INNER JOIN friend b ON b.friendid = a.id WHERE b.userid = ?` |

#### 实现示例

```cpp
void FriendModel::insert(int userid, int friendid) {
    char sql[256] = {0};
    sprintf(sql, "insert into friend values(%d, %d)", userid, friendid);
    
    MySQL mysql;
    if (mysql.connect()) {
        mysql.update(sql);
    }
}

vector<User> FriendModel::query(int userid) {
    char sql[256] = {0};
    sprintf(sql,
            "select a.id, a.name, a.state from user a inner join friend b on "
            "b.friendid = a.id where b.userid = %d", userid);
    
    vector<User> vec;
    MySQL mysql;
    if (mysql.connect()) {
        MYSQL_RES *res = mysql.query(sql);
        if (res != NULL) {
            MYSQL_ROW row;
            while ((row = mysql_fetch_row(res)) != NULL) {
                User user;
                user.setId(atoi(row[0]));
                user.setName(row[1]);
                user.setState(row[2]);
                vec.push_back(user);
            }
            mysql_free_result(res);
        }
    }
    return vec;
}
```

### 4.3 GroupModel

**头文件**: [include/server/model/GroupModel.h](../include/server/model/GroupModel.h)  
**源文件**: [src/server/model/GroupModel.cpp](../src/server/model/GroupModel.cpp)

#### 方法列表

| 方法 | 功能 | SQL 示例 |
|------|------|----------|
| `create(Group&)` | 创建群组 | `INSERT INTO group(groupname, groupdesc) VALUES(...)` |
| `add(userid, groupid, role)` | 添加群成员 | `INSERT INTO groupuser VALUES(?, ?, ?)` |
| `query(userid)` | 查询用户所在群组及成员 | 两步查询：先查群组，再查成员 |
| `queryUsers(userid, groupid)` | 查询群成员 ID 列表 | `SELECT userid FROM groupuser WHERE groupid = ?` |

#### 实现示例

```cpp
vector<Group> GroupModel::query(int userid) {
    vector<Group> groupVec;
    
    // 1. 查询用户所在群组
    char sql[256] = {0};
    sprintf(sql,
            "select a.id, a.groupname, a.groupdesc from `group` a inner join "
            "`groupuser` b on a.id = b.groupid where b.userid = %d", userid);
    
    MySQL mysql;
    if (mysql.connect()) {
        MYSQL_RES *res = mysql.query(sql);
        if (res != NULL) {
            MYSQL_ROW row;
            while ((row = mysql_fetch_row(res)) != NULL) {
                Group group;
                group.setId(atoi(row[0]));
                group.setName(row[1]);
                group.setDesc(row[2]);
                groupVec.push_back(group);
            }
            mysql_free_result(res);
        }
    }
    
    // 2. 查询每个群组的成员
    for (Group &group : groupVec) {
        sprintf(sql,
                "select a.id, a.name, a.state, b.grouprole from `user` a inner "
                "join `groupuser` b on b.userid = a.id where b.groupid = %d",
                group.getId());
        MYSQL_RES *res = mysql.query(sql);
        if (res != NULL) {
            MYSQL_ROW row;
            while ((row = mysql_fetch_row(res)) != NULL) {
                GroupUser groupuser;
                groupuser.setId(atoi(row[0]));
                groupuser.setName(row[1]);
                groupuser.setState(row[2]);
                groupuser.setRole(row[3]);
                group.getUsers().push_back(groupuser);
            }
            mysql_free_result(res);
        }
    }
    return groupVec;
}
```

### 4.4 OfflineMsgModel

**头文件**: [include/server/model/OfflineMsgModel.h](../include/server/model/OfflineMsgModel.h)  
**源文件**: [src/server/model/OfflineMsgModel.cpp](../src/server/model/OfflineMsgModel.cpp)

#### 方法列表

| 方法 | 功能 | SQL 示例 |
|------|------|----------|
| `insert(id, msg)` | 存储离线消息 | `INSERT INTO offlinemessage VALUES(?, ?)` |
| `remove(id)` | 删除离线消息 | `DELETE FROM offlinemessage WHERE userid = ?` |
| `query(id)` | 查询离线消息 | `SELECT message FROM offlinemessage WHERE userid = ?` |

#### 实现示例

```cpp
void OfflineMsgModel::insert(int id, string msg) {
    char sql[256] = {0};
    sprintf(sql, "insert into offlinemessage values('%d', '%s')", id, msg.c_str());
    
    MySQL mysql;
    if (mysql.connect()) {
        mysql.update(sql);
    }
}

vector<string> OfflineMsgModel::query(int id) {
    char sql[256] = {0};
    sprintf(sql, "select message from offlinemessage where userid = %d", id);
    
    vector<string> vec;
    MySQL mysql;
    if (mysql.connect()) {
        MYSQL_RES *res = mysql.query(sql);
        if (res != NULL) {
            MYSQL_ROW row;
            while ((row = mysql_fetch_row(res)) != NULL) {
                vec.push_back(row[0]);
            }
            mysql_free_result(res);
        }
    }
    return vec;
}
```

---

## 5. 数据库表结构

### 完整建表语句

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

### ER 图

```
┌─────────────┐         ┌─────────────┐
│    user     │         │   friend    │
├─────────────┤         ├─────────────┤
│ PK id       │◄────────│ FK userid   │
│    name     │         │ FK friendid │
│    password │         └─────────────┘
│    state    │
└─────────────┘
       │
       │
       ▼
┌─────────────┐         ┌─────────────┐
│ groupuser   │         │   group     │
├─────────────┤         ├─────────────┤
│ FK groupid  │────────►│ PK id       │
│ FK userid   │         │    groupname│
│    grouprole│         │    groupdesc│
└─────────────┘         └─────────────┘

┌─────────────┐
│offlinemessage│
├─────────────┤
│ FK userid   │
│    message  │
└─────────────┘
```

---

## 6. 数据库连接配置

**源文件**: [src/server/database/Database.cpp](../src/server/database/Database.cpp)

### 配置参数

```cpp
static string server = "127.0.0.1";
static string user = "root";
static string password = "123456";
static string dbname = "gochat";
```

### 连接实现

```cpp
bool MySQL::connect() {
    MYSQL *p = mysql_real_connect(_conn, server.c_str(), user.c_str(), 
                                   password.c_str(), dbname.c_str(), 3306, nullptr, 0);
    if (p != nullptr) {
        mysql_query(_conn, "set names gbk");  // 设置字符编码
    }
    return p;
}
```

---

## 7. 设计说明

### ORM 设计特点

1. **简单映射**: 每个数据表对应一个实体类和一个 Model 类
2. **职责分离**: 实体类负责数据封装，Model 类负责数据库操作
3. **无连接池**: 每次操作创建新连接（生产环境建议使用连接池）

### 改进建议

| 问题 | 建议 |
|------|------|
| 无连接池 | 引入数据库连接池，减少连接开销 |
| SQL 注入风险 | 使用预处理语句 (prepared statement) |
| 硬编码配置 | 从配置文件读取数据库配置 |
| 无事务支持 | 添加事务管理功能 |
