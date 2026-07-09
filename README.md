# Wang Qing Electrodynamics Skill

`wang-qing` is a Codex skill for studying Wang Qing's Tsinghua electrodynamics course. It helps analyze lecture notes, organize review plans, explain topics in a problem-driven teaching style, and generate study-focused exam predictions from user-provided homework and past exams.

## What It Does

- Summarizes electrodynamics lecture PDFs/PPTs.
- Builds topic maps for midterm and final review.
- Tags past exams by knowledge point, method, and likely variants.
- Generates mock questions for study practice.
- Uses a rigorous, question-driven teaching style inspired by public information about Wang Qing's course.

## Install

Copy this folder to your Codex skills directory:

```powershell
Copy-Item -Recurse .\wang-qing-skill "$env:USERPROFILE\.codex\skills\wang-qing"
```

Then restart Codex or start a new thread and invoke:

```text
Use $wang-qing to analyze my electrodynamics lecture notes.
```

## Academic Integrity

This skill is for learning and review. It does not impersonate Wang Qing, does not claim access to private exam content, and should not be used for cheating during a live exam.

## Contents

- `SKILL.md`: skill trigger and workflow.
- `references/profile-style.md`: public teaching-style notes and boundaries.
- `references/course-map.md`: electrodynamics topic map.
- `references/exam-prediction.md`: past-exam analysis and mock-question workflow.
- `agents/openai.yaml`: Codex UI metadata.
