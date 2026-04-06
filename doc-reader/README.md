# Doc Reader Skill - 文档阅读总结技能

一个强大的文档阅读和总结技能，支持读取和总结 Word、PPT、PDF、Excel 等常见文档格式。

## 功能特性

✅ **多格式支持**
- Word 文档 (.docx)
- PowerPoint 演示文稿 (.pptx)
- PDF 文档 (.pdf)
- Excel 电子表格 (.xlsx, .xls)

✅ **智能总结**
- 自动识别文档核心内容
- 生成结构化总结报告
- 支持中英文文档

✅ **报告生成**
- 生成格式规范的 Word 总结报告
- 可选生成简洁的 PPT 汇报材料

## 使用方法

### 触发关键词

当您说以下内容时，此技能将被激活：

```
"读取总结文档"
"生成汇报PPT"
"文档阅读总结"
"一键读懂"
"帮我看看这个文件"
"生成汇报"
"read and summarize"
"generate report from file"
```

### 基本使用流程

1. **提供文档**: 告诉技能您想要总结的文档路径
2. **自动处理**: 技能将自动读取、分析文档内容
3. **生成报告**: 生成 Word 总结报告
4. **可选PPT**: 如需PPT，将为您生成汇报材料

### 示例指令

```
请帮我总结这份文档: [文件路径]
帮我生成汇报PPT
一键读懂这个PDF文件
生成文档总结报告
```

## 模板文件

- `summary/summary_template.md` - Word报告模板
- `summary/ppt_template.md` - PPT汇报模板

## 依赖技能

此技能会调用以下子技能完成工作：

- `docx` - Word文档处理
- `pptx` - PPT演示文稿处理
- `pdf` - PDF文档处理
- `xlsx` - Excel表格处理
- `quick-reader` - 快速文档阅读

## 文件结构

```
doc-reader/
├── SKILL.md                      # 技能主文件
├── README.md                     # 使用说明
└── summary/                      # 模板文件夹
    ├── summary_template.md       # 总结报告模板
    └── ppt_template.md           # PPT汇报模板
```

## 输出示例

### Word 总结报告包含：
- 文档基本信息
- 执行摘要
- 核心要点列表
- 详细内容摘要
- 结论与建议

### PPT 汇报材料包含：
- 封面页
- 目录页
- 核心要点（2-3页）
- 详细内容
- 结论页
- Q&A页

## 注意事项

1. 确保提供的文档文件可读
2. 对于大型文档，处理时间可能较长
3. 支持中英文双语处理
4. 如需特定格式的报告，可在指令中说明

## 开发者信息

本技能由 CodeBuddy 提供，支持扩展和自定义。

---

*安装位置: `~/.codebuddy/skills/doc-reader/`*
