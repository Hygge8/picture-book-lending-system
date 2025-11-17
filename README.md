# 儿童绘本借阅系统 (Picture Book Lending System)

本项目是基于 **Spring Boot 2.7.x** 和 **Thymeleaf** 实现的儿童绘本借阅系统。

## 技术栈

*   **后端框架:** Spring Boot 2.7.x
*   **编程语言:** Java 11+
*   **数据库:** MySQL (项目配置中保留，开发时使用 H2 内存数据库)
*   **持久层:** Spring Data JPA
*   **安全框架:** Spring Security
*   **前端模板:** Thymeleaf + Bootstrap 5
*   **构建工具:** Maven

## 系统功能

系统主要分为 **读者** 和 **管理员** 两个角色。

| 模块 | 读者 (ROLE_USER) | 管理员 (ROLE_ADMIN) |
| :--- | :--- | :--- |
| **用户管理** | 注册、登录、查看个人借阅记录 | - |
| **绘本管理** | 浏览绘本列表、借阅、归还 | 绘本信息（增删改查）、库存管理 |
| **分类管理** | - | 分类（增删改查） |
| **借阅管理** | 查看借阅记录、归还 | 查看所有借阅记录、查看超期记录 |

## 数据库设计 (MySQL)

项目采用以下核心表结构：

1.  `users`: 用户表 (包含 `username`, `password`, `role`)
2.  `books`: 绘本信息表 (包含 `title`, `author`, `total_stock`, `available_stock`)
3.  `categories`: 绘本分类表
4.  `book_category`: 绘本与分类关联表 (多对多)
5.  `borrow_records`: 借阅记录表 (包含 `user_id`, `book_id`, `borrow_date`, `due_date`, `status`)

## 运行项目

### 1. 准备工作

1.  **Java 环境:** 确保安装了 Java 11 或更高版本。
2.  **MySQL 数据库:** 创建名为 `picture_book_lending_system` 的数据库。
3.  **配置:** 修改 `src/main/resources/application.properties` 中的 MySQL 连接信息。

    ```properties
    spring.datasource.url=jdbc:mysql://localhost:3306/picture_book_lending_system?useSSL=false&serverTimezone=UTC
    spring.datasource.username=root
    spring.datasource.password=
    ```

### 2. 启动应用

使用 Maven 启动应用：

```bash
mvn spring-boot:run
```

### 3. 访问系统

应用默认运行在 `http://localhost:8080`。

*   **登录/注册:** 访问 `http://localhost:8080/login`
*   **默认用户:**
    *   **管理员:** `admin` / `adminpass`
    *   **普通用户:** `user1` / `userpass`

## 核心代码结构

```
src/main/java/com/manus/pbls/
├── config/
│   ├── DataInitializer.java        # 初始化管理员和测试用户
│   └── SecurityConfig.java         # Spring Security 配置
├── controller/
│   ├── AdminController.java        # 管理员功能控制器
│   ├── AuthController.java         # 登录注册控制器
│   └── UserController.java         # 普通用户功能控制器
├── model/
│   ├── Book.java                   # 绘本实体
│   ├── BorrowRecord.java           # 借阅记录实体
│   ├── Category.java               # 分类实体
│   └── User.java                   # 用户实体
├── repository/                     # JPA Repository 接口
├── service/
│   ├── impl/
│   │   ├── BookServiceImpl.java    # 绘本和分类服务实现
│   │   └── BorrowServiceImpl.java  # 借阅服务实现
│   ├── BookService.java
│   ├── BorrowService.java
│   └── UserService.java
└── PictureBookLendingSystemApplication.java # 主应用
```
