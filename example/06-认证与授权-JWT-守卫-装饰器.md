# 06｜认证与授权：JWT、守卫与装饰器（给 task-manager 上“登录”和权限）

> 本章在当前 `task-manager` 的基础上，引入最常见的认证与授权方案：  
> - 用户登录（用户名 + 密码）  
> - 使用 JWT 作为访问令牌  
> - 使用 Guard 和自定义装饰器做“是否登录 / 是否管理员”的访问控制

> 说明：为了聚焦 Nest 认证机制，本章会用简单的用户名/密码校验，密码加密与更严谨的安全实践可以在真实项目按需加强（PBKDF2/bcrypt/argon2、多因子认证等）。

---

## 1. 本节目标

完成本章后，你应该能：

- **理解 Nest 中基于 Guard 的认证与授权流程**
- **实现一个简单的登录接口，返回 JWT**
- **使用 `AuthGuard` 保护需要登录的任务接口**
- **使用自定义装饰器（如 `@User()`、`@Roles()`）从请求中取出用户信息并进行角色控制**

---

## 2. 基本用户模型与依赖安装

### 2.1 安装依赖

```bash
pnpm add @nestjs/passport passport passport-local @nestjs/jwt passport-jwt
pnpm add -D @types/passport-local @types/passport-jwt
```

- `passport` 及相关策略（local / jwt）用于认证流程。
- `@nestjs/jwt` 用于生成和验证 JWT。

### 2.2 定义最小用户实体/模型

本章我们不深入用户体系，只定义一个简单的用户模型（可以先不用真正的 TypeORM 实体，直接用内存模拟；后续若你需要，我们可以再将其迁移到数据库）。

在 `src/users` 目录下创建基本结构：

```txt
src/users
├─ users.module.ts
├─ users.service.ts
└─ users.entity.ts   // 或简单的接口/类型
```

`src/users/users.entity.ts`（示例，用接口描述用户）：

```ts
// src/users/users.entity.ts
export type UserRole = 'user' | 'admin';

export class User {
  id: number;
  username: string;
  password: string; // 示例简化：明文存储，真实项目需要加密
  role: UserRole;
}
```

`src/users/users.service.ts`（先用内存数组模拟）：

```ts
// src/users/users.service.ts
import { Injectable } from '@nestjs/common';
import { User, UserRole } from './users.entity';

@Injectable()
export class UsersService {
  // 简化示例：内存用户列表，真实项目应使用数据库
  private users: User[] = [
    {
      id: 1,
      username: 'admin',
      password: 'admin123', // 真实项目必须加密
      role: 'admin',
    },
    {
      id: 2,
      username: 'user',
      password: 'user123',
      role: 'user',
    },
  ];

  async findByUsername(username: string): Promise<User | undefined> {
    return this.users.find((user) => user.username === username);
  }

  async findById(id: number): Promise<User | undefined> {
    return this.users.find((user) => user.id === id);
  }
}
```

`src/users/users.module.ts`：

```ts
// src/users/users.module.ts
import { Module } from '@nestjs/common';
import { UsersService } from './users.service';

@Module({
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

在 `AppModule` 中引入 `UsersModule`：

```ts
// src/app.module.ts（片段）
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    // ... ConfigModule, TypeOrmModule 等
    UsersModule,
    TasksModule,
  ],
  // ...
})
export class AppModule implements NestModule {
  // ...
}
```

---

## 3. 建立认证模块（AuthModule）、策略与服务

创建 `auth` 模块：

```bash
pnpm nest g module auth
pnpm nest g service auth
pnpm nest g controller auth
```

结构示例：

```txt
src/auth
├─ auth.controller.ts
├─ auth.module.ts
├─ auth.service.ts
├─ jwt-auth.guard.ts
├─ jwt.strategy.ts
├─ local-auth.guard.ts
└─ local.strategy.ts
```

### 3.1 AuthModule 基本配置

`src/auth/auth.module.ts`：

```ts
// src/auth/auth.module.ts
import { Module } from '@nestjs/common';
import { PassportModule } from '@nestjs/passport';
import { JwtModule } from '@nestjs/jwt';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';
import { UsersModule } from '../users/users.module';
import { LocalStrategy } from './local.strategy';
import { JwtStrategy } from './jwt.strategy';

@Module({
  imports: [
    UsersModule,
    PassportModule,
    JwtModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        secret: configService.get<string>('JWT_SECRET') ?? 'dev-secret',
        signOptions: { expiresIn: '1h' },
      }),
    }),
  ],
  providers: [AuthService, LocalStrategy, JwtStrategy],
  controllers: [AuthController],
})
export class AuthModule {}
```

在 `.env` 中新增：

```env
JWT_SECRET=super-secret-key
```

> 真实项目中 `JWT_SECRET` 必须是足够复杂的随机值，并通过更安全的方式管理（如密钥管理服务、KMS 等），**绝不能硬编码在代码仓库中**。

在 `AppModule` 中引入 `AuthModule`（否则认证相关的 Controller/Guard 不会生效）：

```ts
// src/app.module.ts（片段）
import { AuthModule } from './auth/auth.module';

@Module({
  imports: [
    // ... ConfigModule, TypeOrmModule 等
    UsersModule,
    AuthModule,
    TasksModule,
  ],
  // ...
})
export class AppModule implements NestModule {
  // ...
}
```

---

## 4. AuthService：校验用户与生成 JWT

`src/auth/auth.service.ts`：

```ts
// src/auth/auth.service.ts
import { Injectable } from '@nestjs/common';
import { UsersService } from '../users/users.service';
import { JwtService } from '@nestjs/jwt';
import { User } from '../users/users.entity';

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {}

  async validateUser(
    username: string,
    password: string,
  ): Promise<Omit<User, 'password'> | null> {
    const user = await this.usersService.findByUsername(username);
    if (!user) {
      return null;
    }

    // 示例简化：直接比对明文密码
    if (user.password !== password) {
      return null;
    }

    // 返回剔除密码字段的用户对象
    const { password: _, ...result } = user;
    return result;
  }

  async login(user: Omit<User, 'password'>) {
    const payload = { sub: user.id, username: user.username, role: user.role };
    return {
      access_token: this.jwtService.sign(payload),
    };
  }
}
```

---

## 5. LocalStrategy 与 JwtStrategy

`src/auth/local.strategy.ts`：

```ts
// src/auth/local.strategy.ts
import { Strategy } from 'passport-local';
import { PassportStrategy } from '@nestjs/passport';
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { AuthService } from './auth.service';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly authService: AuthService) {
    super(); // 默认字段：username / password
  }

  async validate(username: string, password: string) {
    const user = await this.authService.validateUser(username, password);
    if (!user) {
      throw new UnauthorizedException('用户名或密码错误');
    }
    return user;
  }
}
```

`src/auth/jwt.strategy.ts`：

```ts
// src/auth/jwt.strategy.ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';

export interface JwtPayload {
  sub: number;
  username: string;
  role: string;
}

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly configService: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.get<string>('JWT_SECRET') ?? 'dev-secret',
    });
  }

  async validate(payload: JwtPayload) {
    // 返回的对象会被附加到 request.user 上
    return { userId: payload.sub, username: payload.username, role: payload.role };
  }
}
```

---

## 6. 守卫与装饰器：`LocalAuthGuard`、`JwtAuthGuard`、`@User()`、`@Roles()`

`src/auth/local-auth.guard.ts`：

```ts
// src/auth/local-auth.guard.ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class LocalAuthGuard extends AuthGuard('local') {}
```

`src/auth/jwt-auth.guard.ts`：

```ts
// src/auth/jwt-auth.guard.ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

为方便读取当前用户信息，新建装饰器 `@User()`：

```ts
// src/auth/user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const User = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);
```

为简化角色判断，新建装饰器与守卫（这里只给出结构思路）：

```ts
// src/auth/roles.decorator.ts
import { SetMetadata } from '@nestjs/common';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

```ts
// src/auth/roles.guard.ts
import {
  CanActivate,
  ExecutionContext,
  Injectable,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { ROLES_KEY } from './roles.decorator';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>(
      ROLES_KEY,
      [context.getHandler(), context.getClass()],
    );
    if (!requiredRoles || requiredRoles.length === 0) {
      return true;
    }
    const { user } = context.switchToHttp().getRequest();
    if (!user) {
      return false;
    }
    return requiredRoles.includes(user.role);
  }
}
```

在 `AuthModule` 或 `AppModule` 中把 `RolesGuard` 注册为全局守卫（可选，视你偏好而定，这里不强制展开）。

---

## 7. AuthController：登录接口与“当前用户”接口

`src/auth/auth.controller.ts`：

```ts
// src/auth/auth.controller.ts
import { Controller, Post, UseGuards, Request, Get } from '@nestjs/common';
import { AuthService } from './auth.service';
import { LocalAuthGuard } from './local-auth.guard';
import { JwtAuthGuard } from './jwt-auth.guard';
import { User } from './user.decorator';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @UseGuards(LocalAuthGuard)
  @Post('login')
  async login(@Request() req: any) {
    // local 策略的 validate 返回值会作为 req.user
    return this.authService.login(req.user);
  }

  @UseGuards(JwtAuthGuard)
  @Get('profile')
  getProfile(@User() user: any) {
    return user;
  }
}
```

> 流程说明：  
> - 客户端调用 `POST /auth/login`，带上 `username` / `password`。  
> - 如果验证通过，返回 `{ access_token: '...' }`。  
> - 客户端后续在请求头中加：`Authorization: Bearer <token>` 访问受保护的接口。  
> - 用 `GET /auth/profile` 验证当前 token 是否有效、user 解析是否正确。

---

## 8. 保护 `tasks` 接口（需要登录才能访问）

在 `src/tasks/tasks.controller.ts` 中引入 `JwtAuthGuard` 与 `Roles`：

```ts
// src/tasks/tasks.controller.ts（片段）
import {
  Controller,
  Get,
  Param,
  ParseIntPipe,
  UseGuards,
} from '@nestjs/common';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';
import { Roles } from '../auth/roles.decorator';
import { TasksService } from './tasks.service';
import { TaskEntity, TaskStatus } from './task.entity';

@UseGuards(JwtAuthGuard)
@Controller('tasks')
export class TasksController {
  constructor(private readonly tasksService: TasksService) {}

  @Get()
  findAll(): Promise<TaskEntity[]> {
    return this.tasksService.findAll();
  }

  // 例如：只有 admin 能访问某些统计接口（这里先不展开）
  // @Roles('admin')
  // @Get('stats')
  // getStats() { ... }
}
```

说明：

- `@UseGuards(JwtAuthGuard)` 加在 Controller 上，表示整个 `tasks` 模块的接口都需要登录。
- 如果你只想保护某些接口，可以把 `@UseGuards` 放在对应方法上。
- 将来可以叠加 `@UseGuards(JwtAuthGuard, RolesGuard)` 与 `@Roles('admin')` 做更细粒度权限控制。

---

## 9. 小练习：只允许管理员删除任务

> 练习目标：  
> 结合角色装饰器与守卫，实现简单的 RBAC（基于角色的访问控制）。

### 9.1 需求说明

1. `DELETE /tasks/:id` 仅允许 `role = 'admin'` 的用户调用。
1. 普通用户尝试调用时返回 403（Forbidden）。
1. 管理员仍可正常删除。

### 9.2 参考实现思路

- 确保 `Roles` 装饰器和 `RolesGuard` 已实现并在应用中注册（例如在 `AppModule` 中通过 `APP_GUARD` 全局启用）。
- 在 `TasksController` 的 `remove` 方法上添加：

```ts
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('admin')
@Delete(':id')
async remove(@Param('id', ParseIntPipe) id: number) { ... }
```

- 使用 `admin` 用户登录获取 token，再尝试删除任务；  
  使用普通用户登录再尝试删除，观察返回 403。

---

## 10. 思考题（为后续异常处理与审计留空间）

- **思考 1：**  
  当前登录失败会返回 `401 Unauthorized`。在真实项目中，你会如何设计统一的错误结构？（例如统一的 `code` / `message` / `traceId` 字段，与前端配合显示友好提示）

- **思考 2：**  
  你希望在什么地方记录安全相关日志？例如：登录失败次数、管理员执行敏感操作（删除任务、调整权限）的审计日志。

- **思考 3：**  
  JWT 一般会设置过期时间。你会如何处理“刷新 token”的需求？（例如：短有效期 access token + 长有效期 refresh token）

> 下一章我们会聚焦 **异常过滤器、拦截器、管道与日志**，统一处理错误与响应结构，并为后续的监控、告警和性能分析打基础。 

