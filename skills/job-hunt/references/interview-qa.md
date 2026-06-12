# 面试题库

## 目录
1. [技术基础（前端通用）](#技术基础前端通用)
2. [React 深度](#react-深度)
3. [系统设计](#系统设计)
4. [手写题](#手写题)
5. [AI 相关题目](#ai-相关题目)
6. [HR 面题库](#hr-面题库)
7. [行业专项追问](#行业专项追问)

---

## 技术基础（前端通用）

### JavaScript

**原型与继承**
- 解释原型链是什么？`__proto__` 和 `prototype` 的区别？
- `instanceof` 的原理是什么？手写实现
- ES6 class 和 function 构造函数的区别？class 的继承是怎么实现的？

**闭包与作用域**
- 什么是闭包？实际使用场景？内存泄漏风险？
- var/let/const 的区别，暂时性死区是什么？
- 模块化的演进（CommonJS → AMD → ESM），循环依赖怎么处理？

**异步**
- Event Loop 是什么？宏任务和微任务的执行顺序？
- Promise 的状态机，`.then` 链式调用的原理
- async/await 的实现原理（Generator + Promise）
- 如何取消一个 fetch 请求？AbortController 怎么用？

**性能**
- 浏览器渲染流程（从 URL 到页面展示）
- 重排（Reflow）和重绘（Repaint）的区别，如何避免？
- 什么是 requestAnimationFrame？和 setTimeout 有什么区别？
- 如何实现图片懒加载？IntersectionObserver 怎么用？

### TypeScript

- `interface` vs `type`，什么时候用哪个？
- 泛型的实际使用场景，写一个泛型 fetch 函数
- `keyof`、`typeof`、`Partial`、`Pick`、`Omit` 的使用
- 条件类型（Conditional Types）和 `infer` 关键字
- 装饰器（Decorator）的原理和使用场景

### 网络

- HTTP/1.1 vs HTTP/2 vs HTTP/3 的核心区别
- HTTPS 握手流程（TLS 1.2 / 1.3）
- 跨域产生原因和解决方案（CORS、代理、JSONP）
- 浏览器缓存策略（强缓存 vs 协商缓存，Cache-Control 字段）
- WebSocket 握手流程，和 HTTP 的关系

---

## React 深度

### 核心原理

**Fiber 架构**
- 为什么要引入 Fiber？解决了什么问题？
- Fiber 节点的数据结构，双缓存机制是什么？
- 协调（Reconciliation）过程，Diff 算法的三个假设
- 优先级调度（Lane 模型），哪些更新是高优先级？

**Hooks**
- `useState` 为什么不能在条件语句里调用？（链表结构）
- `useEffect` 的依赖数组原理，为什么空数组只执行一次？
- `useCallback` 和 `useMemo` 的使用场景，过度优化的问题
- `useRef` 的用途，为什么修改 ref 不触发重渲染？
- 自定义 Hook 的设计原则，写一个 `useFetch`

**渲染优化**
- `React.memo` 的原理，什么时候用、什么时候不用？
- `shouldComponentUpdate` vs `PureComponent` vs `React.memo`
- Context 的性能问题，如何避免不必要的重渲染？
- 并发模式（Concurrent Mode）带来了什么？`useTransition` 和 `useDeferredValue`

### 状态管理

- Redux 的数据流，为什么要有 reducer？
- Redux Toolkit 和原生 Redux 的区别
- Zustand vs Jotai vs Redux 的适用场景对比
- React Query（TanStack Query）解决了什么问题？

---

## 系统设计

### 第1轮常见系统设计题

**组件设计**
- 设计一个可复用的 Modal 组件（Portal、动画、可访问性）
- 设计一个虚拟滚动列表（10万条数据的场景）
- 设计一个表单库（校验、联动、嵌套）

**功能设计**
- 设计一个前端权限系统（路由权限 + 按钮权限）
- 设计一个前端埋点系统（无侵入埋点、数据上报策略）
- 设计一个国际化方案（i18n、RTL、多时区）

### 第2轮系统设计题（中等复杂度）

- 设计一个实时聊天应用的前端架构（WebSocket、消息队列、未读数）
- 设计一个微前端架构（qiankun/Module Federation，沙箱隔离）
- 设计一个前端监控系统（错误采集、性能指标、上报策略）

### 第3轮（大而笼统）

这类题没有标准答案，考察思维框架。回答思路：

1. **澄清需求**：用户量、并发、数据量、SLA 要求
2. **拆解问题**：从用户视角拆功能模块
3. **技术选型**：为什么选这个方案，有什么 trade-off
4. **关键挑战**：列出最难解决的 2-3 个问题和方案
5. **扩展思考**：如果规模扩大 10 倍怎么做

**常见第3轮题目**：
- 如果让你从零设计一个千万级用户的金融 App，你会怎么做？
- 如何设计一个高可用的交易系统前端？
- 你们公司遇到过最大的技术挑战是什么，你是怎么解决的？

---

## 手写题

### 第1轮手写题

**Promise 相关**
```javascript
// 实现 Promise.all
function promiseAll(promises) { /* ... */ }

// 实现 Promise.race
function promiseRace(promises) { /* ... */ }

// 实现带并发限制的 Promise 调度器
class Scheduler {
  constructor(limit) { /* 最多同时执行 limit 个任务 */ }
  add(promiseCreator) { /* ... */ }
}
```

**函数工具**
```javascript
// 实现防抖
function debounce(fn, delay) { /* ... */ }

// 实现节流
function throttle(fn, interval) { /* ... */ }

// 实现 curry（柯里化）
function curry(fn) { /* ... */ }

// 实现深拷贝（处理循环引用）
function deepClone(obj, cache = new WeakMap()) { /* ... */ }
```

**数组/对象**
```javascript
// 实现 Array.prototype.flat
function flat(arr, depth = 1) { /* ... */ }

// 实现 lodash.get（安全取嵌套属性）
function get(obj, path, defaultVal) { /* ... */ }

// 数组去重（多种方法）
```

### 第2轮手写题（系统设计类）

```javascript
// 实现一个 EventEmitter（发布订阅）
class EventEmitter {
  on(event, listener) { }
  off(event, listener) { }
  emit(event, ...args) { }
  once(event, listener) { }
}

// 实现 LRU Cache
class LRUCache {
  constructor(capacity) { }
  get(key) { }
  put(key, value) { }
}

// 实现一个简单的响应式系统（类似 Vue reactive）
function reactive(obj) { }
function effect(fn) { }
```

---

## AI 相关题目

### 浅层（银行/国企）

- 你在日常开发中使用哪些 AI 工具？具体怎么用的？
- Copilot / Cursor 有没有遇到生成错误代码的情况？怎么处理？
- 你觉得 AI 工具会影响前端开发的哪些工作？

### 中层（证券/金融科技/Web3）

- LLM 的基本工作原理了解吗？Token 是什么？
- 你用过 OpenAI API 或者其他 LLM API 吗？写过什么？
- RAG 是什么？什么场景下会用 RAG 而不是直接 Prompt？
- 如何在前端实现流式输出（Streaming）？SSE 和 WebSocket 的选择？
- AI 功能在金融产品中需要注意哪些合规和安全问题？

### 深层（AI 方向公司）

**技术原理**
- Transformer 架构的核心是什么？注意力机制（Attention）解决了什么问题？
- Embedding 是什么？余弦相似度怎么用在搜索场景？
- 微调（Fine-tuning）、RAG、Prompt Engineering 各自适合什么场景？
- 什么是 AI Agent？工具调用（Tool Use/Function Calling）的原理？
- ReAct 框架是什么？和普通 Chain 有什么区别？

**工程实践**
- 你用过哪些 AI 框架？（LangChain、LlamaIndex、Vercel AI SDK）
- 如何评估一个 AI 功能的效果？有没有做过 Eval？
- Prompt 工程的最佳实践？如何减少幻觉（Hallucination）？
- AI 应用的 latency 优化有哪些手段？（缓存、流式、并发）
- 向量数据库（Pinecone、Weaviate、Chroma）用过哪些？

---

## HR 面题库

### 求职动机类

- 为什么想离开现在的公司？（避免抱怨，说成长空间/方向调整）
- 为什么选择我们公司？（说明了解公司+个人匹配点）
- 为什么选择这个行业/方向？
- 你的职业规划是什么？3年/5年后想做什么？

### 行为题（STAR 框架回答）

- 说一个你主导完成的最有成就感的项目
- 说一个你遇到过的最难解决的技术难题
- 说一个你和团队成员有冲突的经历，你是怎么处理的？
- 说一个你在 deadline 压力下的经历
- 你如何快速学习一个新的技术？

### 薪资谈判

- 你的薪资期望是多少？
  → 策略：先说范围，基于市场调研，不要第一个报具体数字
  → 香港可以说："Based on the market rate for this role in HK, I'm looking at HKD 35-45k per month."

- 你目前的薪资是多少？
  → 可以说当前 package 总额，或礼貌说"I'd prefer to keep that confidential, but I can share my expectations."

### 反问面试官

- "What does a typical day look like in this role?"
- "What are the biggest technical challenges the team is facing right now?"
- "How does the company support engineers' professional development?"
- "What's the team structure / how many engineers on the team?"

---

## 行业专项追问

使用时根据目标行业补充专项问题：

### 银行追问
- 你了解 AML/KYC 是什么吗？前端在合规系统中的角色？
- 银行系统对安全性的要求，你在开发中怎么保证？
- 你如何看待银行 IT 系统相对保守的技术选型？

### 证券追问
- 你有没有做过实时数据展示的项目？怎么处理高频数据更新？
- 了解股票 K 线图的技术实现吗？用过哪些图表库？
- 如何优化一个包含几百个实时数据格的大型表格？

### Web3 追问
- 你自己有使用过 DeFi 产品吗？有什么体验和思考？
- 你的 GitHub 上哪个项目是你最满意的？
- 智能合约安全问题前端能做什么？（防钓鱼、地址校验）

### AI 追问
- 你有没有上线过 AI 功能？用户反馈怎么样？
- 如何处理 LLM 输出的不确定性，在产品层面怎么设计？
- AI 产品的 Prompt 迭代你是怎么管理的？
