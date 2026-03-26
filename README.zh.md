[English](README.md) | 简体中文

# 学术雷达海报（Academic Radar Poster）

把学术“热点周报/雷达周报”渲染成一份 **高质量、单文件 HTML 学术海报**。

本项目使用 `academic-radar-poster` skill：自动搜索领域前沿论文、按规则评分与筛选、生成结构化深度内容，并最终渲染出包含图表、导航与论文卡片的交互海报。

## 效果预览

![学术雷达海报预览图 1](assets/image.png)

![学术雷达海报预览图 2](assets/image-2.png)

## 你将得到什么

- **输出文件：** `academic-radar-poster.html`
- **海报模块：**
  - 封面 Hero（关键词标签云 + 监测摘要数据）
  - 热点方向卡片（支持展开 / 收起）
  - 论文深度解析卡片（雷达图 + 完整文献信息 + 结果表格）
  - 趋势分析（SVG 图表）
  - 选题建议（3 个方向卡片）
  - 顶部固定导航 + 论文关键词高亮搜索
  - 论文归档表（按分数排序，且全部 >= 阈值）

## 输入要求（唯一必填）

- **核心研究关键词**（英文优先，逗号分隔）：**5–8 个词条**

示例：

`Please help me generate the latest academic radar poster on artificial intelligence and machine learning. Keywords: artificial intelligence, machine learning, deep learning, neural networks, transformers.`

## 评分与筛选（100 分制）

每篇论文按 **0–100** 分在五个维度计算，并只保留 **>= 75 分**（按分数从高到低排序）：

- 关键词匹配度：**35%**
- 学术影响力：**25%**
- 时效性：**15%**
- 新颖性：**15%**
- 来源可靠性：**10%**

## 备注

- 海报内容必须来自 **真实的网页检索结果**，并包含可访问的真实 URL。
- 图表使用 **纯 SVG / Canvas** 绘制；生成后可直接用浏览器打开查看。

