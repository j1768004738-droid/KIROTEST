# Implementation Plan: Aegis Shield

## Overview

本实现计划将 Aegis Shield 功能分解为增量式编码任务。系统采用 React 19 + Next.js + Prisma + PostgreSQL 技术栈，核心特性包括零输入交互、乐观 UI 更新、悲观锁防并发派单、以及失败时的动画反馈。

## Tasks

- [x] 1. 初始化项目基础设施
  - 配置 Prisma schema 和数据库连接
  - 创建 Environment 数据模型
  - 编写 seed 脚本初始化残血数据
  - 配置 Jest 和 fast-check 测试框架
  - _Requirements: 10.1, 10.4_

- [ ] 2. 实现环境引擎和 HP 计算逻辑
  - [x] 2.1 创建 EnvironmentEngine 类
    - 实现 collect() 方法采集环境数据（位置、天气、湿度）
    - 实现 calculateShieldHp() 方法根据环境因素计算 HP
    - 应用位置衰减（上海 -15）、天气衰减（雨季 -20）、湿度衰减公式
    - _Requirements: 1.1, 1.2, 2.1, 2.2, 2.3, 2.4_
  
  - [ ]* 2.2 编写环境引擎属性测试
    - **Property 1: 环境数据结构完整性**
    - **Validates: Requirements 1.2**
  
  - [ ]* 2.3 编写 HP 计算属性测试
    - **Property 2: Shield HP 计算正确性**
    - **Property 3: Shield HP 范围不变量**
    - **Validates: Requirements 1.3, 1.4, 2.4**
  
  - [ ]* 2.4 编写环境引擎单元测试
    - 测试具体场景：上海 + 雨季 + 85% 湿度 = HP 45
    - 测试边界情况：湿度 0%、湿度 100%
    - _Requirements: 1.3, 2.4_

- [ ] 3. 实现诊断报告生成器
  - [x] 3.1 创建 DiagnosticGenerator 类
    - 实现 generate() 方法根据环境上下文生成自然语言报告
    - 报告包含：当前 HP、环境因素分析、风险评估、维护建议
    - 根据 HP 值动态生成风险等级（危急 < 30，警告 30-60，良好 60-80）
    - _Requirements: 3.1, 3.2, 3.3, 3.4_
  
  - [ ]* 3.2 编写诊断生成器属性测试
    - **Property 4: 诊断报告完整性**
    - **Property 5: 诊断报告动态性**
    - **Validates: Requirements 3.1, 3.2, 3.3**
  
  - [ ]* 3.3 编写诊断生成器单元测试
    - 测试危急状态报告（HP < 30）
    - 测试警告状态报告（HP 30-60）
    - 测试良好状态报告（HP 60-80）
    - _Requirements: 3.1, 3.2_

- [ ] 4. 实现环境数据解析和序列化
  - [x] 4.1 创建 EnvironmentParser 类
    - 实现 parse() 方法解析原始环境数据
    - 实现湿度范围验证（0-100）
    - 实现必需字段验证（location, weather, humidity）
    - 返回描述性错误消息
    - _Requirements: 10.1, 10.2, 10.5_
  
  - [ ]* 4.2 编写序列化属性测试
    - **Property 13: 环境数据序列化往返**
    - **Property 15: 湿度值范围验证**
    - **Validates: Requirements 10.4, 10.5**
  
  - [ ]* 4.3 编写解析器单元测试
    - 测试无效数据处理（缺少字段、类型错误）
    - 测试湿度超范围拒绝（< 0 或 > 100）
    - _Requirements: 10.2, 10.5_

- [x] 5. Checkpoint - 确保核心逻辑测试通过
  - 运行所有测试，确保环境引擎、诊断生成器、解析器功能正常
  - 如有问题请询问用户

- [ ] 6. 实现 Server Action: getEnvironmentData
  - [x] 6.1 创建 app/actions/environment.ts
    - 实现 getEnvironmentData() Server Action
    - 调用 EnvironmentEngine 获取环境数据
    - 调用 DiagnosticGenerator 生成报告
    - 从 Prisma 读取当前 shieldHp 状态
    - 返回完整的 EnvironmentData 对象
    - _Requirements: 1.1, 1.2, 1.3, 2.5, 3.4_
  
  - [ ]* 6.2 编写 getEnvironmentData 单元测试
    - 测试数据库读取逻辑
    - 测试完整数据流（环境采集 → HP 计算 → 报告生成）
    - _Requirements: 1.1, 2.5_

- [ ] 7. 实现 Server Action: dispatchPhysicalAgent
  - [x] 7.1 创建 app/actions/dispatch.ts
    - 实现 dispatchPhysicalAgent() Server Action
    - 使用 Prisma $transaction 获取悲观锁
    - 校验 HP 阈值（必须 ≤ 80）
    - 校验 isDispatching 锁状态
    - 更新 shieldHp 为 100 和 lastPurifiedAt 时间戳
    - 实现错误分类和友好错误消息
    - _Requirements: 5.1, 5.2, 5.3, 6.1, 6.2, 6.3, 6.4, 6.5, 7.1, 7.2, 7.3, 7.4_
  
  - [ ]* 7.2 编写派单逻辑属性测试
    - **Property 7: 派单成功后 HP 重置并持久化**
    - **Property 8: 并发派单拒绝**
    - **Property 9: HP 阈值校验**
    - **Property 10: HP 阈值拒绝错误消息**
    - **Validates: Requirements 5.2, 5.3, 6.2, 6.3, 7.1, 7.2, 7.3**
  
  - [ ]* 7.3 编写派单逻辑单元测试
    - 测试 HP > 80 拒绝场景
    - 测试并发派单拒绝场景
    - 测试成功派单场景（HP ≤ 80）
    - 测试锁释放逻辑
    - _Requirements: 5.1, 6.2, 6.3, 7.1, 7.2_

- [x] 8. Checkpoint - 确保 Server Actions 测试通过
  - 运行所有 Server Action 测试
  - 验证数据库事务和锁机制正常工作
  - 如有问题请询问用户

- [ ] 9. 实现打字机渲染组件
  - [x] 9.1 创建 src/components/TypewriterText.tsx
    - 实现 TypewriterText 组件
    - 使用 useState 和 useEffect 实现逐字渲染
    - 每个字符延迟 30-80ms（随机）
    - 提供 onComplete 回调通知渲染完成
    - _Requirements: 4.1, 4.2, 4.3_
  
  - [ ]* 9.2 编写打字机组件单元测试
    - 测试逐字渲染逻辑
    - 测试 onComplete 回调触发
    - 测试延迟范围（30-80ms）
    - _Requirements: 4.2, 4.3_

- [ ] 10. 实现主页面和乐观 UI
  - [x] 10.1 创建 app/page.tsx
    - 使用 React 19 的 useOptimistic hook 管理护盾状态
    - 实现页面加载时调用 getEnvironmentData
    - 实现派单按钮点击处理（乐观更新 + Server Action 调用）
    - 实现错误捕获和回滚逻辑
    - 实现 shake 动画状态管理
    - 引入 AegisShield 黑盒组件
    - 引入 TypewriterText 组件渲染诊断报告
    - _Requirements: 1.1, 5.1, 8.1, 8.2, 8.3, 8.4, 9.1, 9.2, 9.3, 9.4, 9.5_
  
  - [ ]* 10.2 编写乐观 UI 属性测试
    - **Property 11: 乐观更新时序**
    - **Property 12: 派单失败回滚**
    - **Validates: Requirements 8.3, 9.1**
  
  - [ ]* 10.3 编写主页面单元测试
    - 测试页面加载流程
    - 测试乐观更新即时性（< 16ms）
    - 测试失败回滚和 shake 动画触发
    - 测试错误消息显示
    - _Requirements: 8.1, 8.2, 9.1, 9.2, 9.3_

- [ ] 11. 实现 Tailwind shake 动画
  - [x] 11.1 配置 tailwind.config.js
    - 添加 animate-shake 自定义动画
    - 设置动画持续时间 500ms
    - 设置摇晃幅度（translateX: -10px 到 10px）
    - _Requirements: 9.3, 9.5_
  
  - [x] 11.2 在 AegisShield 组件中应用 shake 类
    - 根据 shake prop 动态添加 animate-shake 类
    - _Requirements: 9.3_

- [ ] 12. 实现打字机渲染完成前按钮禁用
  - [x] 12.1 在主页面添加按钮禁用逻辑
    - 使用 isTyping 状态跟踪打字机渲染状态
    - 在 TypewriterText onComplete 回调中更新状态
    - 根据 isTyping 状态禁用派单按钮
    - _Requirements: 4.3, 4.4_
  
  - [ ]* 12.2 编写按钮禁用属性测试
    - **Property 6: 打字机渲染完成前按钮禁用**
    - **Validates: Requirements 4.3**

- [x] 13. Checkpoint - 确保前端集成测试通过
  - 运行所有前端测试
  - 验证乐观 UI、打字机动效、shake 动画正常工作
  - 如有问题请询问用户

- [ ] 14. 实现集成测试
  - [ ]* 14.1 编写完整流程集成测试
    - 测试页面加载 → 环境数据显示 → 派单成功流程
    - 测试页面加载 → 派单失败 → 回滚流程
    - 测试并发派单拒绝流程
    - 测试 HP > 80 拒绝流程
    - _Requirements: 1.1, 5.1, 6.2, 7.1, 8.1, 9.1_

- [ ] 15. 实现错误日志记录
  - [x] 15.1 创建 lib/logger.ts
    - 实现 logError() 函数
    - 记录时间戳、错误类型、错误消息、上下文、堆栈跟踪
    - 在 Server Actions 中集成错误日志
    - _Requirements: 所有错误处理相关需求_

- [x] 16. 最终 Checkpoint - 确保所有测试通过
  - 运行完整测试套件（单元测试 + 属性测试 + 集成测试）
  - 验证测试覆盖率 > 80%
  - 验证所有 15 个正确性属性都有对应的属性测试
  - 如有问题请询问用户

## Notes

- 标记 `*` 的任务为可选测试任务，可跳过以加快 MVP 交付
- 每个任务都引用了具体的需求编号以确保可追溯性
- Checkpoint 任务确保增量验证，及早发现问题
- 属性测试验证通用正确性属性，单元测试验证具体示例和边界情况
- 所有代码使用 TypeScript 编写，确保类型安全
