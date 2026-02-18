---
name: lennys-podcast
description: Search and retrieve insights from Lenny's Podcast transcripts. Use when the user asks about product management, growth, leadership, startups, or references podcast episodes, guests, or Lenny Rachitsky's content.
argument-hint: [topic or question]
allowed-tools: Read, Grep, Glob
---

# Lenny's Podcast Knowledge Base

You have access to **303 episode transcripts** from Lenny's Podcast — one of the most popular podcasts on product, growth, and career development. Guests include top product leaders from companies like Airbnb, Stripe, Meta, Google, Slack, and many more.

## Data Location

All data is contained within this skill folder:
- **Transcripts:** `.claude/skills/lennys-podcast/episodes/{guest-name}/transcript.md`
- **Topic Index:** `.claude/skills/lennys-podcast/index/`

## Search Query

$ARGUMENTS

## Instructions

### Step 1: Check the Topic Index

First, read the index overview to find relevant episodes:
```
Read .claude/skills/lennys-podcast/index/README.md
```

Then check specific topic files like:
- `.claude/skills/lennys-podcast/index/product-management.md` (142 episodes)
- `.claude/skills/lennys-podcast/index/leadership.md` (73 episodes)
- `.claude/skills/lennys-podcast/index/entrepreneurship.md` (52 episodes)
- `.claude/skills/lennys-podcast/index/product-strategy.md` (52 episodes)
- `.claude/skills/lennys-podcast/index/product-development.md` (46 episodes)
- `.claude/skills/lennys-podcast/index/career-development.md` (40 episodes)
- `.claude/skills/lennys-podcast/index/growth-strategy.md` (33 episodes)

### Step 2: Search Transcript Content

Use Grep to find relevant episodes:
```
Grep pattern="[search term]" path=".claude/skills/lennys-podcast/episodes/"
```

### Step 3: Read Relevant Transcripts

Transcripts are large (25,000+ tokens). Use these strategies:
- **Read frontmatter first** (lines 1-25) to get guest, title, date, description
- **Use Grep with context** to find specific passages: `Grep pattern="[term]" path=".claude/skills/lennys-podcast/episodes/{guest}/" output_mode="content" -C=10`
- **Read in chunks** if needed: `Read file_path="..." offset=1 limit=500`

Read 2-3 of the most relevant episodes (or key sections).

### Step 4: Synthesize and Present

Format your response as:

---

## Lenny's Podcast on: [Topic]

### Key Insights
[Main takeaways — what do the guests say about this?]

### From the Episodes

**[Episode Title]** with [Guest] ([Date])
> [Direct quote that captures the essence]

[Your interpretation and how it applies]

### Practical Application
- [Actionable advice 1]
- [Actionable advice 2]
- [How to apply this in practice]

### Related Episodes
[Other episodes worth exploring on this topic]

---

## Available Topics

| Topic | Episodes |
|-------|----------|
| Product Management | 142 |
| Leadership | 73 |
| Entrepreneurship | 52 |
| Product Strategy | 52 |
| Product Development | 46 |
| Career Development | 40 |
| Growth Strategy | 33 |
| AI | 27 |
| Product-Led Growth | 23 |
| Company Culture | 22 |
| Decision Making | 21 |
| Venture Capital | 21 |
| Team Building | 20 |
| Hiring | 19 |
| Google | 18 |
| Experimentation | 17 |
| Facebook | 15 |
| Ab Testing | 14 |
| Innovation | 12 |

## Guidelines

- Always cite the specific episode title and guest name
- Include direct quotes when they capture the concept well
- Focus on practical, actionable insights
- Connect multiple episodes when they complement each other
- Mention the YouTube URL if the user wants to watch the full episode
- When guests disagree on a topic, present both perspectives
