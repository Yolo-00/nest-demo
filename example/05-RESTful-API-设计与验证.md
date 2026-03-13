# 05｜RESTful API 设计与验证（DTO、校验与 Swagger）

> 本章在已有的 `tasks` 数据库基础上，补齐“一个像样 REST API”应该具备的几件事：  
> - DTO（数据传输对象）与实体分离  
> - 请求参数验证（`class-validator` + 管道）  
> - 基本的分页 / 过滤参数设计  
> - 使用 `@nestjs/swagger` 自动生成接口文档，方便前端与 AI 使用

---

## 1. 本节目标

完成本章后，你应该能：

- **为 `tasks` 模块设计创建/更新的 DTO，并加上字段级验证**
- **使用全局验证管道，让无效请求在进入 Controller 前就被拦截**
- **为列表接口设计简单的分页与过滤参数**
- **接入 `@nestjs/swagger`，在浏览器中浏览 API 文档**

---

## 2. 安装 DTO 与验证相关依赖

在项目根目录安装：

```bash
pnpm add class-validator class-transformer @nestjs/swagger swagger-ui-express
```

- `class-validator`：基于装饰器的验证库。
- `class-transformer`：配合验证，对请求体进行自动转换。
- `@nestjs/swagger`：Nest 的 Swagger 整合。
- `swagger-ui-express`：Swagger UI 依赖。

---

## 3. 定义 DTO：创建与更新任务

我们为 `tasks` 模块新增一个 DTO 文件：

```txt
src/tasks
├─ dto
│  ├─ create-task.dto.ts
│  └─ update-task.dto.ts
├─ task.entity.ts
├─ tasks.controller.ts
├─ tasks.module.ts
└─ tasks.service.ts
```

`src/tasks/dto/create-task.dto.ts`：

```ts
// src/tasks/dto/create-task.dto.ts
import { IsIn, IsNotEmpty, IsOptional, IsString, MaxLength } from 'class-validator';
import { TaskStatus } from '../task.entity';

export class CreateTaskDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(255)
  title: string;

  @IsString()
  @IsNotEmpty()
  description: string;

  @IsIn(['open', 'in_progress', 'done'])
  @IsOptional()
  status?: TaskStatus;
}
```

`src/tasks/dto/update-task.dto.ts`：

```ts
// src/tasks/dto/update-task.dto.ts
import {
  IsIn,
  IsOptional,
  IsString,
  MaxLength,
} from 'class-validator';
import { TaskStatus } from '../task.entity';

export class UpdateTaskDto {
  @IsString()
  @IsOptional()
  @MaxLength(255)
  title?: string;

  @IsString()
  @IsOptional()
  description?: string;

  @IsIn(['open', 'in_progress', 'done'])
  @IsOptional()
  status?: TaskStatus;
}
```

> 注意：这里通过 `IsOptional` 和 `IsNotEmpty` 控制必填/可选字段。  
> `status` 在创建时可以缺省，默认 `open`，更新时也是可选。

---

## 4. 启用全局验证管道

在 `src/main.ts` 中引入并启用 `ValidationPipe`：

```ts
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ConfigService } from '@nestjs/config';
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true, // 自动剔除 DTO 中未定义的字段
      forbidNonWhitelisted: true, // 如果请求中带有 DTO 未定义字段，则抛出异常
      transform: true, // 自动将 payload 转换为 DTO 实例
    }),
  );

  const configService = app.get(ConfigService);
  const port = Number(configService.get<string>('APP_PORT') ?? 3000);

  await app.listen(port);
  console.log(`Application is running on: http://localhost:${port}`);
}

bootstrap();
```

> 这样，所有使用 DTO 的控制器方法都会自动得到验证支持。

---

## 5. 在 `TasksService` 中实现创建与更新逻辑

在 `src/tasks/tasks.service.ts` 中补充创建和更新方法：

```ts
// src/tasks/tasks.service.ts（片段）
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { TaskEntity, TaskStatus } from './task.entity';
import { CreateTaskDto } from './dto/create-task.dto';
import { UpdateTaskDto } from './dto/update-task.dto';

@Injectable()
export class TasksService {
  constructor(
    @InjectRepository(TaskEntity)
    private readonly taskRepository: Repository<TaskEntity>,
  ) {}

  // ... findAll / findOne / findByStatus 略

  async create(createTaskDto: CreateTaskDto): Promise<TaskEntity> {
    const task = this.taskRepository.create({
      ...createTaskDto,
      status: createTaskDto.status ?? 'open',
    });
    return this.taskRepository.save(task);
  }

  async update(
    id: number,
    updateTaskDto: UpdateTaskDto,
  ): Promise<TaskEntity | null> {
    const task = await this.taskRepository.findOne({ where: { id } });
    if (!task) {
      return null;
    }
    Object.assign(task, updateTaskDto);
    return this.taskRepository.save(task);
  }

  async remove(id: number): Promise<boolean> {
    const result = await this.taskRepository.delete(id);
    return result.affected !== 0;
  }
}
```

---

## 6. 在 `TasksController` 中暴露 CRUD 接口

在 `src/tasks/tasks.controller.ts` 中补充：

```ts
// src/tasks/tasks.controller.ts（只展示新增部分）
import {
  Body,
  Controller,
  Delete,
  Get,
  Param,
  ParseIntPipe,
  Patch,
  Post,
} from '@nestjs/common';
import { TasksService } from './tasks.service';
import { TaskEntity, TaskStatus } from './task.entity';
import { CreateTaskDto } from './dto/create-task.dto';
import { UpdateTaskDto } from './dto/update-task.dto';

@Controller('tasks')
export class TasksController {
  constructor(private readonly tasksService: TasksService) {}

  // ... 原有 findAll / findOne / findByStatus 略

  @Post()
  create(@Body() createTaskDto: CreateTaskDto): Promise<TaskEntity> {
    return this.tasksService.create(createTaskDto);
  }

  @Patch(':id')
  async update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateTaskDto: UpdateTaskDto,
  ): Promise<TaskEntity | null> {
    return this.tasksService.update(id, updateTaskDto);
  }

  @Delete(':id')
  async remove(
    @Param('id', ParseIntPipe) id: number,
  ): Promise<{ success: boolean }> {
    const success = await this.tasksService.remove(id);
    return { success };
  }
}
```

> 此时，若请求体字段不符合 DTO 定义（缺少必填字段、类型错误等），会被 `ValidationPipe` 拦截并返回 400 错误。

---

## 7. 接入 `@nestjs/swagger` 生成文档

在 `src/main.ts` 中增加 Swagger 配置：

```ts
// src/main.ts（在 bootstrap 函数中追加 Swagger 配置）
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ConfigService } from '@nestjs/config';
import { ValidationPipe } from '@nestjs/common';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  const config = new DocumentBuilder()
    .setTitle('Task Manager API')
    .setDescription('task-manager 示例项目的接口文档')
    .setVersion('1.0.0')
    .build();

  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);

  const configService = app.get(ConfigService);
  const port = Number(configService.get<string>('APP_PORT') ?? 3000);

  await app.listen(port);
  console.log(`Application is running on: http://localhost:${port}`);
  console.log(`Swagger docs: http://localhost:${port}/api/docs`);
}

bootstrap();
```

> 现在浏览器访问 `http://localhost:3000/api/docs` 就可以看到自动生成的接口文档。  
> 后续可以基于此文档导出 OpenAPI JSON，让前端或 AI 根据 schema 自动生成调用代码。

> 更细致的 Swagger 装饰器（如 `@ApiTags`、`@ApiProperty`、`@ApiResponse`）可以按需在 Controller 和 DTO 上补充，这里不强制要求你全部记住，实际工作时可以让 AI 根据已有代码批量补齐文档注解。

---

## 8. 小练习：为任务列表接口增加分页与简单过滤

> 练习目标：  
> 练习 Query 参数的 DTO 定义与验证，并在 Service 中实现分页逻辑。

### 8.1 需求说明

1. 为 `GET /tasks` 增加 Query 参数：
   - `page`: number（默认 1）
   - `pageSize`: number（默认 10，上限 50）
   - `status`: 可选，枚举，同之前的 `TaskStatus`
1. 当提供 `status` 时，只返回该状态下的任务。
1. 返回格式建议为：

```json
{
  "data": [...tasks],
  "page": 1,
  "pageSize": 10,
  "total": 123
}
```

### 8.2 参考实现思路（不展开全部代码）

- 定义 `GetTasksQueryDto`：
  - 使用 `@IsOptional()`、`@IsInt()`、`@Min(1)`、`@Max(50)` 验证分页参数。
  - 对 `page` / `pageSize` 配合 `@Type(() => Number)`，否则 Query 进来是字符串，`@IsInt()` 可能会校验失败。
  - 使用 `@IsIn` 或 `@IsEnum` 验证 `status`。
- 在 `TasksController` 中：
  - 使用 `@Query() query: GetTasksQueryDto` 接收参数。
- 在 `TasksService` 中：
  - 使用 `findAndCount` 方法实现分页 + 统计总数。
  - 根据是否传入 `status` 构建不同的 where 条件。

> 这部分逻辑结构在很多管理后台/业务 API 中高度复用，后续完全可以让 AI 按你约定的 DTO / 返回结构，自动生成类似的分页列表接口。

---

## 9. 思考题（为认证授权与前端协作做准备）

- **思考 1：**  
  当前所有任务接口都是公开的。在真实项目中，你会如何区分“公开接口”和“需要登录”的接口？从路由设计、模块划分、Guard 设计三个角度简单想一想。

- **思考 2：**  
  现在前端可以直接根据 Swagger 文档接入接口。如果你要给 AI 一个 prompt，让它帮你在 React/Next.js 中生成调用 `GET /tasks` 的 hooks，你会在 prompt 里写哪些关键信息？

- **思考 3：**  
  对外暴露的 DTO 和内部实体之间，有哪些字段是你绝对不会在 DTO 中出现的？（例如密码、敏感配置、内部 ID 等）你会如何在项目结构上强制团队遵守这一点？

> 下一章我们会进入 **认证与授权（JWT + Guard + 装饰器）**，让 `task-manager` 从“谁都能调的 Demo API”升级为“带登录、带权限模型的业务服务”。 

