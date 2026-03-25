# Job-Seeker Toolkit: Workflow Guide

This guide explains how the skills in job-seeker-toolkit work together to prepare you for job applications.

---

## The Complete Workflow

```
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    ┌────────────────┐
│  assess-fit │ -> │ bridge-resume│ -> │ build-portfolio │ -> │ interview-prep │
└─────────────┘    └──────────────┘    └─────────────────┘    └────────────────┘
       │                   │                    │                      │
       ▼                   ▼                    ▼                      ▼
   Gap Analysis      Resume Edits        Project Plan          Interview Ready
```

---

## Quick Start: Use the Orchestrator

The fastest way to prepare for a job application is to use `/job-craft`:

```
/job-craft
```

This runs all 4 core skills sequentially, passing outputs between steps automatically.

---

## Individual Skills

You can also run skills independently based on your needs:

### `/assess-fit` - Analyze Your Resume Against a Job

**When to use:**
- You have a job posting and want to know if you're a good fit
- You want to identify gaps before applying
- You're deciding whether to apply for a role

**What it does:**
- Compares your resume to a specific job description
- Identifies missing skills, weak areas, and quantification gaps
- Provides a fit score and prioritized action plan

**Output:**
- Fit score (0-100%)
- Strengths vs Gaps breakdown
- Prioritized action list

**Example:**
```
/assess-fit
[Provide resume and JD]
→ Get detailed gap analysis
```

---

### `/bridge-resume` - Edit Your Resume to Address Gaps

**When to use:**
- You've run assess-fit and want to fix identified gaps
- You want to improve your resume for a specific job
- Your resume lacks metrics or impact statements

**What it does:**
- Suggests specific resume improvements one at a time
- For each suggestion, you can **Confirm** or **Amend with your own words**
- Tracks all changes for you to apply

**Output:**
- List of suggested changes (one-by-one)
- Your confirmed/amended versions
- Summary of all updates to apply

**Example:**
```
/bridge-resume
[Provide resume and gaps/JD]
→ Review each suggested change
→ Confirm or provide your own wording
→ Get final list of edits to apply
```

**Key interaction:**
Each change is presented with:
- Current resume text
- Suggested improvement
- Why it helps
- ✓ Confirm or ✏️ Amend options

---

### `/build-portfolio` - Get Project Suggestions

**When to use:**
- You have skills that can't be addressed through resume edits
- You want to demonstrate technical abilities with projects
- assess-fit identified gaps that require portfolio work

**What it does:**
- Suggests specific portfolio projects to demonstrate missing skills
- For each project, explains:
  - **What:** Project description and tech stack
  - **Why:** How this demonstrates the skill to recruiters
- No code templates - just high-level guidance

**Output:**
- 3-5 prioritized project suggestions
- What to build, tech stack, why it works
- Recommended build order

**Example:**
```
/build-portfolio
[Provide gap analysis or JD]
→ Get project suggestions with what + why
→ Build and deploy projects
→ Add to resume and LinkedIn
```

---

### `/interview-prep` - Prepare for Interviews

**When to use:**
- You have an interview scheduled
- You want to anticipate questions and prepare responses
- You've updated your resume and want to practice talking about it

**What it does:**
- Generates likely interview questions based on JD
- Creates STAR method talking points
- Identifies red flags to prepare explanations for
- Suggests questions to ask the interviewer

**Output:**
- Technical questions with your talking points
- Behavioral questions with STAR frameworks
- Red flag preparation
- Questions to ask them

**Example:**
```
/interview-prep
[Provide JD and resume]
→ Get comprehensive interview prep
→ Practice responses out loud
→ Walk into interview prepared
```

---

## JD-First Workflow

All skills work best when you start with a **Job Description (JD)**:

1. **Find a job posting** you're interested in
2. **Run `/assess-fit`** with your resume + the JD
3. **Use the gap analysis** to guide next steps:
   - Resume-fixable gaps → `/bridge-resume`
   - Project-needed gaps → `/build-portfolio`
4. **Run `/interview-prep`** once your resume is updated
5. **Apply with confidence!**

---

## Skill Interactions

### assess-fit → bridge-resume

assess-fit produces a gap analysis that bridge-resume uses to:
- Prioritize which resume edits to suggest
- Target specific JD requirements
- Focus on high-impact changes

### assess-fit → build-portfolio

assess-fit identifies gaps that require portfolio work:
- Skills not shown in existing experience
- Technical abilities needing demonstration
- Complex system design requirements

### bridge-resume → interview-prep

Your updated resume from bridge-resume feeds into interview-prep:
- New talking points based on your improved resume
- Confidence from knowing your resume is stronger
- Consistency between resume and interview answers

### All → interview-prep

interview-prep synthesizes everything:
- JD requirements (from assess-fit)
- Your updated experience (from bridge-resume)
- Projects you've built (from build-portfolio)

---

## Common Workflows

### Workflow 1: New Job Application

```
/job-craft
→ Runs complete workflow automatically
→ Apply with optimized resume and interview prep
```

### Workflow 2: Quick Fit Check

```
/assess-fit
→ Decide if you want to apply
→ If yes, continue to Workflow 1
```

### Workflow 3: Resume Refresh

```
/bridge-resume
→ Improve existing resume for a specific role
→ Skip portfolio projects if time-constrained
```

### Workflow 4: Portfolio Building

```
/build-portfolio
→ Get project ideas for skills you want to demonstrate
→ Build at your own pace
→ Add to resume as you complete them
```

### Workflow 5: Interview Crunch

```
/interview-prep
→ Quick prep when interview is already scheduled
→ Focus on likely questions and red flags
```

---

## Tips for Success

### For Best Results with `/bridge-resume`:
- Take time with each suggestion - don't rush
- Use "Amend" when the suggestion doesn't sound like you
- Your authentic voice is better than perfect corporate speak
- Apply changes to your actual resume file after completion

### For Portfolio Projects:
- Deploy projects live so recruiters can click
- Write good READMEs explaining what you built and learned
- Don't build everything - pick 1-2 high-priority projects
- Connect projects explicitly to JD requirements

### For Interview Prep:
- Practice STAR responses out loud
- Research the company before the interview
- Prepare your "tell me about yourself" (2 minutes max)
- Always ask 2-3 thoughtful questions

---

## Skill Quick Reference

| Skill | Input | Output | When to Use |
|-------|-------|--------|-------------|
| assess-fit | Resume + JD | Gap analysis, fit score | Before applying |
| bridge-resume | Resume + gaps/JD | Suggested edits (confirm/amend) | To improve resume |
| build-portfolio | Gaps/JD | Project suggestions (what + why) | To demonstrate skills |
| interview-prep | Resume + JD | Questions, talking points, red flags | Before interview |
| job-craft | Resume + JD | Complete workflow | All-in-one preparation |

---

## Getting Started

1. **Install the skills** (see README)
2. **Find a job posting** you're interested in
3. **Run `/job-craft`** with your resume and the JD
4. **Apply the changes** to your resume
5. **Build 1-2 portfolio projects** (if suggested)
6. **Practice interview answers**
7. **Apply for the job!**

Good luck with your job search!
