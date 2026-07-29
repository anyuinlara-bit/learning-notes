# NestJS 学习笔记：Controller 与 Provider

> 本笔记基于 NestJS 官方文档（通过 Context7 获取）整理，涵盖 Controller 和 Provider 的核心概念、代码示例与关键要点。

---

## 目录

- [一、Controller（控制器）](#一controller控制器)
  - [1.1 核心概念](#11-核心概念)
  - [1.2 基础用法](#12-基础用法)
  - [1.3 HTTP 方法装饰器](#13-http-方法装饰器)
  - [1.4 路由参数](#14-路由参数)
  - [1.5 使用 @Res() 自定义响应](#15-使用-res-自定义响应)
  - [1.6 关键要点](#16-关键要点)
- [二、Provider（提供者）](#二provider提供者)
  - [2.1 核心概念](#21-核心概念)
  - [2.2 基础用法：@Injectable 服务](#22-基础用法injectable-服务)
  - [2.3 在 Module 中注册 Provider](#23-在-module-中注册-provider)
  - [2.4 依赖注入](#24-依赖注入)
  - [2.5 自定义 Provider](#25-自定义-provider)
  - [2.6 关键要点](#26-关键要点)
- [三、Controller 与 Provider 完整协作示例](#三controller-与-provider-完整协作示例)
- [四、总结对比](#四总结对比)

---

## 一、Controller（控制器）

### 1.1 核心概念

Controller 是 NestJS 中负责**处理传入的 HTTP 请求并返回响应**的组件。它们通过装饰器定义路由，将请求映射到对应的处理方法上。

- 使用 `@Controller()` 装饰器声明一个类为控制器
- 可传入路由前缀参数（如 `@Controller('cats')`），类内所有路由共享该前缀
- 每个处理方法通过 HTTP 方法装饰器（`@Get()`、`@Post()` 等）指定请求类型

### 1.2 基础用法

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller('cats')
export class CatsController {
  @Get()
  findAll(): string {
    return 'This action returns all cats';
  }
}
```

**说明**：上述代码将 `GET /cats` 请求映射到 `findAll()` 方法，返回一个字符串。NestJS 会自动将返回值序列化为 JSON 响应（当返回对象/数组时）或纯文本（当返回字符串时）。

### 1.3 HTTP 方法装饰器

NestJS 提供了完整的 HTTP 方法装饰器，对应 RESTful API 设计：

```typescript
import { Controller, Get, Post } from '@nestjs/common';

@Controller('cats')
export class CatsController {
  @Post()
  create(): string {
    return 'This action adds a new cat';
  }

  @Get()
  findAll(): string {
    return 'This action returns all cats';
  }
}
```

**常用方法装饰器**：

| 装饰器 | HTTP 方法 | 用途 |
|--------|-----------|------|
| `@Get()` | GET | 获取资源 |
| `@Post()` | POST | 创建资源 |
| `@Put()` | PUT | 更新资源（完整替换） |
| `@Patch()` | PATCH | 部分更新资源 |
| `@Delete()` | DELETE | 删除资源 |
| `@All()` | ALL | 匹配所有 HTTP 方法 |

### 1.4 路由参数

#### 方式一：使用 @Param() 获取所有路由参数

```typescript
@Get(':id')
findOne(@Param() params: any): string {
  console.log(params.id);
  return `This action returns a #${params.id} cat`;
}
```

请求 `GET /cats/1` 时，`params` 的值为 `{ id: '1' }`。

#### 方式二：使用 @Param('name') 获取指定参数

```typescript
@Get(':id')
findOne(@Param('id') id: string): string {
  return `This action returns a #${id} cat`;
}
```

这种方式更推荐，类型更明确，代码更清晰。

### 1.5 使用 @Res() 自定义响应

当你需要直接控制 HTTP 响应（如设置状态码、响应头等）时，可以使用 `@Res()` 装饰器注入原生 Express Response 对象：

```typescript
import { Controller, Get, Post, Res, HttpStatus } from '@nestjs/common';
import { Response } from 'express';

@Controller('cats')
export class CatsController {
  @Post()
  create(@Res() res: Response) {
    res.status(HttpStatus.CREATED).send();
  }

  @Get()
  findAll(@Res() res: Response) {
    res.status(HttpStatus.OK).json([]);
  }
}
```

> **注意**：使用 `@Res()` 时，NestJS 的内置响应处理会被禁用。你需要手动调用 `res.send()`、`res.json()` 等方法发送响应。如果不调用，请求会一直挂起。

### 1.6 关键要点

1. **路由前缀**：`@Controller('prefix')` 中定义的前缀会应用到该控制器内所有路由
2. **自动序列化**：返回对象/数组时自动转为 JSON，返回字符串时为纯文本
3. **参数装饰器**：`@Param()` 取路由参数，`@Body()` 取请求体，`@Query()` 取查询参数
4. **@Res() 的取舍**：使用后失去 NestJS 的响应处理能力，需手动处理
5. **路由优先级**：声明顺序很重要，`@Get(':id')` 应在 `@Get('breed')` 之前定义，否则 `breed` 会被当作 `id`

---

## 二、Provider（提供者）

### 2.1 核心概念

Provider 是 NestJS 中**可以被注入到其他组件中**的类。它们是 NestJS 依赖注入（DI）系统的基础。

- 使用 `@Injectable()` 装饰器标记一个类为 Provider
- Provider 可以是 Service、Repository、Factory 等
- 通过 Module 的 `providers` 数组注册后，即可被注入到 Controller 或其他 Provider 中

### 2.2 基础用法：@Injectable 服务

```typescript
import { Injectable } from '@nestjs/common';
import { Cat } from './interfaces/cat.interface';

@Injectable()
export class CatsService {
  private readonly cats: Cat[] = [];

  findAll(): Cat[] {
    return this.cats;
  }
}
```

**说明**：`@Injectable()` 装饰器告诉 NestJS 这个类可以被 IoC（控制反转）容器管理，允许其被注入到其他组件中。

### 2.3 在 Module 中注册 Provider

```typescript
import { Module } from '@nestjs/common';
import { CatsController } from './cats/cats.controller';
import { CatsService } from './cats/cats.service';

@Module({
  controllers: [CatsController],
  providers: [CatsService]
})
export class AppModule {}
```

**说明**：在 `@Module()` 装饰器中，`controllers` 数组注册控制器，`providers` 数组注册提供者。注册后，NestJS 会创建该 Provider 的实例并管理其生命周期。

### 2.4 依赖注入

NestJS 支持基于构造函数的依赖注入，只需在构造函数中声明依赖即可：

```typescript
@Controller('cats')
export class CatsController {
  // 通过构造函数注入 CatsService
  constructor(private readonly catsService: CatsService) {}

  @Get()
  findAll() {
    return this.catsService.findAll();
  }
}
```

NestJS 会自动解析 `CatsService` 的依赖关系，创建实例并注入到 Controller 中。这是 NestJS 依赖注入系统的核心能力。

### 2.5 自定义 Provider

除了基于类的标准 Provider，NestJS 还支持多种自定义 Provider 形式：

#### 方式一：useValue —— 值提供者

使用常量值或模拟对象作为 Provider：

```typescript
const catsProviders = [
  {
    provide: 'CATS_REPOSITORY',
    useValue: Cat, // 可以是任意值：类、对象、字符串等
  },
];
```

#### 方式二：useFactory —— 工厂提供者

在运行时动态创建 Provider 实例，适合需要异步初始化的场景：

```typescript
const connectionProvider = {
  provide: 'CONNECTION',
  useFactory: (optionsProvider: MyOptionsProvider, optionalProvider?: string) => {
    const options = optionsProvider.get();
    return new DatabaseConnection(options);
  },
  inject: [
    MyOptionsProvider,                                  // 必需依赖
    { token: 'SomeOptionalProvider', optional: true }   // 可选依赖（可能为 undefined）
  ],
};

@Module({
  providers: [
    connectionProvider,
    MyOptionsProvider,
  ],
})
export class AppModule {}
```

**说明**：`inject` 数组中声明的依赖会按顺序作为参数传递给 `useFactory` 函数。可以使用 `{ token, optional }` 格式声明可选依赖。

#### 方式三：@Inject() —— 注入自定义 Token

当 Provider 使用字符串/Symbol/Enum 作为 Token 时，需要用 `@Inject()` 装饰器手动指定注入的 Token：

```typescript
@Injectable()
export class CatsRepository {
  constructor(@Inject('CONNECTION') connection: Connection) {}
}
```

### 2.6 关键要点

1. **@Injectable()**：标记类可被 IoC 容器管理，是成为 Provider 的前提
2. **Module 注册**：Provider 必须在 Module 的 `providers` 数组中注册才能被注入
3. **构造函数注入**：NestJS 推荐通过构造函数注入依赖（利用 TypeScript 的 `private readonly` 简写语法）
4. **Provider Token**：默认使用类名作为 Token，也可自定义字符串/Symbol Token
5. **自定义 Provider**：`useValue`（常量值）、`useFactory`（动态创建）、`useClass`（动态类）
6. **@Inject()**：当 Token 不是类时（如字符串 Token），必须使用此装饰器手动注入

---

## 三、Controller 与 Provider 完整协作示例

以下是一个完整的 Cats 模块，展示 Controller 和 Provider 如何协作：

```typescript
// cats/interfaces/cat.interface.ts
export interface Cat {
  name: string;
  age: number;
  breed: string;
}
```

```typescript
// cats/cats.service.ts —— Provider
import { Injectable } from '@nestjs/common';
import { Cat } from './interfaces/cat.interface';

@Injectable()
export class CatsService {
  private readonly cats: Cat[] = [];

  create(cat: Cat): void {
    this.cats.push(cat);
  }

  findAll(): Cat[] {
    return this.cats;
  }

  findOne(id: string): Cat {
    return this.cats[Number(id)];
  }
}
```

```typescript
// cats/cats.controller.ts —— Controller
import { Controller, Get, Post, Body, Param } from '@nestjs/common';
import { CatsService } from './cats.service';
import { Cat } from './interfaces/cat.interface';

@Controller('cats')
export class CatsController {
  constructor(private readonly catsService: CatsService) {}

  @Post()
  create(@Body() cat: Cat): string {
    this.catsService.create(cat);
    return 'Cat has been added';
  }

  @Get()
  findAll(): Cat[] {
    return this.catsService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string): Cat {
    return this.catsService.findOne(id);
  }
}
```

```typescript
// cats/cats.module.ts —— Module 注册
import { Module } from '@nestjs/common';
import { CatsController } from './cats.controller';
import { CatsService } from './cats.service';

@Module({
  controllers: [CatsController],
  providers: [CatsService],
})
export class CatsModule {}
```

**数据流**：HTTP 请求 → Controller（路由分发）→ Service（业务逻辑）→ 返回结果 → Controller 响应客户端

---

## 四、总结对比

| 特性 | Controller | Provider |
|------|-----------|----------|
| **职责** | 处理 HTTP 请求/响应 | 封装业务逻辑和数据处理 |
| **核心装饰器** | `@Controller()` | `@Injectable()` |
| **注册位置** | Module 的 `controllers` 数组 | Module 的 `providers` 数组 |
| **依赖关系** | 依赖 Provider | 可依赖其他 Provider |
| **生命周期** | 每个请求创建/复用 | 单例（默认） |
| **典型场景** | 路由、参数校验、响应格式化 | 数据库操作、外部 API 调用、业务规则 |

---

> **文档来源**：NestJS 官方文档（docs.nestjs.com），通过 Context7 获取
> 
> **整理日期**：2026-07-30
