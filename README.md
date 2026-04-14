# 图书角管理系统
# BookCorner-System
编写一个图书管理系统的全部流程

# BookCorner-System

[**项目标语**：一站式图书管理解决方案，让书籍管理变得简单高效]

## 项目简介

**BookCorner-System** 是一个现代化的Web应用，专为图书馆、书店和个人藏书爱好者设计，提供全面的书籍管理、借阅记录和用户管理功能。系统采用前后端分离架构，支持多用户角色管理，具备完善的权限控制系统，确保数据安全。

## 技术栈

- **前端**：React + Redux + Ant Design
- **后端**：Node.js + Express + MongoDB
- **数据库**：MongoDB Atlas（云数据库服务）
- **其他工具**：Webpack, Babel, ESLint, Jest

## 快速开始

1. **克隆项目**
   ```bash
   git clone https://github.com/your-username/BookCorner-System.git
   ```

2. **安装依赖**
   ```bash
   # 进入项目目录
   cd BookCorner-System
   
   # 安装前端依赖
   cd frontend
   npm install
   
   # 安装后端依赖
   cd ../backend
   npm install
   ```

3. **配置环境变量**
   - 在`backend`目录下创建`.env`文件
   - 添加以下配置（根据实际情况修改）：
     ```
     MONGODB_URI=your_mongodb_atlas_connection_string
     PORT=5000
     JWT_SECRET=your_jwt_secret_key
     ```

4. **启动项目**
   ```bash
   # 启动后端服务器
   cd backend
   npm start
   
   # 在新终端窗口中启动前端开发服务器
   cd ../frontend
   npm start
   ```

5. **访问系统**
   - 前端：`http://localhost:3000`
   - 后端API文档：`http://localhost:5000/api-docs`

## 使用说明

### 用户角色
- **管理员**：管理用户、书籍分类、系统设置
- **图书管理员**：管理书籍、处理借阅请求
- **普通用户**：浏览书籍、借阅归还、查看个人记录

### 核心功能
- **书籍管理**：添加、编辑、删除书籍，支持ISBN自动获取书籍信息
- **借阅系统**：在线借阅、归还、续借，自动计算逾期费用
- **用户管理**：注册、登录、个人信息管理、权限控制
- **统计报表**：借阅统计、热门书籍、用户活跃度分析

## 贡献指南

1. **创建分支**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **提交修改**
   ```bash
   git commit -m "feat: 添加新功能描述"
   ```

3. **推送分支**
   ```bash
   git push origin feature/your-feature-name
   ```

4. **提交PR**
   - 在GitHub上创建Pull Request
   - 确保代码通过所有测试
   - 遵循项目代码规范（参考[CODESTYLE.md](CODESTYLE.md)）

## 常见问题与解决方案

### 无法启动后端服务器
- **问题**：`Error: EADDRINUSE: address already in use`
- **解决方案**：更改`.env`文件中的`PORT`值，或使用`lsof -i :5000`查找并终止占用端口的进程

### 前端无法连接后端
- **问题**：`CORS error`或`Network error`
- **解决方案**：检查`frontend/src/config.js`中的`API_BASE_URL`是否正确指向后端地址

### 数据库连接问题
- **问题**：`MongoDB connection error`
- **解决方案**：验证`.env`文件中的`MONGODB_URI`是否正确，确保MongoDB Atlas已添加当前IP到白名单

## 许可证

本项目采用[MIT许可证](LICENSE)，详情请参阅[许可证文件](LICENSE)。

## 联系方式

- **作者**：BookCorner开发团队
- **邮箱**：team@bookcorner.system
- **项目仓库**：[https://github.com/your-username/BookCorner-System](https://github.com/your-username/BookCorner-System)
- **文档中心**：[https://bookcorner.system/docs](https://bookcorner.system/docs)

## 鸣谢

感谢以下开源项目对本系统的支持：
- [React](https://reactjs.org/)
- [Express](https://expressjs.com/)
- [MongoDB](https://www.mongodb.com/)
- [Ant Design](https://ant.design/)