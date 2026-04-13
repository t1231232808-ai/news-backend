# NewsAssistant Backend

基于 `FastAPI + SQLAlchemy Async + MySQL + Redis` 实现的新闻资讯后端服务，提供新闻分类、新闻列表、新闻详情、用户注册登录、收藏管理、浏览历史等接口能力，适合作为新闻资讯类 Web / 移动端应用的后端项目基础。

## 项目说明

本项目为学习型后端实践项目，采用分层结构组织代码，包含以下核心模块：

- 新闻模块：分类、列表、详情、相关新闻
- 用户模块：注册、登录、获取用户信息、资料更新、密码修改
- 收藏模块：收藏状态检查、添加收藏、取消收藏、收藏列表、清空收藏
- 历史模块：添加历史记录、历史列表、删除历史、清空历史
- 缓存模块：基于 Redis 缓存新闻分类、新闻列表、新闻详情、相关新闻

## 技术栈

- Python 3.12
- FastAPI
- Uvicorn
- SQLAlchemy 2.0
- aiomysql
- MySQL
- Redis
- Pydantic
- Passlib

## 项目结构

```text
NewsAssistant/
├─ main.py                 # 应用入口
├─ config/                 # 数据库、缓存配置
├─ routers/                # 路由层
├─ crud/                   # 数据访问层
├─ models/                 # ORM 模型层
├─ schemas/                # 请求/响应模型
├─ cache/                  # 业务缓存封装
├─ utils/                  # 鉴权、异常处理、统一响应等
└─ 项目物料/               # 学习资料、数据库 SQL、接口文档
```

## 实现功能

### 1. 用户相关

- 用户注册
- 用户登录
- Bearer Token 鉴权
- 获取用户信息
- 修改个人资料
- 修改密码

### 2. 新闻相关

- 获取新闻分类
- 获取新闻列表
- 获取新闻详情
- 获取相关新闻
- 更新新闻浏览量

### 3. 收藏相关

- 检查收藏状态
- 添加收藏
- 取消收藏
- 获取收藏列表
- 清空收藏列表

### 4. 历史记录相关

- 添加浏览历史
- 获取浏览历史列表
- 删除单条历史记录
- 清空历史记录

## 缓存设计

项目已接入 Redis，并对新闻高频读接口做缓存处理，当前包括：

- `news:categories`
- `news_list:{category_id}:{page}:{size}`
- `news:detail:{news_id}`
- `news:related:{news_id}:{category_id}`

缓存策略采用典型的旁路缓存模式：

1. 先查 Redis
2. 未命中再查 MySQL
3. 查询成功后回填 Redis

## 本地运行

### 1. 安装依赖

```bash
uv sync
```

可选：复制环境变量示例文件并按本地环境修改配置

```bash
cp .env.example .env
```

### 2. 准备数据库

- 安装并启动 MySQL
- 创建数据库，例如 `news_app`
- 导入 `项目物料/02-数据库sql文件/database.sql`

### 3. 准备 Redis

- 本地启动 Redis
- 默认连接配置位于 `config/cache_conf.py`

### 4. 启动服务

```bash
uv run uvicorn main:app --reload
```

服务默认地址：

- API: `http://127.0.0.1:8000`
- Swagger: `http://127.0.0.1:8000/docs`

## 后续可优化点

- 使用 `.env` 管理数据库、Redis、密钥等配置
- 增加单元测试和接口测试
- 完善日志记录与生产环境异常处理
- 优化缓存失效策略和浏览量统计方案
- 增强认证方案，例如引入 Access Token / Refresh Token

## 学习来源说明

本项目的学习和实现过程参考了以下视频课程内容：

- Bilibili: [https://www.bilibili.com/video/BV1zV2QBtE39/?spm_id_from=333.788.player.switch&amp;vd_source=0e7f12ba0af3bb10cfd5cdac9ffe0482&amp;p=38](https://www.bilibili.com/video/BV1zV2QBtE39/?spm_id_from=333.788.player.switch&vd_source=0e7f12ba0af3bb10cfd5cdac9ffe0482&p=38)
