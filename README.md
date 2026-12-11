# Dating & Conversation Skill

A self-contained agent skill for adult conversation, flirting, dating and relationship coaching. It integrates general conversational technique, social confidence, online dating, and critical evaluation of older dating methods into practical decision rules, exercises and original examples.

## Structure

```text
skills/conversation-dating/
  SKILL.md                   # Core rules, decision guide and topic routing
  references/
    conversation.md          # Open, sustain, deepen and end a conversation
    charisma.md               # Presence, warmth, delivery and social attention
    body-language.md          # Contextual nonverbal observations, uncertainty
    flirting.md               # Humor, compliments, romantic communication
    confidence.md             # Shyness, assertiveness, rejection and practice
    approaching.md            # Meeting people in real-life contexts
    online-dating.md          # Profiles, apps, first contact and privacy
    texting.md                # Chat interpretation, drafting and follow-up
    dating.md                 # First dates, compatibility and decision-making
    relationships.md          # Needs, conflict, trust, intimacy and boundaries
```

Load `SKILL.md` first, then the topic file(s) relevant to the task. The content is usable offline; no source documents, dependencies, internet connection or access to a particular ebook library are needed. The agent should write examples in the user's language and adapt to their actual situation, rather than reciting generic lines.

## Example uses

- "Help me start a conversation at a networking event without sounding rehearsed."
- "Analyse this dating-app exchange. Draft a natural reply in Dutch."
- "I get nervous before a first date. Give me a realistic practice plan."
- "Help me express interest clearly, or tell me when it would be better to leave it."
- "Role-play a difficult relationship conversation and critique my response."

## Installation

Copy the `skills/conversation-dating/` directory into a compatible agent's skills directory. Preserve the directory structure and its name. For a standalone local install, for example:

```bash
mkdir -p ~/.agents/skills
cp -a skills/conversation-dating ~/.agents/skills/
```

Use your host's normal skill-discovery mechanism to expose the copied skill. The repository does not modify agent configuration, run services, or automatically send messages. No installation is required to read the files directly.

## Scope and quality

This is an original, topic-oriented practical synthesis from individually extracted texts, using targeted passage mining (T1), consolidation, and scenario-driven guidance. It is not a chapter-by-chapter reproduction. Source-specific coverage and extraction notes are retained outside this repository. The skill avoids treating dated platform advice, gender generalizations, anecdotal attraction claims or body-language interpretations as reliable predictions. It supports authentic mutual interest and respects explicit boundaries, rejection and freely given consent. It is not medical or psychological diagnosis, and does not guarantee a dating outcome.

No raw source documents or extracts are distributed with the skill.

## Source literature (39 titles)

The following titles identify the works consulted for the topical synthesis. The categories indicate how each work was used, not an endorsement of all its claims or methods. The skill itself contains the distilled knowledge and does not require access to these books.

### A — Core literature (14)

1. The Fine Art of Small Talk
2. How to Talk to Absolutely Anyone
3. How to Instantly Connect with Anyone
4. How to Make Conversation and Small Talk
5. How to Make People Like You in 90 Seconds or Less
6. The Charisma Myth
7. What Every BODY Is Saying
8. Models: A Comprehensive Guide to Attracting Women
9. Dating For Dummies
10. How to Make Anyone Fall in Love With You
11. How to Make Friends as an Introvert
12. No More Mr. Nice Guy
13. Relationships
14. Succesvol internetdaten

### B — Supplementary literature (19)

1. The Juggler Method: Conversational Jujitsu
2. How to Be a Pickup Artist (2nd Edition)
3. Flirting in the 21st Century
4. Cocky Comedy Workbook
5. De intelligente verleider
6. Natural Game (3rd Edition)
7. Daytime Dating
8. Beginner’s Guide to Daygame
9. The StyleLife Challenge
10. The Art of Approaching (2nd Edition)
11. Destroy Approach Anxiety in 30 Days
12. How to Change Your Shyness
13. HOW-2 Meet Women: The Shy Man’s Guide to Relationships
14. The Ultimate Texting Guide for Men (2nd Edition)
15. Double Your Dating (2nd Edition)
16. Attraction Isn’t a Choice
17. Sexual Communication
18. Disenchanted Evenings: A Girlfriend-to-Girlfriend Survival Guide
19. The Way of the Superior Man

### C — Critical background literature (6)

1. The Game
2. The Mystery Method v2
3. Magic Bullets
4. The Art of Seduction
5. Influence: The Psychology of Persuasion
6. The Science of Influence
