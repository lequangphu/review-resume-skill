# review-resume-skill

A Claude Code skill that acts as a senior job recruiter to screen and evaluate CVs/resumes. Get brutal, honest feedback on your resume with actionable improvements and impact estimates.

## What It Does

- Evaluates resumes against real-world screening standards
- Provides overall screening pass probability (0-100%)
- Identifies strengths and weaknesses with specific references
- Generates a prioritized action plan with impact estimates
- Checks for ATS compatibility, achievement quantification, and clarity

## Quick Install

```bash
git clone https://github.com/lequangphu/review-resume-skill.git ~/.claude/skills/review-resume
```

That's it! The skill is now available in Claude Code.

## Usage

### Invoke directly

```
/review-resume
```

### Auto-trigger

The skill automatically activates when you mention:
- "review my resume", "screen this CV", "evaluate my curriculum vitae"
- "how's my resume", "check my CV"
- "job application", "job search"

### Example

```
You: Can you review my resume for a Senior Software Engineer role at a tech startup?

[Attaches resume.pdf]

Claude: [Uses review-resume skill to provide structured assessment]
```

## Example Output

```markdown
# CV Screening Report

**Role:** Senior Software Engineer
**Company Type:** Mid-sized tech company
**Industry:** Technology

---

## Overall Screening Pass Probability: 65%

Solid technical foundation but lacks quantified achievements and impact statements.

---

## Strengths (Reasons For)

1. **Strong technical stack** - Experience with React, Node.js, and AWS matches requirements
2. **Clear progression** - Shows growth from Junior to Senior Developer
3. **Relevant experience** - 5+ years in web development aligns with role

---

## Weaknesses (Reasons Against)

1. **No metrics** - Achievements lack quantification ("improved performance" → by how much?)
2. **Generic bullets** - Many responsibilities without results
3. **Missing keywords** - No mention of testing, CI/CD, or system design

---

## Action Plan to Improve

| Priority | Action | Why It Matters | Estimated Impact |
|----------|--------|----------------|------------------|
| 1 (Quick) | Add metrics to all achievements | Senior roles demand measurable impact | +15% |
| 2 | Include testing/CI/CD experience | Required for Senior SE at tech companies | +10% |
| 3 | Add system design project | Demonstrates architectural thinking | +8% |

---

## Projected New Pass Probability: 98%
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)

No other dependencies required.

## License

MIT License - feel free to use, modify, and distribute.
