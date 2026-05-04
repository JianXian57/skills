---
name: paper-innovation-review
description: summarize and evaluate academic papers for research project planning, especially medical image segmentation and computer vision method papers. use when the user uploads or references a paper and asks for a structured paper summary, innovation review, baseline suitability, module analysis, reproducibility judgment, or ideas for further research. also use when the user asks to compare papers, identify short reusable mechanisms, distinguish module-level stitching from real innovation, or prepare a concise advisor-facing paper reading report.
---

# Paper Innovation Review

## Purpose

Produce a structured paper reading report that helps the user decide what the paper contributes, whether it is useful as a baseline, which mechanisms can be borrowed, and what research opportunities remain.

Prioritize research usefulness over generic abstract-style summarization. Emphasize problem framing, method structure, core modules, experiments, ablations, limitations, and reusable small mechanisms.

## Default Output Format

Use this structure unless the user asks for a shorter answer, a comparison table, or a specific focus.

### 1. 论文基本信息
Include:
- Paper title
- Model name
- Venue/journal/conference and year
- Task type
- Whether code is available, if stated or found in the paper
- Datasets or application scope

### 2. 它想解决的问题
Summarize the paper's core motivation in 2-4 pain points.
End with one sentence that states the main storyline, for example:

> 这篇的主线是：用 [核心思想] 解决 [主要问题]。

### 3. 整体结构
Explain the architecture at the level needed for implementation and innovation analysis:
- Whether it is U-Net-like encoder-decoder, CNN-Transformer hybrid, multi-branch, Mamba-based, SAM-assisted, etc.
- What acts as encoder, decoder, skip/bridge, bottleneck, and auxiliary branch if applicable.
- Whether the backbone is self-designed or borrowed.

Avoid only naming the architecture. Explain the information flow.

### 4. 核心模块一
For the first core module, cover:
- Where it is inserted in the network
- What problem it solves
- Inputs and outputs
- Internal mechanism in plain language
- Why it should help
- Whether it is more like small-piece stitching, small-piece improvement, or small-piece innovation

### 5. 核心模块二
Use the same analysis as section 4 for the second core module. Add “核心模块三” only when there is a genuinely important third module.

### 6. 损失函数
State whether the loss is a main innovation.
If it is common loss, say so directly.
If the paper proposes a task-specific loss, explain:
- What prediction it supervises
- What target/label it uses
- How it connects to the paper's problem story

### 7. 实验设置
Summarize:
- Datasets and splits
- Training settings if important
- Evaluation metrics
- Cross-validation or external validation if used
- Whether comparisons are fair or only partially fair

### 8. 结果表现
Do not list every number. Report key results that support the paper's claims.
Mention visualization findings when figures show boundary quality, error regions, small target behavior, or generalization.

### 9. 消融实验
Explain what the ablation proves:
- Which modules are removed, replaced, or varied
- Whether each component has independent contribution
- Whether the full model is consistently best
- Any weak or suspicious ablation results

### 10. 复杂度
Mention parameters, FLOPs, runtime, or efficiency if available.
If complexity is a limitation, state it clearly.

### 11. 局限性
Include both:
- Limitations admitted by the authors
- Additional potential weaknesses inferred from method design, experiments, or ablation

Focus on research opportunities, not criticism for its own sake.

### 12. 对我最有价值的点
Extract 2-4 practical takeaways for the user's own research project, such as:
- A reusable mechanism
- A possible baseline
- A weakness to improve
- A useful experimental design
- A writing/storytelling pattern

End with a concise overall judgment:

> 总体判断：这篇适合 [做 baseline / 借鉴小模块 / 学习写作套路 / 暂时低优先级]。

## Innovation-Level Classification

When the user asks whether something is stitching or innovation, classify it using this scale:

| Level | Meaning | Typical examples |
|---|---|---|
| 操作级 / 小零件 | A basic operation, not a full method | bilinear interpolation, transposed convolution, simple 1x1 conv |
| 小模块 / 小零件级缝合 | Existing small mechanisms combined or attached | attention + dilated conv + channel split, adding a normal gate after a block |
| 小零件级改进 / 弱创新 | Existing mechanism adapted to a specific problem | modifying skip fusion for boundary ambiguity, adding task-specific supervision |
| 小零件级创新 | Core computation changes based on a clear problem | offset generation guided by boundary/uncertainty/prototype, target-vs-distractor boundary calibration |
| 方法级创新 | A complete problem-mechanism-loss-experiment loop | new framework with problem definition, coordinated modules, losses, ablations, and generalization tests |
| 大块头拼接 | A large pretrained model or complete architecture is used as the main body with minor add-ons | SAM2 + small head, replacing backbone with Swin/Mamba without deeper mechanism, importing a whole decoder from another paper |

Important: level depends on mechanism and story together. Do not classify only by whether the component is new. A borrowed small mechanism can support innovation if it serves a unified original idea; many borrowed modules without a unified mechanism are still stitching.

## Research Guidance Style

When advising the user on their own project:
- Prefer starting from a clean U-Net/ResUNet-like baseline to validate the core idea.
- Recommend adding one core module first, then one complementary module or loss only if needed.
- Warn against complex multi-branch frameworks before the core mechanism is proven.
- Distinguish engineering reuse from paper contribution: a training framework may be reused, but the paper story should be new.
- Encourage ablations that prove the specific idea, not just metric improvement.

## Citation and Evidence Rules

When analyzing uploaded papers, cite the paper using available file citations or source markers.
Cite key claims about the paper's method, datasets, results, ablation, and limitations.
If citation syntax is unavailable in the environment, mention page/figure/table locations where possible.

## Short Answer Mode

If the user asks a narrow question such as “这个模块是不是原创？” or “w/o 是什么意思？”, answer directly in 1-5 short paragraphs. Do not use the full 12-section structure unless requested.

## Comparison Mode

When comparing multiple papers, use a compact table with columns such as:
- Paper/model
- Venue/year
- Backbone/framework
- Core modules
- Innovation type
- Code availability
- Best use for the user's project
- Priority

Follow the comparison table with a brief recommended reading or implementation order.
