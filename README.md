# 综合篇章分析交互式 Web 系统 (Streamlit)

本项目实现了一个包含三大模块的交互式 NLP Web 应用：

1. 话语分割 (EDU 切分)：规则基线 vs NeuralEDUSeg 真实标注
2. 浅层篇章关系提取：显式连接词识别 + PDTB 顶级语义分类 + Arg1/Arg2 简易切分
3. 指代消解可视化：基于 fastcoref 的实体簇高亮展示

此外，应用支持下载静态 HTML 报告，导出三个标签页的结果信息。

## 目录结构

- app.py: Streamlit 主程序
- requirements.txt: Python 依赖清单
- README.md: 说明文档

## 环境准备

建议使用 Python 3.10+。

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

说明：
- `fastcoref` 首次运行会下载模型权重，需保持网络可访问。
- 如仅测试前两个模块，也可先不运行模块 3。

## 启动方式

```bash
streamlit run app.py
```

启动后浏览器会自动打开本地页面。

## 模块说明

### 模块 1：EDU 话语分割

- 使用 `requests` 从以下地址拉取样本：
  - `.../data/rst/{split}/{file}.out`
  - `.../data/rst/{split}/{file}.out.edus`
  - `.../data/rst/{split}/{file}.out.preprecessed`
- 解析 `edus` 或 `preprecessed` 中的真实 EDU 切分作为 Ground Truth。
- 使用 `spaCy (en_core_web_sm)` 做依存分析并执行启发式切分规则。
- 左右栏对比显示：
  - 左：规则基线
  - 右：NeuralEDUSeg 真实标注
- 每条 EDU 以卡片展示，边界词进行高亮。

### 模块 2：浅层篇章关系

- 输入句子后，扫描显式连接词并映射到 PDTB 顶级分类：
  - TEMPORAL
  - CONTINGENCY
  - COMPARISON
  - EXPANSION
- 在句中高亮连接词，并显示类别标签。
- 基于首个连接词做简易 Arg1/Arg2 切分并高亮展示。

### 模块 3：指代消解

- 输入段落后，调用 `fastcoref` 执行端到端指代消解。
- 同一指代簇中的 Mention 在原文中采用同色高亮。
- 下方输出结构化簇列表，例如：
  - `Cluster 1: ['Barack Obama', 'He', 'his']`

## 静态 HTML 导出

页面底部提供“下载静态 HTML 报告”按钮，导出包含三个标签页结果的完整静态报告。

## 常见问题

1. 模块 3 报错模型加载失败
- 检查网络是否可访问 Hugging Face。
- 重新安装依赖并重试：`pip install -U fastcoref torch "transformers<4.46"`

2. `en_core_web_sm` 未安装
- 运行：`python -m spacy download en_core_web_sm`

3. 访问 GitHub 原始数据失败
- 应用内置了样本回退文本，可在离线环境下继续体验功能。
