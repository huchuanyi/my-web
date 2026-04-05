# 高驰玻璃后端管理系统

## 项目介绍
这是一个为高驰玻璃公司开发的后端管理系统，提供用户认证、产品管理和订单管理等功能。

## 技术栈
- Node.js
- Express
- MongoDB
- JWT

## 目录结构
```
backend/
├── middleware/
│   └── auth.js          # 认证中间件
├── models/
│   ├── User.js          # 用户模型
│   ├── Product.js       # 产品模型
│   └── Order.js         # 订单模型
├── routes/
│   ├── auth.js          # 认证路由
│   ├── products.js      # 产品路由
│   └── orders.js        # 订单路由
├── .env                 # 环境变量配置
├── package.json         # 项目配置
├── server.js            # 服务器入口
└── README.md            # 项目说明
```

## 安装步骤
1. 确保安装了Node.js和MongoDB
2. 克隆项目到本地
3. 进入backend目录
4. 安装依赖：
   ```bash
   npm install
   ```
5. 配置环境变量（.env文件）
6. 启动服务器：
   ```bash
   npm start
   ```

## API接口

### 认证接口
- POST /api/auth/register - 用户注册
- POST /api/auth/login - 用户登录

### 产品接口
- GET /api/products - 获取所有产品
- GET /api/products/:id - 获取单个产品
- POST /api/products - 创建产品（需要admin权限）
- PUT /api/products/:id - 更新产品（需要admin权限）
- DELETE /api/products/:id - 删除产品（需要admin权限）

### 订单接口
- GET /api/orders - 获取所有订单（需要admin权限）
- GET /api/orders/user - 获取用户订单
- GET /api/orders/:id - 获取单个订单
- POST /api/orders - 创建订单
- PUT /api/orders/:id - 更新订单状态（需要admin权限）
- DELETE /api/orders/:id - 删除订单（需要admin权限）

## 注意事项
- 确保MongoDB服务正在运行
- 配置正确的数据库连接字符串
- 使用有效的JWT密钥
- 生产环境中应修改.env文件中的敏感信息