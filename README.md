# 灵犀三组件 Benchmark 展示页（Demo）

文字、表格、演示三个组件的评测排行榜与评测逻辑展示页。单文件静态页面，无构建步骤，直接用浏览器打开 `index.html` 即可。

## 内容来源

- **示例数据**：榜单里的参评对象和分数（`index.html` 脚本顶部的 `ROWS`）。拿到真实结果后替换这一段即可。
- **按《灵犀三组件 Benchmark 论文框架 v1.0》**：测评集规模、三组件的 Gate 项、评分维度与权重（`TRACKS`、`RUBRIC`），以及 case74 的评分过程。

## 两个开关

`index.html` 脚本里的 `state`：

- `allTracks: false`：表格、演示两列显示「待上线」，只展示文字结果。
- `showAvg: false`：隐藏跨组件「综合」列。
