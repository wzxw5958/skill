# 王青电动力学 Skill

`wang-qing` 是一个用于学习王青老师清华《电动力学》课程的 Codex skill。它可以帮助分析讲义和课件、整理复习计划、用问题驱动的方式讲解知识点，并根据用户提供的作业题和历年题生成复习用的高概率题型预测。

## 功能

- 总结电动力学讲义、PDF 和 PPT。
- 构建期中、期末复习知识地图。
- 按知识点、解题方法和可变形方向标注历年题。
- 生成用于练习的模拟题。
- 参考公开资料中呈现的王青老师课程特点，采用严谨、问题驱动的讲解方式。

## 安装

把本文件夹复制到 Codex 的 skills 目录：

```powershell
Copy-Item -Recurse .\wang-qing-skill "$env:USERPROFILE\.codex\skills\wang-qing"
```

然后重启 Codex，或新开一个线程后这样调用：

```text
Use $wang-qing 分析我的电动力学讲义，并给出复习重点。
```

## 学术诚信

本 skill 只用于学习和复习。它不会冒充王青老师，不声称掌握任何未公开考试内容，也不应被用于正在进行的考试作弊。

## 文件内容

- `SKILL.md`：skill 的触发说明和工作流程。
- `references/profile-style.md`：公开教学风格资料和使用边界。
- `references/course-map.md`：电动力学课程知识地图。
- `references/exam-prediction.md`：历年题分析与模拟题生成流程。
- `agents/openai.yaml`：Codex 界面显示信息。
