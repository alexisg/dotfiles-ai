# Model Guidance

When to use different AI models based on task type, cost, and effectiveness.

## Model Tiers

### Fast Models
**Characteristics:** Quick responses, lower cost, good for mechanical tasks
**Examples:** Claude 3.5 Haiku, GPT-4o-mini

**Best for:**
- Simple refactoring
- Code formatting
- Variable renaming
- Adding comments
- Generating boilerplate
- Documentation updates
- Simple bug fixes

### Capable Models (Default)
**Characteristics:** Balanced speed and intelligence, moderate cost
**Examples:** Claude 3.5 Sonnet, GPT-4o

**Best for:**
- Component creation
- Feature implementation
- Design-to-code translation
- Code review
- Debugging typical issues
- API integration
- Test writing

### Most Capable Models
**Characteristics:** Highest reasoning ability, higher cost, may be slower
**Examples:** Claude Opus 4, o1, o3

**Best for:**
- Architecture decisions
- Complex debugging
- Security analysis
- Performance optimization
- Large refactors
- System design
- Novel problem solving

## Task-to-Model Mapping

| Task | Recommended | Why |
|------|-------------|-----|
| Rename variable across files | Fast | Mechanical, pattern-based |
| Create new React component | Default | Needs creativity + structure |
| Implement Figma design | Default | Design understanding + code gen |
| Debug intermittent issue | Capable | Complex reasoning needed |
| Add TypeScript types | Fast | Mostly inference from context |
| Write unit tests | Default | Understands code intent |
| Review PR for issues | Default | Analysis + suggestions |
| Design database schema | Capable | Trade-off analysis |
| Optimize performance | Capable | Deep understanding needed |
| Generate documentation | Fast | Follows existing patterns |

## Cost Considerations

### When to Use Fast Models
- You're doing many small operations
- Task is well-defined with clear patterns
- Speed matters more than perfect output
- You'll review/refine the output anyway

### When to Upgrade to Capable
- Task involves judgment calls
- Multiple approaches are possible
- Quality is critical
- Context is complex

### When to Use Most Capable
- Debugging that's stumped you
- Architecture decisions with long-term impact
- Security-sensitive code
- You need explanation of complex concepts

## Practical Guidelines

### Start Lower, Upgrade When Needed
Begin with a faster/cheaper model. If:
- Output quality is poor
- Model seems confused
- Task requires more nuance

...then switch to a more capable model.

### Consider Context Size
- Large codebases may need more capable models
- Simple file edits work fine with fast models

### Iteration Strategy
1. **Exploration phase:** Use capable model to understand the problem
2. **Implementation phase:** Use fast model for mechanical changes
3. **Review phase:** Use capable model to verify the solution

## Model Selection in Cursor

### For Agent/Subagent Tasks
When launching subagents with the Task tool:
- Specify `model: "fast"` for mechanical tasks
- Omit model parameter to inherit parent (usually best)
- Let the system choose for complex exploration

### For Chat
- Use faster models for quick questions
- Use capable models for implementation help
- Switch based on task complexity

## Summary

| Priority | Model | Cost | Use When |
|----------|-------|------|----------|
| Speed | Fast | $ | Mechanical, repetitive tasks |
| Balance | Default | $$ | Most implementation work |
| Quality | Capable | $$$ | Complex reasoning, architecture |

The goal is efficiency: use the right tool for the job, not the biggest hammer for every nail.
