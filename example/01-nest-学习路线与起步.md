# 01｜Nest 学习路线与起步

> 全局的学习阶段划分、章节列表、全局规范等内容已经集中放到了 `00-总纲-Nest-学习路线.md` 中。  
> 你可以把这一章当成：“把项目跑起来 + 写出第一个接口”的完整闭环。

---

## 1. 本节目标

读完并完成练习后，你应该能：

- **拉起一个标准的 Nest 项目（基于 Nest CLI + pnpm）**
- **理解入口文件 `main.ts`、根模块 `AppModule`、控制器 `AppController` 的职责**
- **实现两个基础接口：`GET /` 和 `GET /api/info`**
- **用浏览器或 curl 验证接口是否正常工作**

---

## 2. 前置准备

### 2.1 基础要求

- **JavaScript / TypeScript：**  
  - 熟悉 ES6+（解构、Promise、async/await、class 等）  
  - TypeScript 基本类型、接口、类、泛型、装饰器有大致概念（不需要非常精通）
- **Node 基础：**
  - 知道 `npm` / `yarn` / `pnpm` 的基本用法
  - 了解 Node 的事件循环、常见模块（`fs`、`http`）大致做什么即可

后续示例会默认你**已经熟悉 TS**，我只在与 Nest 强相关的 TS 用法（比如装饰器、泛型、类型推断的小坑）上额外补充说明。

### 2.2 开发环境

建议：

- **Node 版本：** 22.x（长期支持版本 LTS 即可）
- **包管理器：** 全程统一使用 `pnpm`
- **编辑器：** VSCode / Cursor（你现在就在用 Cursor 👍）

安装 Nest CLI（后面会大量使用，依然用 `npm` 全局安装即可）：

```bash
npm install -g @nestjs/cli
```

> **说明：**  
> `@nestjs/cli` 是官方脚手架工具，用来创建项目、生成模块、控制器、服务等。  
> 即使你作为高级前端，更推荐用 CLI 起手，保持目录结构和官方一致。

---

## 3. 用 Nest 创建第一个项目

### 3.1 创建项目

在你习惯的目录下执行（例如 `e:\web`）：

```bash
nest new task-manager
```

CLI 会问你：

- 选择包管理器时请选择 `pnpm`（后续所有命令我都用 `pnpm`）

执行完后，大致目录结构（部分）如下：

```txt
task-manager
├─ src
│  ├─ app.controller.ts
│  ├─ app.module.ts
│  └─ main.ts
├─ package.json
└─ tsconfig.json
```

**重要文件说明（前端视角理解）：**

- `main.ts`：项目入口，相当于前端的 `main.tsx` / `index.tsx`，负责启动应用
- `app.module.ts`：根模块，相当于 Angular 的 `AppModule`，管理整个应用的模块依赖
- `app.controller.ts`：控制器，负责定义路由和处理请求（类似 `Next.js` 的 route handler 或 express 的 router）

### 3.2 启动项目

进入项目目录：

```bash
cd task-manager
pnpm run start:dev
```

默认监听在 `http://localhost:3000`。  
浏览器访问后你会看到 `"Hello World!"` 的返回。

---

## 4. 快速拆解入口代码（带注释）

> 以下代码是 Nest 默认生成的，关键点我会用注释说明。

### 4.1 `main.ts`

```ts
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  // 创建一个 Nest 应用实例，根模块是 AppModule
  const app = await NestFactory.create(AppModule);

  // 监听 3000 端口
  await app.listen(3000);
}

bootstrap();
```

和前端类比：

- `NestFactory.create(AppModule)` 有点像 `ReactDOM.createRoot(<App />)`，只是这里是后端框架的应用实例。
- `app.listen(3000)` 就是启动 HTTP 服务器。

### 4.2 `app.module.ts`

```ts
// src/app.module.ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';

@Module({
  imports: [], // 其他模块在这里引入
  controllers: [AppController], // 当前模块包含的控制器
  providers: [], // 当前模块提供的 service / provider
})
export class AppModule {}
```

和前端类比：

- `@Module` 装饰器就像 Angular 的 `@NgModule`。  
- 你可以把一个后端业务（如“用户模块”、“订单模块”）当作一个 module 来组织，便于拆分与复用。

### 4.3 `app.controller.ts`

```ts
// src/app.controller.ts
import { Controller, Get } from '@nestjs/common';

@Controller() // 默认前缀是 '/'
export class AppController {
  @Get() // 对应 GET / 请求
  getHello(): string {
    return 'Hello World!';
  }
}
```

注意两处装饰器：

- `@Controller()`：标记类是一个控制器，可以接收路由请求
- `@Get()`：标记方法处理 GET 请求

你可以直接在浏览器访问：

- `http://localhost:3000/` → 会命中这个 `getHello` 方法，返回 `"Hello World!"`

---

## 5. 第一个小练习（附参考答案）

> 练习目标：  
> 感受 Nest 路由、控制器、TS 类型的组合使用。

### 5.1 练习要求

在现有项目中：

1. 新增一个路由：`GET /api/info`  
1. 要求返回一个 JSON 对象，例如：

```json
{
  "name": "task-manager",
  "version": "1.0.0",
  "author": "你的名字"
}
```

1. 使用 TypeScript 为返回值定义一个接口 `AppInfo`。

> **提示：**  
> 可以继续在 `AppController` 里写，也可以新建一个控制器文件。为简单起见，这里建议先写在现有的 `AppController` 里。

### 5.2 参考答案（写法之一）

```ts
// src/app.controller.ts
import { Controller, Get } from '@nestjs/common';

// 定义返回数据的 TypeScript 接口
interface AppInfo {
  name: string;
  version: string;
  author: string;
}

@Controller()
export class AppController {
  @Get()
  getHello(): string {
    return 'Hello World!';
  }

  // 新增一个 GET /api/info 路由
  @Get('api/info')
  getInfo(): AppInfo {
    return {
      name: 'task-manager',
      version: '1.0.0',
      author: '你的名字',
    };
  }
}
```

> **检查方式：**
>
> - 浏览器访问 `http://localhost:3000/api/info`  
> - 或用 Postman / curl 测试：  
>
> ```bash
> curl http://localhost:3000/api/info
> ```

---

## 6. 思考题（不用现在写代码）

- **思考 1：**  
  你在前端项目中会如何组织“模块”（例如用户模块、文章模块）？和现在 Nest 的 `Module` 概念有何相似之处？

- **思考 2：**  
  目前 `AppController` 里直接返回数据，如果逻辑变复杂（例如要查数据库、读配置、做权限校验），你会想把哪些部分拆出去？你会如何命名这些类 / 文件？

> 后续章节会围绕这些问题，逐步引入：**Service（服务层）、依赖注入（DI）、模块拆分、DTO 和验证、数据库访问、认证授权** 等。

---

## 7. 接下来我会怎么安排后续章节

如果你觉得这一节的**讲解深度、注释风格、练习 + 答案形式**符合你的预期，后续我会按下面的结构继续写：

- **第 2 章：依赖注入与模块化设计**
  - `@Module`、`@Injectable`、Service 的拆分
  - 业务层与控制器的职责划分
  - 多模块项目结构示例（如：`users`、`posts`）
- **第 3 章：配置管理与中间件**
  - `ConfigModule`、环境变量、多环境配置
  - 全局中间件（日志、CORS、请求 ID）
- **第 4 章：数据库与 TypeORM / Prisma**
  - 连接数据库（PostgreSQL / MySQL / SQLite）
  - 实体、迁移、关系（一对多、多对多）
- **第 5 章：RESTful API 设计与 DTO 验证**
  - DTO、`class-validator`、`class-transformer`
  - 分页 / 排序 / 过滤的 API 设计
- ……

你先看看这个 `01` 文件的结构和风格是否 OK，如果没问题，我就按照这个风格继续在 `example` 目录下补全后续章节。
