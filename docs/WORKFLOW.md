# Continuous Improvement Workflow

How to evolve your AI-assisted development setup over time.

## Getting Started

If you're new to this system:

**Day 1:** Copy relevant rules from this repo to your project
**Week 1:** Note patterns as you work (instructions you repeat, corrections you make)
**Week 2:** Create your first custom rule based on a pattern you noticed
**Month 1:** Establish a weekly review habit
**Ongoing:** Continuous refinement

The goal isn't perfection—it's gradual improvement. Even a few well-crafted rules can significantly improve your AI-assisted workflow.

## The Improvement Loop

```
Capture → Test → Refine → Share → Evolve
   ↑                                  │
   └──────────────────────────────────┘
```

## 1. Capture

**When to capture a pattern:**
- You've repeated the same instruction 3+ times
- You corrected the AI on something project-specific
- You discovered a better way to do something
- A workflow proved successful

**How to capture:**
```markdown
# In your notes or directly as a rule

## Pattern: [Name]
**Trigger:** When did I need to explain this?
**Instruction:** What did I tell the AI?
**Example:** Concrete before/after
```

**Quick capture method:**
At the end of a session, ask yourself:
- Did I repeat any instructions?
- Did I correct any AI mistakes?
- What worked particularly well?

## 2. Test

After creating a rule or skill:

1. **Immediate test:** Use it in a real task
2. **Edge cases:** Try variations and boundary conditions
3. **Colleague test:** Would another person understand this?

**Evaluation criteria:**
- [ ] Does it trigger when expected?
- [ ] Is the output consistently good?
- [ ] Does it handle edge cases?
- [ ] Is it the right abstraction level?

## 3. Refine

**Weekly review (5 minutes):**
- Scan rules you've used
- Note any that needed manual correction
- Flag any for improvement

**Monthly review (30 minutes):**
- Review flagged rules
- Consolidate overlapping rules
- Split rules that are too broad
- Remove rules that aren't used

**Refinement actions:**

| Problem | Action |
|---------|--------|
| Too verbose | Trim to essentials |
| Too vague | Add specific examples |
| Not triggered | Improve description/globs |
| Wrong output | Add constraints/examples |
| Overlapping rules | Merge or clarify scopes |

## 4. Share

When a rule or skill proves valuable across projects:

1. **Generalize:** Remove project-specific details
2. **Document:** Add clear description and examples
3. **Store:** Copy to this reference repository
4. **Organize:** Place in appropriate category

**Reference repo structure:**
```
ai-templates/
├── rules/
│   ├── core/           # Universal, always-apply
│   ├── react/          # React ecosystem
│   ├── swift/          # Swift/SwiftUI
│   └── [your-stack]/   # Add categories as needed
└── skills/
    └── [skill-name]/   # Each skill in its own folder
```

## 5. Evolve

**As AI capabilities change:**
- New models may need different prompting
- Some rules become unnecessary
- New features enable new workflows

**Periodic evolution review:**
- Are any rules compensating for fixed AI limitations?
- Are there new capabilities to leverage?
- Has your stack or preferences changed?

## Quick Reference

### Daily
- Note repeated instructions as you work
- Flag rules that need improvement

### Weekly (5 min)
- Review flagged items
- Create 1-2 quick rules from patterns

### Monthly (30 min)
- Full rule/skill review
- Consolidate or refine
- Update reference repo

### Quarterly (1 hour)
- Evolution review
- Major restructuring if needed
- Remove obsolete patterns
- Add new capabilities

## Templates

### Session Notes
```markdown
## Session: [Date]

### Repeated Instructions
- [Instruction I gave multiple times]

### Corrections Made
- [What I corrected and why]

### What Worked Well
- [Successful patterns]

### Rule Ideas
- [ ] [Potential rule to create]
```

### Rule Review
```markdown
## Rule Review: [Rule Name]

**Usage:** How often used this month?
**Effectiveness:** 1-5 rating
**Issues:** Any problems encountered?
**Action:** Keep / Refine / Remove / Merge
```

### Skill Review
```markdown
## Skill Review: [Skill Name]

**Triggers correctly?** Yes / Sometimes / No
**Output quality?** Good / Needs refinement / Poor
**Missing steps?** [List any]
**Improvement ideas:** [List any]
```
