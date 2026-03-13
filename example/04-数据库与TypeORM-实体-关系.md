# 04｜数据库与 TypeORM：实体与关系（为 task-manager 上“真库”）

> 本章开始，我们把 `task-manager` 的任务数据从“内存数组”迁移到**真实数据库**。  
> 选型：以 **PostgreSQL + TypeORM** 为例（换成 MySQL/SQLite 也类似，差别主要在连接配置）。

---

## 1. 本节目标

完成本章后，你应该能：

- **为 Nest 项目接入 TypeORM 并连接数据库**
- **定义实体（Entity），理解实体与表的映射关系**
- **实现最基础的 CRUD：从数据库读写任务数据，而不是内存数组**
- **保留上一章的模块/Service/Controller 结构，只替换数据访问层**

---

## 2. 数据库准备与依赖安装

### 2.1 安装 PostgreSQL（思路）

你可以使用任意一种方式安装 Postgres，例如：

- 本地安装（官方安装包）
- Docker（推荐）

Docker 示例（可选）：

```bash
docker run --name task-manager-postgres -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_USER=postgres -e POSTGRES_DB=task_manager \
  -p 5432:5432 -d postgres:16
```

> 只要你有一个可连的 Postgres 实例，后面连接配置按实际情况填即可。

### 2.2 安装 TypeORM 相关依赖

在项目根目录执行：

```bash
pnpm add @nestjs/typeorm typeorm pg
```

- `@nestjs/typeorm`：Nest 对 TypeORM 的整合包。
- `typeorm`：ORM 核心。
- `pg`：PostgreSQL 驱动。

---

## 3. 配置 TypeORM 与数据库连接

我们沿用上一章的 `ConfigModule`，在 `.env` 中加入数据库配置：

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_NAME=task_manager
```

在 `src/app.module.ts` 中引入 `TypeOrmModule`：

```ts
// src/app.module.ts
import { Module, MiddlewareConsumer, NestModule } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AppController } from './app.controller';
import { TasksModule } from './tasks/tasks.module';
import { LoggingMiddleware } from './common/logging.middleware';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: ['.env'],
    }),
    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        type: 'postgres',
        host: configService.get<string>('DB_HOST'),
        port: Number(configService.get<string>('DB_PORT') ?? 5432),
        username: configService.get<string>('DB_USERNAME'),
        password: configService.get<string>('DB_PASSWORD'),
        database: configService.get<string>('DB_NAME'),
        autoLoadEntities: true, // 自动加载通过 TypeOrmModule.forFeature 注册的实体
        synchronize: true, // 开发环境可以打开，生产环境建议关闭
      }),
    }),
    TasksModule,
  ],
  controllers: [AppController],
  providers: [],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggingMiddleware).forRoutes('*');
  }
}
```

> `synchronize: true` 会在应用启动时自动根据实体创建/更新表结构，方便开发调试；  
> 上生产环境通常会关闭，并使用迁移（migration）管理表结构变更。

---

## 4. 定义 Task 实体

在 `tasks` 模块中为任务定义实体。可以新建一个实体文件：

```txt
src/tasks
├─ task.entity.ts
├─ tasks.controller.ts
├─ tasks.module.ts
└─ tasks.service.ts
```

`src/tasks/task.entity.ts`：

```ts
// src/tasks/task.entity.ts
import { Column, Entity, PrimaryGeneratedColumn } from 'typeorm';

export type TaskStatus = 'open' | 'in_progress' | 'done';

@Entity({ name: 'tasks' })
export class TaskEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 255 })
  title: string;

  @Column({ type: 'text' })
  description: string;

  @Column({ type: 'varchar', length: 20 })
  status: TaskStatus;
}
```

说明：

- `@Entity({ name: 'tasks' })`：映射到数据库中的 `tasks` 表。
- `@PrimaryGeneratedColumn()`：自增主键。
- `@Column`：映射字段类型和约束（这里使用了 Postgres 常用类型）。

---

## 5. 让 `TasksModule` 使用 `TypeOrmModule.forFeature`

编辑 `src/tasks/tasks.module.ts`，注册实体：

```ts
// src/tasks/tasks.module.ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { TasksController } from './tasks.controller';
import { TasksService } from './tasks.service';
import { TaskEntity } from './task.entity';

@Module({
  imports: [TypeOrmModule.forFeature([TaskEntity])],
  controllers: [TasksController],
  providers: [TasksService],
})
export class TasksModule {}
```

`TypeOrmModule.forFeature([TaskEntity])` 会为 `TaskEntity` 提供一个仓储（Repository），可以通过依赖注入在 Service 中使用。

---

## 6. 在 `TasksService` 中使用 `Repository`

修改 `src/tasks/tasks.service.ts`，从使用内存数组改为使用 `Repository`：

```ts
// src/tasks/tasks.service.ts
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { TaskEntity, TaskStatus } from './task.entity';

@Injectable()
export class TasksService {
  constructor(
    @InjectRepository(TaskEntity)
    private readonly taskRepository: Repository<TaskEntity>,
  ) {}

  findAll(): Promise<TaskEntity[]> {
    return this.taskRepository.find();
  }

  findOne(id: number): Promise<TaskEntity | null> {
    return this.taskRepository.findOne({ where: { id } });
  }

  findByStatus(status: TaskStatus): Promise<TaskEntity[]> {
    return this.taskRepository.find({ where: { status } });
  }
}
```

关键点：

- `@InjectRepository(TaskEntity)`：注入该实体对应的 `Repository<TaskEntity>`。
- `find` / `findOne`：TypeORM 提供的基础查询方法。
- 返回类型现在是 `Promise<...>`（异步），后续 Controller 也要跟着调整。

---

## 7. 更新 `TasksController` 以支持异步返回

`TasksController` 需要从同步方法改成返回 `Promise`：

```ts
// src/tasks/tasks.controller.ts
import { Controller, Get, Param, ParseIntPipe } from '@nestjs/common';
import { TasksService } from './tasks.service';
import { TaskEntity, TaskStatus } from './task.entity';

@Controller('tasks')
export class TasksController {
  constructor(private readonly tasksService: TasksService) {}

  @Get()
  findAll(): Promise<TaskEntity[]> {
    return this.tasksService.findAll();
  }

  @Get(':id')
  async findOne(
    @Param('id', ParseIntPipe) id: number,
  ): Promise<TaskEntity | null> {
    const task = await this.tasksService.findOne(id);
    // 下一章会用异常过滤器改成抛 NotFoundException
    return task;
  }

  @Get('status/:status')
  findByStatus(
    @Param('status') status: TaskStatus,
  ): Promise<TaskEntity[]> {
    return this.tasksService.findByStatus(status);
  }
}
```

说明：

- Nest 能自动处理返回 `Promise` 的方法，直接将 resolved 的结果作为响应体。
- 后续在 DTO 章节中，我们会将实体与返回 DTO 做更清晰的区分（避免直接对外暴露实体结构）。

---

## 8. 初始化一些任务数据（开发环境便利做法）

为了方便开发，你可以在应用启动时检查 `tasks` 表是否为空，如果为空则插入一些种子数据（seed）。  
这里用一个简单做法：在 `TasksService` 中增加一个初始化方法，并在模块构造时调用。

在 `TasksService` 中添加：

```ts
// src/tasks/tasks.service.ts（片段）
import { OnModuleInit } from '@nestjs/common';

@Injectable()
export class TasksService implements OnModuleInit {
  constructor(
    @InjectRepository(TaskEntity)
    private readonly taskRepository: Repository<TaskEntity>,
  ) {}

  async onModuleInit() {
    const count = await this.taskRepository.count();
    if (count === 0) {
      await this.taskRepository.save([
        {
          title: '学习 Nest 基础',
          description: '搭建项目、理解模块和控制器',
          status: 'open',
        },
        {
          title: '实现 tasks 模块',
          description: '拆分 Service 和 Controller，熟悉依赖注入',
          status: 'in_progress',
        },
        {
          title: '设计任务状态流转',
          description: '为任务添加状态变更接口和规则',
          status: 'done',
        },
      ]);
    }
  }
}
```

说明：

- `implements OnModuleInit`：允许在模块初始化时执行逻辑。
- `count()` 为 0 时插入初始数据，仅在第一次启动时有效（或清空表后）。

> 更正式的做法是使用迁移 + 专门的 seed 脚本，这里先用简单方式帮你在开发阶段快速看到数据。

---

## 9. 小练习：为任务增加“截止时间”和“优先级”

> 练习目标：  
> 练习修改实体、同步数据库结构、扩展查询逻辑。

### 9.1 需求说明

1. 为任务增加字段：
   - `dueDate: Date | null`（截止时间，可为空）
   - `priority: 'low' | 'medium' | 'high'`
1. 在实体、数据库中同步这两个字段。
1. 修改 `onModuleInit` 的 seed 数据，为每条任务设置合理的 `dueDate` 与 `priority`。
1. 新增一个接口：
   - `GET /tasks/priority/:priority`
   - 返回所有匹配优先级的任务列表。

### 9.2 参考答案思路（不展开全部代码）

大致步骤：

- 修改 `TaskEntity`：
  - 使用 `@Column({ type: 'timestamptz', nullable: true })` 存储 `dueDate`。
  - 使用 `@Column({ type: 'varchar', length: 10 })` 存储 `priority`。
- 更新 `TasksService`：
  - 为 `TaskStatus` 同级新增 `TaskPriority` 类型。
  - 添加 `findByPriority(priority: TaskPriority)` 方法。
- 更新 `TasksController`：
  - 新增 `GET /tasks/priority/:priority` 路由。
- 重启应用，借助 `synchronize: true` 自动调整表结构（再次强调：生产环境应使用迁移）。

> 如果你愿意，可以自己先写代码实现，实在不想亲手敲，再让 AI 按上述要求帮你生成具体实现，然后你做 code review。

---

## 10. 思考题（为后续 DTO、验证与权限做准备）

- **思考 1：**  
  当前 Controller 直接返回实体（Entity）。在真实项目中，你会不会希望对外暴露一个“只包含必要字段”的 DTO？例如：不暴露内部 ID、创建时间等。

- **思考 2：**  
  现在还没有写“创建任务”的接口。如果要实现 `POST /tasks`，你会如何设计请求体？哪些字段必填、哪些可选？如何在 Service 层里做参数校验和业务约束？

- **思考 3：**  
  考虑将来加“用户系统”和“权限控制”：  
  - 某些任务只允许创建者查看/编辑；  
  - 管理员可以查看所有任务。  
  你觉得在当前结构下，应该在什么层次处理权限？（Controller、Guard、Service 中的业务逻辑，还是多层配合？）

> 下一章我们会引入 **DTO、验证（`class-validator`）、`@nestjs/swagger`**，让接口输入输出更加规范化，也为后续认证授权和前后端协作打基础。 

