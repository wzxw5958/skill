# Exam Prediction Workflow

Use this when the user provides past exams, homework, quiz questions, or asks for high-probability future questions.

## Safety And Framing

Frame all predictions as study guidance. Never imply access to real upcoming exams. Do not help during an active exam or use leaked materials.

Preferred wording:

- "高概率复习方向"
- "可能变形题"
- "按已有材料推断的重点"
- "用于训练的模拟题"

Avoid:

- "这就是今年考题"
- "必考原题"
- "老师会出这道"

## Analysis Procedure

1. Extract every problem into a table:
   - Source file/name
   - Year or exam type if known
   - Topic
   - Method
   - Boundary/initial conditions
   - Required derivation
   - Physical interpretation
   - Difficulty
2. Tag each problem by course module:
   - Maxwell equations and boundary conditions
   - Electrostatic boundary-value problems
   - Magnetostatics and vector potential
   - Conservation laws
   - Electromagnetic waves in media
   - Radiation and retarded potentials
   - Special relativity/covariance
   - Charged-particle radiation and interaction
3. Identify repeated patterns:
   - Same physical setup with changed geometry
   - Same method with changed boundary condition
   - Same theorem with a proof/interpretation variant
   - Same formula requiring different limiting-case analysis
4. Compare against the current lecture coverage and the midterm/final split.
5. Produce priority tiers:
   - A: very likely and central
   - B: plausible and important
   - C: lower probability but good discriminator
6. Generate practice questions that transform old questions rather than copying them.

## Prediction Heuristics

Raise priority when a topic:

- Appears in lectures, homework, and past exams.
- Requires both physical interpretation and calculation.
- Connects multiple chapters, such as boundary conditions plus waves, or potentials plus radiation.
- Exposes common conceptual mistakes.
- Was discussed as a difficult or unresolved issue.

Lower priority when a topic:

- Is only a one-line factual definition.
- Requires long algebra but little conceptual choice.
- Was already tested in the non-repeating portion of the course, unless it reappears in a new module.

## Output Template

Use this concise structure:

```markdown
**总体判断**
一句话说明考试更可能考什么能力。

**高概率方向**
| 优先级 | 主题 | 典型题型 | 为什么 | 训练建议 |

**模拟题**
1. 题目
   - 考点:
   - 方法:
   - 易错点:
   - 变形:

**复习顺序**
1. ...
```

## Problem Generation Rules

- Include derivation problems, not only numerical calculation.
- Include boundary-condition reasoning.
- Include "explain physical meaning" prompts.
- Include at least one problem that asks the student to check a limiting case.
- For final review, avoid repeating midterm-only content unless the final topic requires it as prerequisite.
