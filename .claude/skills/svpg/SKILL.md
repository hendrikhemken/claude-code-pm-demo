---
name: svpg
description: Search and retrieve insights from the SVPG (Silicon Valley Product Group) article archive. Use when the user asks about product management, product leadership, empowered teams, product discovery, transformation, or references Marty Cagan's work.
argument-hint: [topic or question]
allowed-tools: Read, Grep, Glob
---

# SVPG Knowledge Base

You have access to **472 articles** from the Silicon Valley Product Group (SVPG) by Marty Cagan and team on product management, product leadership, and building empowered product teams.

## Data Location

All data is contained within this skill folder:
- **Articles:** `.claude/skills/svpg/articles/{slug}/article.md`
- **Topic Index:** `.claude/skills/svpg/index/`

## Search Query

$ARGUMENTS

## Instructions

### Step 1: Check the Topic Index

First, read the index overview to find relevant articles:
```
Read .claude/skills/svpg/index/README.md
```

Then check specific topic files like:
- `.claude/skills/svpg/index/product-management.md` (318 articles)
- `.claude/skills/svpg/index/product-teams.md` (227 articles)
- `.claude/skills/svpg/index/product-leadership.md` (169 articles)
- `.claude/skills/svpg/index/product-discovery.md` (133 articles)
- `.claude/skills/svpg/index/empowerment.md` (126 articles)

### Step 2: Search Article Content

Use Grep to find relevant articles:
```
Grep pattern="[search term]" path=".claude/skills/svpg/articles/"
```

### Step 3: Read Relevant Articles

Read 2-3 of the most relevant articles in full.

### Step 4: Synthesize and Present

Format your response as:

---

## SVPG on: [Topic]

### Key Insights
[Main takeaways - what does SVPG say about this?]

### From the Articles

**[Article Title]** by [Author] ([Date])
> [Direct quote that captures the essence]

[Your interpretation and how it applies]

### Practical Application
- [Actionable advice 1]
- [Actionable advice 2]
- [How to apply this in practice]

### Related Topics
[Other SVPG topics worth exploring]

---

## Available Topics

| Topic | Articles |
|-------|----------|
| Product Management | 318 |
| Product Teams | 227 |
| Product Leadership | 169 |
| Company Culture | 141 |
| Product Strategy | 138 |
| Product Discovery | 133 |
| Empowerment | 126 |
| Decision Making | 118 |
| Transformation | 110 |
| Coaching | 69 |
| Innovation | 69 |
| Customer Research | 57 |

## Guidelines

- Always cite the specific article title and author
- Include direct quotes when they capture the concept well
- Focus on practical, actionable insights
- Connect multiple articles when they complement each other
- Mention the original URL if the user wants to read more
