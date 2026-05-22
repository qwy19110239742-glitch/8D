# 8D Report Skill for Claude Code

主机厂 SQE 8D 问题处理报告 skill，根据质量问题信息自动生成标准 8D 报告飞书文档。

## 功能

- 按 D1-D8 完整流程生成 8D 报告
- 5W2H 问题定义 + 故障明细表
- 发生原因/流出原因双维度 5Why 分析
- 短期措施（24h 内遏制）+ 长期措施（根因消除）
- 有效性确认 + 预防性横向展开
- 自动输出为飞书文档

## 安装

```bash
git clone https://github.com/qwy19110239742-glitch/8D.git ~/.claude/skills/8D
```

## 使用

```
/8D <飞书链接或本地文件路径>
```

示例：
```
/8D https://mi.feishu.cn/docx/xxxxx
/8D C:/质量问题报告.pdf
```

## 文件结构

```
8D/
├── SKILL.md                    # 主文件（工作流程、判定规则）
├── README.md                   # 本文件
└── reference/
    └── template.md             # 8D 模板结构参考
```

## 适用标准

- 8D 问题解决方法论
- AIAG FMEA 手册 第四版
- 小米汽车供应商质量管理要求
