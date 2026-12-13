# product-growup

一个关于"如何持续进化"的小项目，包含两部分：

1. **evolver 三子 agent 体系** —— 把优化类任务按目标类型路由给对应专家的 CodeBuddy 子代理配置。
2. **pending-list 待定项管理页** —— 一个零依赖、双击即用的纯前端页面，也是 agent 优化流程的实践对象。

## 目录结构

本仓库根目录即 `product-growup/.codebuddy/agents/`。

```
.
├── README.md
├── evolver.md                # 总调度：路由 + 等待 + 汇总 + 回报
└── evolver/                  # 子代理与优化实践对象
    ├── skill-optimizer.md    # Skill 优化专家（自包含 skill-evolver 流程）
    ├── product-optimizer.md  # 产品/应用优化专家（自包含 app-evolver 流程）
    └── pending-list/         # 待定项管理页（index / style / app）
        ├── index.html
        ├── style.css
        └── app.js
```

## evolver 三子 agent 体系

主会话让 `evolver` 优化某个目标时，它先判定目标类型，再分派给对应专家：

| 目标 | 判定依据 | 派给 |
|---|---|---|
| Skill | 目录里有 `SKILL.md`，改的是触发词/流程/约束/资源 | `skill-optimizer` |
| 应用/产品 | 有代码、页面、服务、产品契约，改的是用户结果 | `product-optimizer` |
| 多目标 | 逐个绑定，不跨应用直接搬运成功经验 | 分别派发 |

职责边界：
- `evolver` 只做**路由、等待、汇总、回报**，不亲自实现，也不替用户拍板。
- 两个专家各自**自包含**原先 `skill-evolver` / `app-evolver` 的完整流程与 references 决策规则（owner 路由、证据分层、验收判据、边界），不依赖外部 skill 文件。
- `evolver` 设了 `background: true`，默认后台运行。**团队清理由主会话执行**（shutdown_request → shutdown_response → TeamDelete），不由 evolver 自动完成——实测 teammate 回报后 turn 即结束，自动收尾不稳定。
- 诊断类请求保持只读；证据支持时"有据不改"是有效结果；不启动自动改进循环。

加载方式：项目级 agent 在**下次启动会话**时自动加载；当前会话要用需先运行 `/agents` 注册。

## pending-list 待定项管理页

打开方式：双击 `evolver/pending-list/index.html`，无需服务器、无外部依赖。

功能：
- 新增待定项（回车或点"添加"，带空值校验）
- 勾选标记完成 / 恢复待定、单项删除、一键清除已完成
- 全部 / 待定 / 已完成 三档筛选与统计
- 数据存 `localStorage`，刷新不丢；存储不可用时降级为内存态
- XSS 防护：用户输入用 `textContent` 渲染，不拼 HTML
- 无障碍：完成按钮 `role=checkbox` + `aria-checked` + 带条目文本的 `aria-label`；筛选按钮 `aria-pressed`；重绘后焦点还原；触摸设备（`@media (hover:none)`）删除按钮常显

逻辑用 OOP 写法：`PendingItem`（数据模型）/ `Store`（localStorage 封装）/ `App`（控制器）。

## 验证状态

- 已完成：`node --check` 语法检查、合成 DOM harness 断言、逐行源码核对、敏感信息扫描。
- 未验证（本环境无浏览器二进制/真机）：真实浏览器运行时布局、`@media` 媒体查询命中、读屏器对无障碍属性的实际播报、`file://` 下 localStorage 权限。源码与合成断言不等于运行时通过。

## 仓库

https://github.com/shuangquanH/product-growup
