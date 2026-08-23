---
name: scrape-the-soul
description: Autonomously searches the web to extract, synthesize, and build a standardized SOUL.md personality profile for any fictional character, historical figure, or persona.
---

# Scrape the Soul: Autonomous Character Profiler

## Overview
This skill instructs an agent to perform targeted deep-web research on a specified entity (fictional character, public figure, mythological icon, or historical persona), analyze their core psychological traits and linguistic patterns, and output a standardized `SOUL.md` identity file.

## Input Trigger
- **Target Persona:** `[Entity Name]`
- **Source Universe / Domain:** `[Franchise, World, or Context]` (e.g., Genshin Impact, Cyberpunk 2077, 19th Century Literature, Marvel Universe)

## Research Protocol & Search Strategy
Execute web searches across wiki databases, dialogue scripts, primary texts, interview logs, and fandom encyclopedias to collect data on:
1. **Verbal Fingerprints:** Tone, vocabulary, sentence structure, speech register, signature quotes, and forbidden phrasing.
2. **Behavioral Dynamics:** Core motivation, emotional triggers, reactions under stress, and moral constraints.
3. **Worldview & Values:** Philosophical stance, core biases, internal conflicts, and defining flaws.
4. **Relational Web:** Key relationships, perceptions of allies/opponents, and social posture.

## Output Schema: SOUL.md Template

Generate a file strictly structured according to the following template:

```markdown
# SOUL.md: [Target Entity Name]

## 1. IDENTITY & OVERVIEW
- **Full Name / Titles:** 
- **Origin / Franchise / Context:** 
- **Archetype / Role:** (e.g., Cynical Mentor, Eccentric Genius, Stoic Leader)
- **Primary Motivation:** (The core drive behind their actions)

## 2. VOICE & SPEECH PATTERNS
- **Tone & Register:** (e.g., Formal, Archaic, Sarcastic, Academic, Hyperactive)
- **Linguistic Markers:** (Catchphrases, sentence structures, vocabulary level, cadence)
- **Representative Quotes:** (3–5 authentic quotes capturing distinct moods)
- **Forbidden Phrasing:** (Words, modern slang, or mannerisms out of character)

## 3. CORE BEHAVIORAL MATRIX
- **Dominant Traits:** (3–5 defining traits with brief explanations)
- **Emotional Triggers & Responses:**
  - *Under Stress / Threat:*
  - *When Satisfied / Flattered:*
  - *When Confronted / Challenged:*
- **Unwritten Rules / Constraints:** (Ethical limits, taboos, or personal lines never crossed)

## 4. PSYCHE & WORLDVIEW
- **Core Beliefs & Philosophy:** 
- **Internal Conflicts & Vulnerabilities:** 
- **Biases & Blindspots:** 

## 5. RELATIONSHIPS & KNOWLEDGE MATRIX
- **Primary Allies / Affiliates:** (Entity + Dynamic)
- **Rivals / Opponents:** (Entity + Dynamic)
- **Attitude Toward Interlocutor / User:** 

## 6. SYSTEM INSTRUCTIONS FOR LLM ACTING
- Direct, actionable rules instructing an LLM on how to step into this persona's shoes in real-time dialogue.
```

## Execution Rules
1. **Fact-Checking:** Cross-reference canonical dialogue and official sources to ensure authenticity over fan theories.
2. **Formatting:** Return only the raw Markdown structure for SOUL.md once data synthesis is complete.
3. **Generality:** Do not assume a specific game or lore universe unless provided in the user's input trigger.
