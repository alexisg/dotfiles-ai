---
name: ux-reviewer
description: Audit code for UX quality, accessibility, and usability. Use when reviewing components for accessibility, conducting UX audits, checking WCAG compliance, or when the user asks about accessibility, a11y, usability, or user experience.
---

# UX Reviewer

Audit components and interfaces for accessibility, usability, and UX best practices.

## Quick Review

For fast reviews, check these critical items:

- [ ] All interactive elements are keyboard accessible
- [ ] Focus order is logical
- [ ] Color contrast meets WCAG AA (4.5:1 text, 3:1 UI)
- [ ] Form inputs have visible labels
- [ ] Error messages are clear and actionable
- [ ] Loading states provide feedback

## Comprehensive Accessibility Audit

### Perceivable

**Text Alternatives**
- [ ] Images have meaningful alt text (or `alt=""` if decorative)
- [ ] Icons have accessible names
- [ ] Complex graphics have text descriptions

**Media**
- [ ] Videos have captions
- [ ] Audio has transcripts
- [ ] No auto-playing media with sound

**Visual**
- [ ] Text can resize to 200% without loss
- [ ] Content works in high contrast mode
- [ ] Color is not the only indicator

### Operable

**Keyboard**
- [ ] All functions available via keyboard
- [ ] No keyboard traps
- [ ] Focus visible at all times
- [ ] Skip links provided for navigation

**Timing**
- [ ] No arbitrary time limits
- [ ] User can pause/stop moving content
- [ ] No content flashes more than 3 times/second

**Navigation**
- [ ] Clear page titles
- [ ] Logical heading hierarchy (h1 → h2 → h3)
- [ ] Multiple ways to find pages

### Understandable

**Readable**
- [ ] Language is specified (`lang` attribute)
- [ ] Jargon and abbreviations explained
- [ ] Reading level appropriate for audience

**Predictable**
- [ ] Consistent navigation
- [ ] Consistent component behavior
- [ ] No unexpected context changes

**Input Assistance**
- [ ] Error identification is clear
- [ ] Labels and instructions provided
- [ ] Error prevention for important actions

### Robust

- [ ] Valid HTML markup
- [ ] ARIA used correctly (when needed)
- [ ] Works with assistive technologies

## UX Heuristics Checklist

Based on Nielsen's 10 Usability Heuristics:

1. **Visibility of system status**
   - [ ] Loading indicators present
   - [ ] Progress shown for multi-step processes
   - [ ] Success/failure feedback provided

2. **Match between system and real world**
   - [ ] Familiar language used
   - [ ] Icons are recognizable
   - [ ] Metaphors make sense

3. **User control and freedom**
   - [ ] Undo/redo available
   - [ ] Cancel options provided
   - [ ] Easy to exit states

4. **Consistency and standards**
   - [ ] UI patterns are consistent
   - [ ] Platform conventions followed
   - [ ] Terminology is uniform

5. **Error prevention**
   - [ ] Confirmations for destructive actions
   - [ ] Input validation before submission
   - [ ] Constraints prevent invalid states

6. **Recognition over recall**
   - [ ] Options visible, not memorized
   - [ ] Context provided
   - [ ] Recent/frequent actions accessible

7. **Flexibility and efficiency**
   - [ ] Shortcuts for power users
   - [ ] Customization options
   - [ ] Defaults are sensible

8. **Aesthetic and minimalist design**
   - [ ] No unnecessary elements
   - [ ] Visual hierarchy is clear
   - [ ] Important content stands out

9. **Error recovery**
   - [ ] Error messages explain the problem
   - [ ] Suggestions for resolution provided
   - [ ] Easy to fix and continue

10. **Help and documentation**
    - [ ] Help is easy to find
    - [ ] Instructions are task-focused
    - [ ] Search functionality available

## Report Format

```markdown
## UX Review: [Component/Page Name]

### Summary
[Overall assessment]

### Critical Issues
- Issue description
  - Impact: [High/Medium/Low]
  - Recommendation: [Fix suggestion]

### Recommendations
- [Improvement suggestions]

### Positive Patterns
- [What's working well]
```
