# 量潮人力资源档案

按法人主体归档的人力资源档案。

## 目录结构

```
.
├── quanttide-tech/        # 法人主体
│   ├── staff/             # 个人绩效：一人一个目录
│   │   ├── zhangguo/
│   │   ├── linliting/
│   │   ├── luoxiyun/
│   │   └── mengjinman/
│   └── group/             # 集体绩效：一个单元一个目录
│       └── ceo-office/
│           └── performance.md
├── quanttide-academy/     # 法人主体（实训基地）
│   └── staff/
│       ├── qinyuexin/    # 实训基地成员（联盟账号），以下同
│       ├── lijiehan/
│       ├── fengliangqin/
│       ├── panmengyuan/
│       └── liuyuejun/  # 实训基地秘书长（编外观测）
├── quanttide-institute/   # 法人主体
│   └── staff/
│       ├── linjiaju/
│       └── baoyuhang/
├── quanttide-class/       # 法人主体（班级集体绩效）
│   └── group/
│       ├── vibe-coding/           # AI编程班
│       ├── ai-creative/           # AI创意班
│       └── production-internship/ # 生产实习班
```

- 一级目录：法人主体，当前为 `quanttide-tech`、`quanttide-academy`、`quanttide-class`
- 二级目录：`staff/`（个人）与 `group/`（集体），现阶段记录在 `quanttide-tech` 下
- 三级文档：人员目录下固定两份——`training.md`（培训）、`performance.md`（绩效）

AI 工作约定见 [AGENTS.md](AGENTS.md)。
