# job-seeker-toolkit

A comprehensive Claude Code skill suite that acts as your complete job application coach. Assess fit, improve your resume, build portfolio projects, and prepare for interviews - all powered by AI.

## What It Does

The toolkit includes 5 integrated skills:

1. **`/job-craft`** - Orchestrator that runs the complete workflow end-to-end
2. **`/assess-fit`** - Compare your resume against a job description, identify gaps
3. **`/bridge-resume`** - Guided resume editing with confirm/amend for each change
4. **`/build-portfolio`** - Get project suggestions to demonstrate missing skills
5. **`/interview-prep`** - Prepare questions, STAR responses, and talking points

## Quick Install

```bash
git clone https://github.com/lequangphu/job-seeker-toolkit.git ~/.claude/skills/job-seeker-toolkit
```

That's it! All 5 skills are now available in Claude Code.

## Usage

### Option 1: Use the Orchestrator (Recommended)

```
/job-craft
```

Provide your resume and a job description. The orchestrator runs all 4 core skills sequentially, passing outputs between steps automatically.

### Option 2: Use Individual Skills

Each skill can also be run independently based on your needs.

#### `/assess-fit` - Analyze Resume-JD Fit

```
User: Can you assess my fit for this Senior Backend Engineer role?
[Pastes job description]
[Attaches resume.pdf]

→ Get fit score, strengths, gaps, and prioritized action plan
```

#### `/bridge-resume` - Guided Resume Editing

```
User: Help me improve my resume for this job.
[Provides resume and gap analysis]

→ Review each suggested change one-by-one
→ Confirm or amend with your own wording
→ Get final list of edits to apply
```

**Key feature:** Every change offers:
- ✓ **Confirm** - Use the suggested wording
- ✏️ **Amend** - Provide your own wording

#### `/build-portfolio` - Project Suggestions

```
User: What projects should I build to demonstrate the skills I'm missing?
[Provides gap analysis or JD]

→ Get project suggestions with:
  - What: Project description and tech stack
  - Why: How this demonstrates the skill to recruiters
→ No code templates - just high-level guidance
```

#### `/interview-prep` - Interview Preparation

```
User: I have an interview next week. Can you help me prepare?
[Provides JD and resume]

→ Get likely questions with your talking points
→ STAR method frameworks for behavioral questions
→ Red flag preparation
→ Questions to ask them
```

## Workflow

```
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    ┌────────────────┐
│  assess-fit │ -> │ bridge-resume│ -> │ build-portfolio │ -> │ interview-prep │
└─────────────┘    └──────────────┘    └─────────────────┘    └────────────────┘
   Gap Analysis      Resume Edits        Project Plan          Interview Ready
```

**Best practice:** Start with a Job Description (JD). All skills work better when targeting a specific job posting.

See [docs/workflow.md](docs/workflow.md) for detailed workflow guidance.

## Example Output

### assess-fit Output

```markdown
# Resume-JD Fit Assessment

**Role:** Senior Software Engineer
**Company Type:** Mid-sized tech company

---

## Overall Fit Score: 65%

Strong technical foundation but lacks quantified achievements and some required skills.

---

## ✅ Strengths

- React + Node.js experience matches requirements
- 5+ years of web development aligns with role level
- Progressive career growth shown

---

## ❌ Gaps

| Priority | Gap | Why It Matters | Action |
|----------|-----|----------------|--------|
| 1 | No AWS/cloud experience | Required for role | Build portfolio project |
| 2 | Achievements lack metrics | Senior roles demand measurable impact | Use bridge-resume |
| 3 | Missing testing/CI/CD experience | Expected for senior SE | Build portfolio project |

---

## 💡 Next Steps

1. Use `/bridge-resume` to add metrics
2. Use `/build-portfolio` for AWS/testing projects
3. Use `/interview-prep` to prepare talking points
```

### bridge-resume Output

```markdown
### Gap: Missing metrics for performance work

**Current resume text:**
• Improved React application performance

**Suggested change:**
• Reduced page load time by 40% using React.memo and code splitting

**Why this helps:**
JD emphasizes "performance optimization" - this quantifies your experience.

---

Choose:
✓ **Confirm** - Use this wording
✏️ **Amend** - Provide your own wording
```

### build-portfolio Output

```markdown
## Project: Cloud-Natural Task Queue

**What it is:**
Build a distributed task processing system where workers pull tasks from a
central queue. Implement features like task retry, dead letter queues, and
worker health monitoring.

**Tech stack:** Go, Redis, Docker, PostgreSQL

**Why this works:**
This demonstrates distributed systems fundamentals which directly addresses
the JD's "cloud infrastructure" requirement. Recruiters will see you
understand message queues, worker coordination, and fault tolerance.

**Priority:** High
**Time estimate:** Moderate
```

### interview-prep Output

```markdown
## 🔧 Technical Questions to Expect

### System Design

**Likely questions:**
- "Design a URL shortener"
- "How would you scale a real-time chat system?"

**Your talking points:**
- Mention your distributed task queue project from build-portfolio
- Discuss trade-offs between consistency and availability

---

## 🗣️ Behavioral Questions

### Leadership

**Likely question:**
"Tell me about a time you led a technical decision"

**STAR framework:**
- **Situation:** [Set up the scenario]
- **Task:** [What you needed to accomplish]
- **Action:** [What YOU did specifically]
- **Result:** [Quantified outcome]
```

## Auto-Trigger

Skills automatically activate when you mention relevant keywords:

- `/job-craft`: "prepare for job application", "help me get this job"
- `/assess-fit`: "assess my fit", "how well do I match", "resume vs JD"
- `/bridge-resume`: "improve my resume", "edit resume", "fix my resume"
- `/build-portfolio`: "what projects should I build", "portfolio for this job"
- `/interview-prep`: "prepare for interview", "interview prep"

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)

No other dependencies required.

## Project Structure

```
job-seeker-toolkit/
├── skills/
│   ├── job-craft/         # Orchestrator (runs all 4 steps)
│   ├── assess-fit/        # Resume-JD analysis
│   ├── bridge-resume/     # Guided resume editing
│   ├── build-portfolio/   # Project suggestions
│   └── interview-prep/    # Interview preparation
└── docs/
    └── workflow.md        # Detailed workflow guide
```

## License

MIT License - feel free to use, modify, and distribute.
