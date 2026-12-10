# Dating & Conversation Skill

A private, self-contained agent skill for adult conversation, flirting, dating and relationship coaching. It integrates general conversational technique, social confidence, online dating, and critical evaluation of older dating methods into practical decision rules, exercises and original examples.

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

Private project; no raw source documents or extracts are distributed with the skill.
