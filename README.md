# 在线聊天与群组管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/59675) · [GitHub](https://github.com/ouyangxiaobai/online-chat-rooms) · [Gitee](https://gitee.com/asdfasdasdfe/online-chat-rooms)

项目把聊天账号、群组和消息分开管理。AccountController 处理账号资料，GroupController 管理群组，MsgController 负责消息相关请求。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 会话列表

![会话列表](docs/1.jpg)

### 聊天窗口

![聊天窗口](docs/2.jpg)

### 管理概览

![管理概览](docs/3.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 14 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_chatonline CHARACTER SET utf8mb4;
USE db_chatonline;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven，在 [开发配置](src/main/resources/application-dev.properties) 设置本地数据库，创建可写的 local/photos 与 local/backup 目录。在项目根目录运行 `mvn spring-boot:run`，默认端口 8081，启动类为 com.yuanlrc.base.App。

**授权与隐私**　原项目的订单校验会使用订单号、手机号和设备 MAC 地址，向外部服务发送验证请求。验证请求改为 HTTPS，未验证原服务是否支持，无法连接时请联系服务提供方。原有验证逻辑保留，密钥改从 OA_AUTH_KEY 环境变量读取，需取得服务提供方授权并配置合法密钥。请在隔离环境中阅读代码，不要提交真实个人信息。

请勿将本机数据库口令提交到仓库。

## 功能检查

在两个独立浏览器会话中使用虚构账号，建立测试群组并发送短消息。重新进入会话后核对消息顺序与成员列表。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
