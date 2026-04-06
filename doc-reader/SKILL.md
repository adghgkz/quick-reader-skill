---
name: doc-reader
description: This skill should be used when the user wants to read, summarize, and generate reports from common document files (Word .docx, PowerPoint .pptx, PDF .pdf, Excel .xlsx) in both Chinese and English. Triggers include: "读取总结文档", "生成汇报PPT", "文档阅读总结", "read and summarize", "generate report from file", "文件总结报告", "一键读懂", "帮我看看这个文件", "生成汇报".
---

# Document Reader and Summarizer

## Purpose

This skill provides comprehensive document reading and summarization capabilities for common file formats (Word, PowerPoint, PDF, Excel) in both Chinese and English. It can generate structured summary Word reports and optionally create simple presentation PPTs.

## When to Use This Skill

Use this skill when the user:
- Wants to quickly understand a document's content
- Needs to generate a summary report from a document
- Requests a summary with or without a PPT presentation
- Says phrases like "读取总结文档", "生成汇报PPT", "文档阅读总结", "一键读懂", "帮我看看这个文件", "生成汇报"

## Supported File Formats

| Format | Extensions | Description |
|--------|------------|-------------|
| Word | .docx | Word documents |
| PowerPoint | .pptx | Presentation files |
| PDF | .pdf | Portable document format |
| Excel | .xlsx, .xls | Spreadsheet files |

## Workflow

### Step 1: Load Required Skills

First, load the appropriate skill based on file type:

- For Word (.docx): Use the `docx` skill
- For PowerPoint (.pptx): Use the `pptx` skill
- For PDF (.pdf): Use the `pdf` skill
- For Excel (.xlsx): Use the `xlsx` skill
- For quick document reading: Use the `quick-reader` skill

```markdown
# Load the relevant skill using use_skill tool
```

### Step 2: Read Document Content

Read the document content using the appropriate skill:

1. **Word (.docx)**: Use docx skill to extract text
2. **PowerPoint (.pptx)**: Use pptx skill to extract slides content
3. **PDF (.pdf)**: Use pdf skill to extract text
4. **Excel (.xlsx)**: Use xlsx skill to extract data and structure

### Step 3: Analyze and Summarize

Generate a comprehensive summary that includes:

1. **Document Overview**
   - Document title/type
   - Main topic/theme
   - Document structure

2. **Key Points** (5-10 bullet points)
   - Main arguments or findings
   - Important data or statistics
   - Critical conclusions

3. **Detailed Summary** (for complex documents)
   - Section-by-section breakdown
   - Relationships between concepts
   - Supporting evidence

4. **Conclusions and Recommendations**

### Step 4: Generate Summary Word Report

Create a well-formatted Word document using the `docx` skill:

**Document Structure:**
```
# [Document Title] - Summary Report

## Document Information
- File Name: [original filename]
- Summary Date: [current date]
- Language: [Chinese/English]

## Executive Summary
[2-3 sentence overview]

## Key Findings
1. [Key point 1]
2. [Key point 2]
...

## Detailed Summary
[Comprehensive analysis]

## Conclusions
[Main conclusions]

## Recommendations (if applicable)
[Actionable recommendations]
```

### Step 5: Generate PPT (Optional)

If the user requests a PPT presentation, use the `pptx` skill to create a simple presentation:

**PPT Structure (5-10 slides):**
1. Title Slide - Document title and summary date
2. Overview - Document purpose and scope
3. Key Findings (1-2 slides)
4. Detailed Analysis (1-3 slides)
5. Conclusions
6. Q&A or Thank You slide

## Reference Templates

### Summary Report Template
Location: `summary/summary_template.md`
Use this template for consistent formatting of Word reports.

### PPT Template
Location: `summary/ppt_template.md`
Use this template for PPT structure guidance.

## Best Practices

1. **Language Consistency**: Match the output language to the source document
2. **Structure**: Always provide clear hierarchical structure
3. **Length**: Adjust summary depth based on document complexity
4. **Formatting**: Use proper headings, bullet points, and spacing
5. **Completeness**: Ensure all key information is captured

## Error Handling

- If a file cannot be read, inform the user with specific error message
- For corrupted files, suggest alternative formats or manual input
- For very large files, process in sections if needed

## Notes

- This skill combines multiple specialized skills (docx, pptx, pdf, xlsx, quick-reader)
- Always load the appropriate sub-skill first before processing
- The skill works with both Chinese and English documents
