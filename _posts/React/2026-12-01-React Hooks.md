---
layout: post
title: React Hooks
tags: [Frontend, React]
categories: 文章
---

* TOC
{:toc}

# React Hooks

## 一、原理

- 函数组件**每次渲染都重新执行**，局部变量全部重建
- 状态存在 Fiber 的 `memoizedState` **链表**上，按**调用顺序**匹配
- 所以 Hooks 不能写在 if/for/嵌套函数里，顺序一乱状态就错位

```jsx
// ❌ 错位示例
if (flag) useState(0)   // flag 变化后位置变了
useState(1)             // 拿到别人的状态
```

---

## 二、useState

```jsx
const [state, setState] = useState(init)
const [state, setState] = useState(() => expensive()) // 惰性初始化
```

- setState 是**入队调度、异步生效**，当前闭包里的值不变
- 连续更新用函数式：`setCount(c => c + 1)`
- 对象/数组是**整体替换**，要手动展开：`setUser(prev => ({...prev, x}))`
- React 18 所有场景自动批处理；`flushSync` 可强制同步（慎用）

---

## 三、useEffect

**时机**：DOM 修改 → useLayoutEffect（绘制前）→ 浏览器绘制 → useEffect（绘制后）

```jsx
useEffect(() => {}, [])       // 挂载一次
useEffect(() => {}, [a, b])   // 依赖变化执行
useEffect(() => { return () => cleanup() }, []) // 清理
```

**依赖坑**：对象/数组/函数每次渲染是新引用，会导致死循环
→ 拆原始值 / useMemo 稳定引用 / useRef 存值

**闭包陷阱**：
```jsx
useEffect(() => {
  const t = setInterval(() => setCount(count + 1), 1000) // 永远基于 0
  return () => clearInterval(t)
}, [])
```
解法：① 依赖加 count ② 函数式 `setCount(c => c + 1)` ③ useRef 存最新值

**StrictMode** 开发环境双调用 effect，是故意暴露清理问题，生产不会。

---

## 四、useLayoutEffect

| | useLayoutEffect | useEffect |
|---|---|---|
| 时机 | 绘制**前**，同步阻塞 | 绘制**后**，异步 |
| 场景 | 测量布局、防闪烁 | 绝大多数副作用 |

**原则**：默认 useEffect，测量 DOM 才用 useLayoutEffect。

---

## 五、useMemo / useCallback / React.memo

| API | 缓存什么 |
|---|---|
| useMemo | 计算结果 |
| useCallback | 函数引用（≡ useMemo 返回函数） |
| React.memo | 组件渲染（浅比较 props） |

**配合链条**：`React.memo` + `useCallback` 稳定 props 引用，缺一不可。

**不要滥用**（有缓存和比较开销），只在三种情况用：
1. 计算真的很贵
2. 引用要传给 memo 子组件
3. 引用要作为别的 Hook 依赖

---

## 六、useRef / forwardRef / useImperativeHandle

```jsx
const ref = useRef(null)
<div ref={ref} />              // 拿 DOM
ref.current++                  // 存可变值，不改触发渲染
```

| | useState | useRef.current |
|---|---|---|
| 改触发渲染 | ✅ | ❌ |
| 生效时机 | 异步 | 同步 |

```jsx
// 暴露命令式方法给父组件
const Input = forwardRef((props, ref) => {
  const el = useRef()
  useImperativeHandle(ref, () => ({ focus: () => el.current.focus() }))
  return <input ref={el} />
})
```

---

## 七、useContext

- 本质是**依赖注入**，不是状态管理
- **问题**：value 变，所有消费者重渲染
- **优化**：拆分多个 Context / value 用 useMemo / value 和 dispatch 分开
- 高频状态用 Zustand / Jotai（细粒度订阅）

---

## 八、useReducer

```jsx
const [state, dispatch] = useReducer(reducer, init)
```
适用：复杂状态联动 / 下一状态依赖上一状态 / 逻辑需复用测试 / 配 Context 做轻量 Redux（**dispatch 引用稳定**）。

---

## 九、并发 Hook

```jsx
// useTransition：降级非紧急更新
const [isPending, startTransition] = useTransition()
setInput(v)                                   // 紧急
startTransition(() => setList(filter(v)))     // 可打断

// useDeferredValue：延迟某个值
const deferred = useDeferredValue(query)
```

并发不是多线程，是 render 阶段**可中断**；commit 阶段永远同步。

---

## 十、自定义 Hook

**本质**：普通函数 + 调 Hook + 名字以 use 开头

**关键**：共享的是**逻辑，不是状态**，每个调用点独立

```jsx
function usePrevious(v) {
  const ref = useRef()
  useEffect(() => { ref.current = v }, [v])
  return ref.current
}
```

---

## 十一、高频陷阱

| 陷阱 | 解法 |
|---|---|
| 闭包旧值 | 依赖 / 函数式更新 / ref |
| 对象依赖死循环 | 拆原始值 / useMemo / ref |
| index 作 key | 用稳定 id |
| memo 失效 | 配 useCallback/useMemo |
| Context 全量重渲染 | 拆分 / useMemo value |
| 卸载后 setState | 清理函数 / AbortController |
| render 里做副作用 | 放 effect |

---

## 十二、面试速记

### 起手式（前 10 秒结论）
| 问题 | 第一句话 |
|---|---|
| 为什么不能放 if 里 | "React 靠调用顺序匹配状态，条件调用会错位" |
| setState 同步还是异步 | "入队调度，当前闭包值不变，下次渲染生效" |
| effect vs layoutEffect | "一个绘制后异步，一个绘制前同步" |
| 闭包陷阱 | "每次渲染是新闭包，effect 拿到旧快照" |
| memo vs callback | "一个缓存值，一个缓存函数" |
| memo 为何失效 | "浅比较失效于新引用的函数/对象 props" |
| ref vs state | "ref 改不渲染且同步，state 渲染且异步" |
| 自定义 Hook 共享什么 | "逻辑不共享状态" |

### 回答四步法
**结论 → 原理 → 例子 → 权衡**（第四步是加分项）

### 核心四句话
1. Hooks 靠调用顺序匹配状态，不能条件调用
2. setState 是入队调度，基于最新值用函数式
3. useEffect 绘制后异步，useLayoutEffect 绘制前同步
4. 闭包陷阱根源是旧快照，用依赖/函数式/ref 解决

### 性能优化优先级
1. **状态下放**（零成本，把频繁变化的状态收进最小组件）
2. **React.memo + useCallback/useMemo**（Profiler 确认的瓶颈子组件）
3. **Context 拆分 / 细粒度状态库**
4. **代码分割 / 虚拟列表**

收尾金句：**"先用 Profiler 定位瓶颈，再决定手段，避免过早优化。"**

---

## 十三、手写 useState

```jsx
let states = [], index = 0
function useState(init) {
  const i = index
  states[i] ??= typeof init === 'function' ? init() : init
  const setState = v => {
    const next = typeof v === 'function' ? v(states[i]) : v
    if (Object.is(next, states[i])) return
    states[i] = next
    render()
  }
  index++
  return [states[i], setState]
}
// 每次 render 前 index = 0
```

## 十四、手写 useEffect

```jsx
let effectDeps = [], effectIndex = 0, cleanupFns = []
function useEffect(cb, deps) {
  const i = effectIndex++
  const prev = effectDeps[i]
  const changed = !prev || !deps || deps.some((d, j) => !Object.is(d, prev[j]))
  if (changed) {
    cleanupFns[i]?.()
    const c = cb()
    cleanupFns[i] = typeof c === 'function' ? c : undefined
    effectDeps[i] = deps
  }
}
```

---

## 附：Hook 速查

| Hook | 触发渲染 |
|---|---|
| useState / useReducer | ✅ |
| useEffect / useLayoutEffect | ❌ |
| useMemo / useCallback | ❌ |
| useRef | ❌ |
| useContext | value 变时 ✅ |
| useTransition / useDeferredValue | 延迟渲染 |
| useId / useImperativeHandle / useDebugValue | ❌ |
| useSyncExternalStore | 订阅变时 ✅ |