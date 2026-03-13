# 09｜WebSocket 与事件驱动（为 task-manager 加上“实时通知”）

> 本章为 `task-manager` 增加实时能力：  
> - 使用 WebSocket 推送任务状态变更通知  
> - 简单介绍事件驱动思路（领域事件 / 集成事件）  
> - 让前端或其他客户端能第一时间感知后端的任务变更

---

## 1. 本节目标

完成本章后，你应该能：

- **创建一个 WebSocket Gateway，并接受/推送消息**
- **在任务状态变更时通过事件或服务调用触发 WebSocket 通知**
- **为前端准备一个最小可用的订阅协议（频道名 / 事件名 / payload 结构）**

---

## 2. 新建 WebSocket 模块与 Gateway

先安装 WebSocket 相关依赖（默认使用 socket.io 适配器）：

```bash
pnpm add @nestjs/websockets @nestjs/platform-socket.io socket.io
```

创建通知模块：

```bash
pnpm nest g module notifications
pnpm nest g gateway notifications
```

结构示例：

```txt
src/notifications
├─ notifications.gateway.ts
└─ notifications.module.ts
```

`src/notifications/notifications.module.ts`：

```ts
// src/notifications/notifications.module.ts
import { Module } from '@nestjs/common';
import { NotificationsGateway } from './notifications.gateway';

@Module({
  providers: [NotificationsGateway],
  exports: [NotificationsGateway],
})
export class NotificationsModule {}
```

在 `AppModule` 中引入：

```ts
// src/app.module.ts（片段）
import { NotificationsModule } from './notifications/notifications.module';

@Module({
  imports: [
    // ... 其他模块
    NotificationsModule,
    TasksModule,
  ],
  // ...
})
export class AppModule implements NestModule {
  // ...
}
```

---

## 3. 实现 WebSocket Gateway

`src/notifications/notifications.gateway.ts`：

```ts
// src/notifications/notifications.gateway.ts
import {
  MessageBody,
  SubscribeMessage,
  WebSocketGateway,
  WebSocketServer,
  OnGatewayConnection,
  OnGatewayDisconnect,
} from '@nestjs/websockets';
import { Server, Socket } from 'socket.io';

@WebSocketGateway({
  cors: {
    origin: '*',
  },
  namespace: '/ws',
})
export class NotificationsGateway
  implements OnGatewayConnection, OnGatewayDisconnect
{
  @WebSocketServer()
  server: Server;

  handleConnection(client: Socket) {
    console.log(`Client connected: ${client.id}`);
  }

  handleDisconnect(client: Socket) {
    console.log(`Client disconnected: ${client.id}`);
  }

  @SubscribeMessage('ping')
  handlePing(@MessageBody() data: any): string {
    console.log('Received ping:', data);
    return 'pong';
  }

  // 任务更新时的统一推送方法
  notifyTaskUpdated(taskId: number) {
    this.server.emit('taskUpdated', { taskId });
  }
}
```

> 现在，前端可以通过 `ws://localhost:<port>/ws`（或 socket.io 客户端）连接，并监听 `taskUpdated` 事件。

---

## 4. 让 `TasksModule` 可注入 `NotificationsGateway`

因为 `TasksService` 需要注入 `NotificationsGateway`，需要在 `TasksModule` 中显式导入 `NotificationsModule`：

```ts
// src/tasks/tasks.module.ts（片段）
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { TasksController } from './tasks.controller';
import { TasksService } from './tasks.service';
import { TaskEntity } from './task.entity';
import { NotificationsModule } from '../notifications/notifications.module';

@Module({
  imports: [TypeOrmModule.forFeature([TaskEntity]), NotificationsModule],
  controllers: [TasksController],
  providers: [TasksService],
})
export class TasksModule {}
```

---

## 5. 在任务更新后触发通知

我们希望在任务状态更新、任务被删除或新建任务时，通知在线客户端。  
以更新任务为例，在 `TasksService` 中注入 `NotificationsGateway`：

```ts
// src/tasks/tasks.service.ts（片段）
import { NotificationsGateway } from '../notifications/notifications.gateway';

@Injectable()
export class TasksService {
  constructor(
    @InjectRepository(TaskEntity)
    private readonly taskRepository: Repository<TaskEntity>,
    private readonly notificationsGateway: NotificationsGateway,
  ) {}

  async update(
    id: number,
    updateTaskDto: UpdateTaskDto,
  ): Promise<TaskEntity | null> {
    const task = await this.taskRepository.findOne({ where: { id } });
    if (!task) {
      return null;
    }
    Object.assign(task, updateTaskDto);
    const saved = await this.taskRepository.save(task);

    this.notificationsGateway.notifyTaskUpdated(saved.id);

    return saved;
  }
}
```

> 这样，每次任务更新都会触发 `taskUpdated` 事件，前端只要订阅该事件，就可以主动刷新对应任务详情或列表。

---

## 6. 前端/客户端订阅协议建议

> 这一节是给“未来的你 + 前端 + AI”看的通信约定，不直接写代码。

建议的事件名与 payload 结构：

- **连接命名空间**：`/ws`
- **事件：`taskUpdated`**
  - payload：
    ```json
    {
      "taskId": 123
    }
    ```
  - 前端收到后：
    - 调用 `GET /tasks/123` 刷新该任务数据
- **事件：`taskCreated`（可选）**
  - payload：
    ```json
    {
      "taskId": 124
    }
    ```
- **事件：`taskDeleted`（可选）**
  - payload：
    ```json
    {
      "taskId": 125
    }
    ```

有了这些约定，你可以非常容易地写出一个给 AI 的 prompt，让它帮你生成前端 socket.io 客户端代码。

---

## 7. 小练习：实现 `taskCreated` 与 `taskDeleted` 通知

> 练习目标：  
> 让你完整跑通「后端事件 → WebSocket 推送 → 客户端订阅」闭环。

### 7.1 需求说明

1. 在 `TasksService` 的 `create` 成功后，调用 `notifyTaskCreated(task.id)`。
1. 在 `remove` 成功删除后，调用 `notifyTaskDeleted(id)`。
1. 在 `NotificationsGateway` 中新增对应方法与事件名。

### 7.2 参考思路

- 在 `NotificationsGateway` 中新增：

```ts
notifyTaskCreated(taskId: number) {
  this.server.emit('taskCreated', { taskId });
}

notifyTaskDeleted(taskId: number) {
  this.server.emit('taskDeleted', { taskId });
}
```

- 在 `TasksService` 中适当位置调用。

---

## 8. 思考题（为更复杂的事件系统做准备）

- **思考 1：**  
  当前通知直接由 `TasksService` 调用 `NotificationsGateway`，是紧耦合的。若将来有多个事件消费者（例如：通知服务、审计服务），你会考虑使用领域事件/消息队列吗？

- **思考 2：**  
  WebSocket 连接数多时，你会如何限制或保护服务？（例如鉴权、限流、连接数上限、按用户/租户分组等）

- **思考 3：**  
  在微服务架构中，WebSocket Gateway 通常会作为一个独立服务存在，你会如何设计它与其他服务之间的通信？（例如使用消息总线，订阅任务更新事件）

> 最后一章我们会聚焦 **测试与最佳实践**，帮助你为 `task-manager` 添加单元测试与简单的 E2E 测试，并整理整套项目的最佳实践要点。 

