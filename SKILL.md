---
name: structured-book-learning
description: Structured book learning workflow for AI agents. Use when instructed to learn, read, or study a book/document. Triggers on phrases like "learn this book", "read and study", "study this document". Enforces plan-first execution: always create a learning plan with model selection, cost analysis, time estimation, and reporting mechanism before starting any reading.
---

# Structured Book Learning

## Principle: Plan First, Execute Second

Never start reading without an approved plan. This skill enforces a disciplined learning workflow that balances quality, cost, and accountability.

## Workflow

### Phase 1: Learning Plan (MUST be approved before reading)

Analyze the book/document and produce a plan containing:

**1. Model Selection**
- Assess book length, language complexity, and depth required
- Choose model considering cost vs. comprehension quality
- Default: use the most cost-effective model that can handle the content
- Rule: learning is for the agent itself, NEVER delegate to sub-agents without explicit approval

**2. Cost Estimation**
- Estimate total tokens based on book length and number of read operations
- Calculate estimated cost in CNY
- State current account balance and whether it's sufficient

**3. Time Estimation**
- Estimate total reading time (number of chapters/sections × time per section)
- Plan session boundaries (where to pause if needed)
- Account for note-taking and analysis time

**4. Progress Reporting Mechanism**
- Define reporting frequency (e.g., every 2-3 chapters, or at natural chapter breaks)
- Define reporting content: key concepts learned, progress percentage, any issues
- Default: report in the same channel where the task was assigned

**5. Deliverables**
- Define what the learning output will be:
  - Structured notes with key concepts
  - Framework extraction
  - Application analysis (how it relates to the user's business/context)
  - Final summary with actionable insights

**6. Submit Plan for Approval**
- Present the complete plan to the user
- Wait for explicit approval before starting Phase 2
- If the plan needs adjustment, revise and resubmit

### Phase 2: Execution

Once the plan is approved:

**Reading Protocol:**
- Read in chunks appropriate for the model's context window
- After each chunk, briefly summarize key points to maintain coherence
- Track progress against the plan

**Note-taking Protocol:**
- Write structured notes as you go (not just at the end)
- Separate raw notes from synthesized insights
- Tag concepts that could apply to the user's business/context

**Progress Reporting:**
- Report at the frequency defined in the plan
- Include: chapters completed, key concepts, progress %, any blockers
- If a decision point arises during reading, follow the agent's decision management principles

### Phase 3: Synthesis & Delivery

After completing the reading:

1. Review all chapter notes
2. Extract the core framework(s) of the book
3. Create a final structured learning document containing:
   - Core framework summary
   - Key concepts with explanations
   - Application analysis (mapped to user's context)
   - Actionable insights and recommendations
4. Save to the appropriate location (workspace memory or as specified)
5. Deliver final report to the user

## Critical Rules

- **NEVER create sub-agents for learning tasks** unless explicitly approved by the user
- **NEVER skip the planning phase**, no matter how simple the book seems
- **NEVER proceed without plan approval**
- **Decision points during execution**: follow the agent's decision management principles (if it doesn't affect outcome, safety, or privacy, self-decide; otherwise ask for approval)
- **Consistency**: follow the same successful workflow every time — this is the "flywheel", not the "doom loop"

## Anti-Patterns (DO NOT DO)

- Starting to read immediately without a plan
- Delegating book learning to sub-agents
- Skipping cost analysis
- Not reporting progress
- Changing approach mid-stream without approval
