# Design Document: Aegis Shield

## Overview

Aegis Shield 是一个智能环境感知护盾系统，通过静默采集多模态环境数据实时推算护盾健康值，并在必要时触发物理特工进行线下维护。系统的核心设计理念是零输入交互、乐观 UI 更新和严格的资源管控。

### 核心设计目标

1. **零输入交互**: 页面加载时自动获取环境数据并计算护盾健康值
2. **生成式诊断**: 基于环境数据动态生成自然语言诊断报告
3. **乐观 UI**: 使用 React 19 的 useOptimistic hook 实现即时反馈
4. **严格资源管控**: 通过数据库悲观锁防止并发派单和资源浪费
5. **优雅降级**: 失败时通过动画反馈和状态回滚保证用户体验

### 技术栈

- **前端**: React 19 (useOptimistic hook), Next.js, Tailwind CSS
- **后端**: Next.js Server Actions
- **数据库**: Prisma ORM with SQLite
- **锁机制**: Prisma Transaction with pessimistic locking

## Architecture

### 系统架构图

```mermaid
graph TB
    subgraph "Client Layer"
        UI[AegisShield Component<br/>静态黑盒组件]
        Page[Main Page<br/>useOptimistic 状态管理]
        Typewriter[Typewriter Renderer<br/>打字机动效]
    end
    
    subgraph "Server Layer"
        SA[Server Actions]
        EnvEngine[Environment Engine<br/>环境数据采集]
        DiagGen[Diagnostic Generator<br/>报告生成]
        DispatchHandler[Dispatch Handler<br/>派单处理器]
    end
    
    subgraph "Data Layer"
        DB[(Prisma + PostgreSQL)]
        EnvTable[Environment Table<br/>id, shieldHp, isDispatching, lastPurifiedAt]
    end
    
    Page -->|引入黑盒| UI
    Page -->|useOptimistic| Page
    Page -->|Server Action 调用| SA
    SA -->|读取环境数据| EnvEngine
    SA -->|生成诊断| DiagGen
    SA -->|派单请求| DispatchHandler
    DispatchHandler -->|$transaction 悲观锁| DB
    DB -->|锁定记录| EnvTable
    SA -->|Error| Page
    Page -->|触发 shake 动画| UI
```

### 数据流

1. **页面加载流程**:
   - 用户访问页面 → Server Action 获取环境数据 → 计算 Shield HP → 生成诊断报告 → 打字机渲染

2. **派单流程（成功）**:
   - 用户点击按钮 → useOptimistic 立即更新 UI 为满血 → Server Action 获取悲观锁 → 校验 HP 阈值 → 校验锁状态 → 更新 HP 为 100 → 释放锁 → 返回成功

3. **派单流程（失败回滚）**:
   - 用户点击按钮 → useOptimistic 立即更新 UI 为满血 → Server Action 校验失败 → 抛出 Error → 前端捕获 Error → 回滚状态 → 触发 shake 动画

### 关键设计决策

1. **为什么使用 Prisma 悲观锁而非乐观锁？**
   - 物理运力是昂贵资源，必须在事务开始时就锁定记录，防止任何并发读取
   - 悲观锁确保在整个校验和更新过程中记录不被其他事务修改

2. **为什么使用 useOptimistic 而非传统状态管理？**
   - React 19 的 useOptimistic 专为乐观更新设计，自动处理回滚逻辑
   - 减少样板代码，提升用户体验的即时反馈

3. **为什么将 AegisShield 组件作为黑盒？**
   - 遵循关注点分离原则，UI 展示与状态管理解耦
   - 主页面专注于状态编排和 Server Action 调用

## Components and Interfaces

### 前端组件

#### 1. Main Page Component

```typescript
// app/page.tsx
interface PageProps {}

interface OptimisticState {
  shieldHp: number;
  isDispatching: boolean;
}

// 主页面负责：
// - 使用 useOptimistic 管理护盾状态
// - 调用 Server Actions
// - 捕获错误并触发动画
// - 引入 AegisShield 黑盒组件
```

#### 2. AegisShield Component (黑盒)

```typescript
// src/components/AegisShield.tsx
interface AegisShieldProps {
  shieldHp: number;
  diagnosticReport: string;
  isDispatching: boolean;
  onDispatch: () => void;
  shake: boolean; // 控制摇晃动画
}

// 此组件已存在，作为黑盒使用
// 负责纯 UI 展示，不包含业务逻辑
```

#### 3. Typewriter Renderer

```typescript
// src/components/TypewriterText.tsx
interface TypewriterTextProps {
  text: string;
  minDelay?: number; // 默认 30ms
  maxDelay?: number; // 默认 80ms
  onComplete?: () => void;
}

// 负责逐字渲染文本
// 使用 setTimeout 实现随机延迟
```

### Server Actions

#### 1. getEnvironmentData

```typescript
// app/actions/environment.ts
interface EnvironmentData {
  location: string;
  weather: string;
  humidity: number;
  shieldHp: number;
  diagnosticReport: string;
}

async function getEnvironmentData(): Promise<EnvironmentData>
```

**职责**:
- 调用环境引擎获取位置、天气、湿度
- 根据环境因素计算 Shield HP
- 生成诊断报告
- 从数据库读取当前状态

#### 2. dispatchPhysicalAgent

```typescript
// app/actions/dispatch.ts
interface DispatchResult {
  success: boolean;
  newShieldHp: number;
  message: string;
}

async function dispatchPhysicalAgent(): Promise<DispatchResult>
```

**职责**:
- 使用 Prisma $transaction 获取悲观锁
- 校验 HP 阈值（必须 ≤ 80）
- 校验 isDispatching 锁状态
- 更新 shieldHp 为 100
- 更新 lastPurifiedAt 时间戳
- 释放锁

**错误处理**:
- HP > 80: 抛出 "护盾健康，无需维护"
- isDispatching = true: 抛出 "派单进行中，请勿重复提交"
- 其他错误: 抛出具体错误信息

### 环境引擎

#### Environment Engine

```typescript
// lib/environment-engine.ts
interface RawEnvironmentData {
  location: string;
  weather: string;
  humidity: number;
}

class EnvironmentEngine {
  async collect(): Promise<RawEnvironmentData>
  calculateShieldHp(data: RawEnvironmentData): number
}
```

### HP 计算逻辑

- 基础 HP: 100
- 位置衰减: 上海 -15
- 天气衰减: 雨季 -20
- 湿度衰减: (humidity - 60) * 0.8 (当 humidity > 60 时)
- 最终 HP = max(0, 基础 HP - 总衰减)

示例: 上海 + 雨季 + 85% 湿度 = 100 - 15 - 20 - 20 = 45

### 诊断生成器

#### Diagnostic Generator

```typescript
// lib/diagnostic-generator.ts
interface DiagnosticContext {
  location: string;
  weather: string;
  humidity: number;
  shieldHp: number;
}

class DiagnosticGenerator {
  generate(context: DiagnosticContext): string
}
```

**报告模板**:
```
【境铠诊断报告】
当前护盾生命值: {shieldHp}/100
环境因素分析:
- 地理位置: {location} (衰减因子: X)
- 气候状态: {weather} (衰减因子: Y)
- 湿度水平: {humidity}% (衰减因子: Z)

风险评估: {根据 HP 生成风险等级}
建议: {根据 HP 生成维护建议}
```

## Data Models

### Prisma Schema

```prisma
// prisma/schema.prisma
model Environment {
  id            String   @id @default(cuid())
  shieldHp      Int      @default(100)
  isDispatching Boolean  @default(false)
  lastPurifiedAt DateTime?
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
}
```

### Seed Script

```typescript
// prisma/seed.ts
// 初始化一条残血数据
async function main() {
  await prisma.environment.create({
    data: {
      shieldHp: 45, // 残血状态
      isDispatching: false,
      lastPurifiedAt: null,
    },
  });
}
```

### 数据库事务示例

```typescript
// 悲观锁实现
await prisma.$transaction(async (tx) => {
  // 1. 锁定记录（FOR UPDATE）
  const env = await tx.environment.findFirst({
    where: { id: environmentId },
  });
  
  // 2. 校验 HP 阈值
  if (env.shieldHp > 80) {
    throw new Error("护盾健康，无需维护");
  }
  
  // 3. 校验锁状态
  if (env.isDispatching) {
    throw new Error("派单进行中，请勿重复提交");
  }
  
  // 4. 设置锁并更新
  await tx.environment.update({
    where: { id: environmentId },
    data: {
      isDispatching: true,
      shieldHp: 100,
      lastPurifiedAt: new Date(),
    },
  });
  
  // 5. 模拟派单延迟
  await new Promise(resolve => setTimeout(resolve, 1000));
  
  // 6. 释放锁
  await tx.environment.update({
    where: { id: environmentId },
    data: {
      isDispatching: false,
    },
  });
});
```

### 数据验证规则

1. **shieldHp**: 0 ≤ shieldHp ≤ 100
2. **humidity**: 0 ≤ humidity ≤ 100
3. **isDispatching**: 布尔值，表示是否有派单进行中
4. **lastPurifiedAt**: 可为 null，表示从未维护过


## Correctness Properties

*属性是指在系统所有有效执行中都应该成立的特征或行为——本质上是关于系统应该做什么的形式化陈述。属性是人类可读规范和机器可验证正确性保证之间的桥梁。*

### Property 1: 环境数据结构完整性

*对于任何*环境引擎调用，返回的环境数据对象必须包含 location（位置）、weather（天气）和 humidity（湿度）三个字段。

**Validates: Requirements 1.2**

### Property 2: Shield HP 计算正确性

*对于任何*有效的环境数据输入（位置、天气、湿度），系统计算的 Shield HP 值必须正确反映所有环境衰减因子的组合效果。

**Validates: Requirements 1.3, 2.4**

### Property 3: Shield HP 范围不变量

*对于任何*环境数据输入，计算出的 Shield HP 值必须在 0 到 100 的范围内（包含边界）。

**Validates: Requirements 1.4**

### Property 4: 诊断报告完整性

*对于任何*计算出的 Shield HP 值和环境数据，生成的诊断报告必须包含当前 HP 值、环境因素（位置、天气、湿度）和风险评估。

**Validates: Requirements 3.1, 3.2**

### Property 5: 诊断报告动态性

*对于任何*两组不同的环境数据输入，如果它们的 HP 值或环境因素不同，则生成的诊断报告内容也必须不同。

**Validates: Requirements 3.3**

### Property 6: 打字机渲染完成前按钮禁用

*对于任何*诊断报告文本，在打字机渲染完成之前，派单按钮必须处于禁用状态，用户无法点击。

**Validates: Requirements 4.3**

### Property 7: 派单成功后 HP 重置并持久化

*对于任何*成功的物理特工派单，Shield HP 必须被重置为 100，并且在页面刷新后仍然保持为 100（往返属性）。

**Validates: Requirements 5.2, 5.3**

### Property 8: 并发派单拒绝

*对于任何*正在进行中的派单，如果收到新的派单请求，系统必须拒绝该请求并返回"派单进行中"的错误信息。

**Validates: Requirements 6.2, 6.3**

### Property 9: HP 阈值校验

*对于任何*派单请求，如果当前 Shield HP 值大于 80，系统必须拒绝该请求。

**Validates: Requirements 7.1, 7.2**

### Property 10: HP 阈值拒绝错误消息

*对于任何*因 HP 值大于 80 而被拒绝的派单请求，系统返回的错误消息必须说明"护盾健康，无需维护"。

**Validates: Requirements 7.3**

### Property 11: 乐观更新时序

*对于任何*派单请求，UI 上显示的 Shield HP 更新为 100 的时间必须早于后端网络请求完成的时间。

**Validates: Requirements 8.3**

### Property 12: 派单失败回滚

*对于任何*因验证错误或锁冲突而失败的派单请求，Shield HP 值必须回滚到派单前的原始值。

**Validates: Requirements 9.1**

### Property 13: 环境数据序列化往返

*对于任何*有效的 EnvironmentData 对象，将其序列化为 JSON 后再反序列化，必须得到与原对象等价的对象（所有字段值相同）。

**Validates: Requirements 10.4**

### Property 14: 无效环境数据错误处理

*对于任何*无效的原始环境数据（例如缺少必需字段、类型错误），环境解析器必须返回描述性错误消息而不是崩溃。

**Validates: Requirements 10.2**

### Property 15: 湿度值范围验证

*对于任何*环境数据输入，如果湿度值不在 0 到 100 的范围内，环境解析器必须拒绝该数据并返回验证错误。

**Validates: Requirements 10.5**

## Error Handling

### 错误分类

系统中的错误分为以下几类：

1. **验证错误（Validation Errors）**
   - HP 阈值超标（HP > 80）
   - 湿度值超出范围（humidity < 0 或 > 100）
   - 缺少必需字段

2. **并发错误（Concurrency Errors）**
   - 派单锁冲突（isDispatching = true）
   - 数据库事务超时

3. **系统错误（System Errors）**
   - 数据库连接失败
   - 环境数据采集失败
   - 网络请求超时

### 错误处理策略

#### 1. Server Action 错误处理

```typescript
// app/actions/dispatch.ts
export async function dispatchPhysicalAgent() {
  try {
    const result = await prisma.$transaction(async (tx) => {
      // 业务逻辑
    });
    return { success: true, data: result };
  } catch (error) {
    // 分类错误并返回友好消息
    if (error.message.includes("护盾健康")) {
      throw new Error("护盾健康，无需维护");
    }
    if (error.message.includes("派单进行中")) {
      throw new Error("派单进行中，请勿重复提交");
    }
    // 其他错误
    throw new Error("派单失败，请稍后重试");
  }
}
```

#### 2. 前端错误捕获

```typescript
// app/page.tsx
const handleDispatch = async () => {
  try {
    const result = await dispatchPhysicalAgent();
    // 成功处理
  } catch (error) {
    // 触发回滚和摇晃动画
    setShake(true);
    setErrorMessage(error.message);
    // 3 秒后清除错误
    setTimeout(() => {
      setShake(false);
      setErrorMessage(null);
    }, 3000);
  }
};
```

#### 3. 数据库事务错误处理

```typescript
// 事务超时配置
await prisma.$transaction(
  async (tx) => {
    // 业务逻辑
  },
  {
    maxWait: 5000, // 最大等待时间 5 秒
    timeout: 10000, // 事务超时 10 秒
  }
);
```

### 错误消息设计

| 错误类型 | 错误消息 | 用户操作建议 |
|---------|---------|------------|
| HP > 80 | "护盾健康，无需维护" | 等待护盾衰减后再派单 |
| 并发派单 | "派单进行中，请勿重复提交" | 等待当前派单完成 |
| 湿度超范围 | "环境数据异常：湿度值无效" | 刷新页面重新获取数据 |
| 数据库错误 | "系统繁忙，请稍后重试" | 稍后重试 |
| 网络超时 | "网络超时，请检查连接" | 检查网络后重试 |

### 错误日志

所有错误都应该记录到服务器日志中，包含：
- 时间戳
- 错误类型
- 错误消息
- 用户操作上下文
- 堆栈跟踪（仅系统错误）

```typescript
// lib/logger.ts
export function logError(context: string, error: Error) {
  console.error({
    timestamp: new Date().toISOString(),
    context,
    message: error.message,
    stack: error.stack,
  });
}
```

## Testing Strategy

### 测试方法论

本项目采用**双轨测试策略**，结合单元测试和基于属性的测试（Property-Based Testing, PBT）：

- **单元测试**: 验证具体示例、边界情况和错误条件
- **属性测试**: 验证跨所有输入的通用属性
- **互补性**: 单元测试捕获具体 bug，属性测试验证通用正确性

### 属性测试配置

**选择的 PBT 库**: 
- JavaScript/TypeScript: `fast-check`

**配置要求**:
- 每个属性测试最少运行 100 次迭代
- 每个测试必须用注释标记对应的设计属性
- 标记格式: `// Feature: aegis-shield, Property {number}: {property_text}`

### 测试覆盖计划

#### 1. 环境引擎测试

**单元测试**:
```typescript
// __tests__/environment-engine.test.ts
describe("EnvironmentEngine", () => {
  it("should return HP 45 for Shanghai + rainy + 85% humidity", () => {
    const engine = new EnvironmentEngine();
    const hp = engine.calculateShieldHp({
      location: "Shanghai",
      weather: "rainy",
      humidity: 85,
    });
    expect(hp).toBe(45);
  });

  it("should handle edge case: humidity at 0%", () => {
    const engine = new EnvironmentEngine();
    const hp = engine.calculateShieldHp({
      location: "Beijing",
      weather: "sunny",
      humidity: 0,
    });
    expect(hp).toBeGreaterThanOrEqual(0);
  });
});
```

**属性测试**:
```typescript
// __tests__/environment-engine.property.test.ts
import fc from "fast-check";

describe("EnvironmentEngine Properties", () => {
  // Feature: aegis-shield, Property 1: 环境数据结构完整性
  it("should always return complete environment data structure", () => {
    fc.assert(
      fc.property(
        fc.record({
          location: fc.string(),
          weather: fc.string(),
          humidity: fc.integer({ min: 0, max: 100 }),
        }),
        (envData) => {
          const engine = new EnvironmentEngine();
          const result = engine.collect();
          expect(result).toHaveProperty("location");
          expect(result).toHaveProperty("weather");
          expect(result).toHaveProperty("humidity");
        }
      ),
      { numRuns: 100 }
    );
  });

  // Feature: aegis-shield, Property 3: Shield HP 范围不变量
  it("should always calculate HP within 0-100 range", () => {
    fc.assert(
      fc.property(
        fc.record({
          location: fc.string(),
          weather: fc.string(),
          humidity: fc.integer({ min: 0, max: 100 }),
        }),
        (envData) => {
          const engine = new EnvironmentEngine();
          const hp = engine.calculateShieldHp(envData);
          expect(hp).toBeGreaterThanOrEqual(0);
          expect(hp).toBeLessThanOrEqual(100);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

#### 2. 诊断生成器测试

**单元测试**:
```typescript
// __tests__/diagnostic-generator.test.ts
describe("DiagnosticGenerator", () => {
  it("should generate report for critical HP (< 30)", () => {
    const generator = new DiagnosticGenerator();
    const report = generator.generate({
      location: "Shanghai",
      weather: "rainy",
      humidity: 85,
      shieldHp: 25,
    });
    expect(report).toContain("危急");
    expect(report).toContain("25/100");
  });
});
```

**属性测试**:
```typescript
// __tests__/diagnostic-generator.property.test.ts
import fc from "fast-check";

describe("DiagnosticGenerator Properties", () => {
  // Feature: aegis-shield, Property 4: 诊断报告完整性
  it("should always include HP, location, weather, and humidity in report", () => {
    fc.assert(
      fc.property(
        fc.record({
          location: fc.string({ minLength: 1 }),
          weather: fc.string({ minLength: 1 }),
          humidity: fc.integer({ min: 0, max: 100 }),
          shieldHp: fc.integer({ min: 0, max: 100 }),
        }),
        (context) => {
          const generator = new DiagnosticGenerator();
          const report = generator.generate(context);
          expect(report).toContain(context.shieldHp.toString());
          expect(report).toContain(context.location);
          expect(report).toContain(context.weather);
          expect(report).toContain(context.humidity.toString());
        }
      ),
      { numRuns: 100 }
    );
  });

  // Feature: aegis-shield, Property 5: 诊断报告动态性
  it("should generate different reports for different inputs", () => {
    fc.assert(
      fc.property(
        fc.record({
          location: fc.string({ minLength: 1 }),
          weather: fc.string({ minLength: 1 }),
          humidity: fc.integer({ min: 0, max: 100 }),
          shieldHp: fc.integer({ min: 0, max: 100 }),
        }),
        fc.record({
          location: fc.string({ minLength: 1 }),
          weather: fc.string({ minLength: 1 }),
          humidity: fc.integer({ min: 0, max: 100 }),
          shieldHp: fc.integer({ min: 0, max: 100 }),
        }),
        (context1, context2) => {
          fc.pre(
            context1.shieldHp !== context2.shieldHp ||
            context1.location !== context2.location ||
            context1.weather !== context2.weather ||
            context1.humidity !== context2.humidity
          );
          const generator = new DiagnosticGenerator();
          const report1 = generator.generate(context1);
          const report2 = generator.generate(context2);
          expect(report1).not.toBe(report2);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

#### 3. 派单逻辑测试

**单元测试**:
```typescript
// __tests__/dispatch.test.ts
describe("dispatchPhysicalAgent", () => {
  it("should reject dispatch when HP > 80", async () => {
    // 设置数据库状态: HP = 85
    await expect(dispatchPhysicalAgent()).rejects.toThrow(
      "护盾健康，无需维护"
    );
  });

  it("should reject concurrent dispatch", async () => {
    // 设置数据库状态: isDispatching = true
    await expect(dispatchPhysicalAgent()).rejects.toThrow(
      "派单进行中"
    );
  });

  it("should successfully dispatch when HP <= 80", async () => {
    // 设置数据库状态: HP = 45, isDispatching = false
    const result = await dispatchPhysicalAgent();
    expect(result.success).toBe(true);
    expect(result.newShieldHp).toBe(100);
  });
});
```

**属性测试**:
```typescript
// __tests__/dispatch.property.test.ts
import fc from "fast-check";

describe("Dispatch Properties", () => {
  // Feature: aegis-shield, Property 9: HP 阈值校验
  it("should always reject dispatch when HP > 80", () => {
    fc.assert(
      fc.asyncProperty(
        fc.integer({ min: 81, max: 100 }),
        async (hp) => {
          // 设置数据库状态
          await setDatabaseHP(hp);
          await expect(dispatchPhysicalAgent()).rejects.toThrow();
        }
      ),
      { numRuns: 100 }
    );
  });

  // Feature: aegis-shield, Property 7: 派单成功后 HP 重置并持久化
  it("should reset HP to 100 and persist after successful dispatch", () => {
    fc.assert(
      fc.asyncProperty(
        fc.integer({ min: 0, max: 80 }),
        async (initialHp) => {
          await setDatabaseHP(initialHp);
          await dispatchPhysicalAgent();
          const currentHp = await getDatabaseHP();
          expect(currentHp).toBe(100);
          // 模拟页面刷新
          const hpAfterRefresh = await getDatabaseHP();
          expect(hpAfterRefresh).toBe(100);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

#### 4. 环境数据序列化测试

**属性测试**:
```typescript
// __tests__/serialization.property.test.ts
import fc from "fast-check";

describe("Serialization Properties", () => {
  // Feature: aegis-shield, Property 13: 环境数据序列化往返
  it("should preserve data through serialize-deserialize round trip", () => {
    fc.assert(
      fc.property(
        fc.record({
          location: fc.string(),
          weather: fc.string(),
          humidity: fc.integer({ min: 0, max: 100 }),
          shieldHp: fc.integer({ min: 0, max: 100 }),
        }),
        (envData) => {
          const serialized = JSON.stringify(envData);
          const deserialized = JSON.parse(serialized);
          expect(deserialized).toEqual(envData);
        }
      ),
      { numRuns: 100 }
    );
  });

  // Feature: aegis-shield, Property 15: 湿度值范围验证
  it("should reject humidity values outside 0-100 range", () => {
    fc.assert(
      fc.property(
        fc.integer().filter(n => n < 0 || n > 100),
        (invalidHumidity) => {
          const parser = new EnvironmentParser();
          expect(() => {
            parser.parse({
              location: "Shanghai",
              weather: "rainy",
              humidity: invalidHumidity,
            });
          }).toThrow();
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

#### 5. 前端乐观更新测试

**单元测试**:
```typescript
// __tests__/optimistic-ui.test.tsx
import { render, screen, fireEvent } from "@testing-library/react";

describe("Optimistic UI", () => {
  it("should immediately update HP to 100 on button click", () => {
    render(<MainPage />);
    const button = screen.getByRole("button", { name: /派单/i });
    fireEvent.click(button);
    // UI 应该立即显示 100
    expect(screen.getByText(/100/)).toBeInTheDocument();
  });

  it("should rollback and shake on dispatch failure", async () => {
    // Mock Server Action 返回错误
    render(<MainPage initialHp={85} />);
    const button = screen.getByRole("button", { name: /派单/i });
    fireEvent.click(button);
    // 等待错误处理
    await screen.findByText(/护盾健康/i);
    // 检查 shake 类是否被添加
    const shield = screen.getByTestId("aegis-shield");
    expect(shield).toHaveClass("animate-shake");
  });
});
```

### 集成测试

```typescript
// __tests__/integration/full-flow.test.ts
describe("Full Flow Integration", () => {
  it("should complete full dispatch flow from page load to success", async () => {
    // 1. 页面加载
    const { container } = render(<MainPage />);
    
    // 2. 等待环境数据加载
    await waitFor(() => {
      expect(screen.getByText(/护盾生命值/i)).toBeInTheDocument();
    });
    
    // 3. 点击派单按钮
    const button = screen.getByRole("button", { name: /派单/i });
    fireEvent.click(button);
    
    // 4. 验证乐观更新
    expect(screen.getByText(/100/)).toBeInTheDocument();
    
    // 5. 等待 Server Action 完成
    await waitFor(() => {
      expect(screen.getByText(/派单成功/i)).toBeInTheDocument();
    });
    
    // 6. 验证持久化
    const hpAfterRefresh = await getDatabaseHP();
    expect(hpAfterRefresh).toBe(100);
  });
});
```

### 测试覆盖目标

- **单元测试覆盖率**: > 80%
- **属性测试覆盖**: 所有 15 个正确性属性
- **集成测试**: 覆盖主要用户流程
- **E2E 测试**: 覆盖关键业务场景（页面加载、派单成功、派单失败）

### 测试执行

```bash
# 运行所有测试
npm test

# 运行单元测试
npm test -- --testPathPattern=".test.ts"

# 运行属性测试
npm test -- --testPathPattern=".property.test.ts"

# 运行集成测试
npm test -- --testPathPattern="integration"

# 生成覆盖率报告
npm test -- --coverage
```

