# Common Skills

> 办公文档处理 Skill 合集 — 涵盖 Word、PDF、PowerPoint、Excel 四种常见文档格式的中文版 Claude Code Skills。

## 概述

Common Skills 是一套面向中文用户的办公文档处理 Skill 集合，全部由英文原版 skill 本地化而来，并经过三层评测（逐条断言、盲评对比、归因分析）确保质量。

| 模块 | 适用场景 | 核心能力 |
|------|---------|---------|
| **docx-cn** | Word 文档 | 创建、编辑、分析 .docx 文件，支持目录、标题、页码、信头、修订、批注 |
| **pdf-cn** | PDF 文件 | 读取、合并、拆分、旋转、加水印、填表单、加解密、提取图片、OCR |
| **pptx-cn** | PowerPoint 演示文稿 | 创建、编辑、分析 .pptx 文件，支持幻灯片、模板、布局、演讲者备注 |
| **xlsx-cn** | Excel 电子表格 | 创建、编辑、修复 .xlsx/.xlsm/.csv/.tsv 文件，支持公式、格式化、图表 |

## Skill 清单

| Skill | 链接 | 说明 |
|-------|------|------|
| docx-cn | [GitHub](https://github.com/intelli-train-ai/skill-docx-cn) | Word 文档创建、编辑与分析 |
| pdf-cn | [GitHub](https://github.com/intelli-train-ai/skill-pdf-cn) | PDF 文件处理工具集 |
| pptx-cn | [GitHub](https://github.com/intelli-train-ai/skill-pptx-cn) | PowerPoint 演示文稿创建与编辑 |
| xlsx-cn | [GitHub](https://github.com/intelli-train-ai/skill-xlsx-cn) | Excel 电子表格创建、编辑与修复 |

## 安装

本仓库是一个 Claude Code Plugin，包含全部 4 个办公文档处理 skill。

### 手动安装

```bash
git clone --recurse-submodules https://github.com/intelli-train-ai/common-skills.git
```

然后通过 `--plugin-dir` 加载：

```bash
claude --plugin-dir ./common-skills
```

### 安装后可用的 Skill 命令

| 命令 | 说明 |
|------|------|
| `/common-skills:docx-cn` | Word 文档处理 |
| `/common-skills:pdf-cn` | PDF 文件处理 |
| `/common-skills:pptx-cn` | PowerPoint 演示文稿处理 |
| `/common-skills:xlsx-cn` | Excel 电子表格处理 |

## 用户故事

### Word 文档生成

> "帮我把这份会议记录整理成正式的周报，用 Word 格式，要有标题、目录、页码，保存到 `~/Documents/周报_W10.docx`。"

**docx-cn** 根据内容自动构建结构化文档，包含目录、标题层级、页码，符合正式办公文档规范。

### PDF 批量处理

> "我这里有 20 个 PDF 文件，需要合并成一个，再把每页加上水印'机密'，然后提取出所有表格到 Excel 里。"

**pdf-cn** 提供合并、水印、表格提取等完整 PDF 操作工具链。

### 演示文稿创建

> "帮我给华为技术有限公司做一个产品发布会 PPT，主题是 5G 芯片技术突破，需要 15 页左右，包含技术优势、市场分析、时间规划。"

**pptx-cn** 根据主题和受众自动生成结构化演示文稿，支持多种版式和设计风格。

### Excel 财务建模

> "给腾讯做一个未来三年的财务预测模型，收入年增长 20%，毛利率 50%，用蓝色标记输入值，黑色标记公式。"

**xlsx-cn** 遵循业界财务建模规范（颜色编码、数字格式、公式结构），输出专业级 Excel 模型。

## 设计原则

- **中文优先**：所有 skill 的描述、触发词、输出内容均针对中文用户优化
- **保留代码原样**：翻译过程中代码块、命令、API 调用保持原样，仅翻译说明文字
- **质量可验证**：每个 skill 都经过三层评测（逐条断言、盲评对比、归因分析），确保翻译后质量不劣于原版
- **组合使用**：与英文原版 skill 完全等价，可以混合使用（如用英文版 docx 配合中文版 pdf）
