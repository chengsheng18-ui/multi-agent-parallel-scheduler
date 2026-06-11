# Task Status Tracking Reference

## 子任务状态流转

```
pending → running → completed
                 ↘
                  → failed → (fallback → completed)
```

- **pending**：已创建任务清单但未启动执行
- **running**：Worker正在执行中
- **completed**：Worker完成且结果通过成功标准验证
- **failed**：Worker执行失败（可降级为主控接手重新执行）

## Worker角色映射表

| Worker | 角色 | 擅长领域 | 主要工具 |
|--------|------|----------|----------|
| Worker1 | 检索员 | 联网搜索、信息收集、资料调研 | WebSearch, WebFetch, Grep, Glob |
| Worker2 | 分析师 | 数据计算、统计分析、模式识别 | Bash, Python, 计算器 |
| Worker3 | 文档员 | 文档整理、总结归纳、格式规范 | Read, Edit, Write, Grep |
| Worker4 | 工程师 | 代码编写、技术实现、工具开发 | Bash, 文件编辑, 编程 |
| Worker5 | 补充员 | 通用任务、交叉验证、格式校对 | 组合工具 |

## 任务拆分原则

1. **独立性**：子任务之间尽量解耦，减少依赖
2. **粒度适中**：每个子任务应在2-3轮内可完成
3. **规模均衡**：各子任务工作量不宜差距过大
4. **成功标准客观化**：每个子任务必须有可量化的验收标准
5. **不超过5个并行**：超过则分组分批执行
