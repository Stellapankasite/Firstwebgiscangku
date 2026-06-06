# WebGIS 项目

三层架构：前端展示 + Python 数据处理 + Java 后端服务

## 项目简介

本项目采用前后端分离架构，实现地理信息系统（GIS）数据处理与可视化功能。

## 技术栈

| 层次 | 技术选型 | 说明 |
|------|---------|------|
| 前端 | Vite + JavaScript | 轻量级 Web 应用开发框架 |
| 数据处理 | Python + Pandas + GeoPandas | 地理空间数据处理与分析 |
| 后端 | Java 21 + Spring Boot 3.2 | RESTful API 服务 |
| 构建工具 | Maven | Java 项目构建管理 |

## 详细目录结构

```
webgis开发/test1/
│
├── README.md                    # 项目说明文档
├── .gitignore                   # Git 忽略配置
│
├── frontend/                   # 前端模块
│   ├── package.json             # NPM 依赖配置
│   ├── vite.config.js           # Vite 构建配置
│   ├── index.html               # 入口 HTML 文件
│   ├── public/                  # 静态资源目录
│   └── src/                     # 源代码目录
│       └── main.js              # 主入口文件
│
├── python-data/                # Python 数据处理模块
│   ├── requirements.txt         # Python 依赖包
│   ├── setup.py                 # 包安装配置
│   ├── src/                     # 源代码目录
│   │   ├── __init__.py          # 包初始化
│   │   └── data_processor.py    # 数据处理器
│   └── tests/                   # 测试目录
│
└── java-backend/                # Java 后端模块
    ├── pom.xml                  # Maven 项目配置
    └── src/
        ├── main/
        │   ├── java/com/webgis/ # Java 源码
        │   │   └── Application.java  # Spring Boot 启动类
        │   └── resources/        # 资源配置
        │       └── application.properties  # 应用配置
        └── test/
            └── java/             # 测试源码目录
```

## 各模块说明

### 前端模块 (frontend/)

负责用户界面展示与交互。

- **框架**: Vite 5.x + 原生 JavaScript
- **端口**: 3000
- **代理**: `/api` 请求转发至后端 `http://localhost:8080`

### Python 数据处理模块 (python-data/)

负责地理空间数据处理与分析。

- **依赖**: Pandas, GeoPandas, NumPy
- **功能**: 地理数据处理、统计分析

### Java 后端模块 (java-backend/)

提供 RESTful API 接口服务。

- **框架**: Spring Boot 3.2
- **端口**: 8080
- **JDK**: Java 21

## 环境要求

- **Node.js**: v24.x
- **Python**: 3.12+
- **Java**: JDK 21+
- **Maven**: 3.9+
- **Git**: 2.54+

## 开发指南

### 1. 前端开发

```bash
cd frontend
npm install
npm run dev
```

### 2. Python 数据处理

```bash
cd python-data
pip install -r requirements.txt
```

### 3. Java 后端启动

```bash
cd java-backend
mvn spring-boot:run
```

## 提交规范

本项目采用 Conventional Commits 规范：

| 类型 | 说明 |
|------|------|
| `feat:` | 新功能 |
| `fix:` | 修复 bug |
| `docs:` | 文档更新 |
| `style:` | 代码格式 |
| `refactor:` | 重构 |
| `test:` | 测试相关 |

## License

MIT
