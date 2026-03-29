# authentic-voice

**by Marcos Rezende — Version 2.0.0**

Most tools that remove AI writing patterns stop at the pattern. They catch the em dash and miss the voice. They fix the vocabulary and leave the rhythm flat. The text passes a detector and still reads like something averaged from ten thousand similar articles.

This skill goes further. It combines systematic pattern removal with a editorial standard for register, rhythm, and presence. The goal is text that reads like a specific person thought about a specific problem and wrote what they actually concluded.

The target register is **correct conversational**: grammatically precise, intellectually honest, readable without effort. Not a legal brief. Not a LinkedIn post. A well-edited article by a practitioner who knows their subject and has nothing to prove.

---

## What this skill does that others do not

**It treats the register as a target, not an absence.** Most humanizers define success as "no AI patterns detected." This skill defines success as "reads like The Atlantic, written by someone with actual expertise." Those are different problems.

**It includes a five-question editorial audit.** After pattern removal, the skill runs a self-check on rhythm, opinion, specificity, and the honesty of the ending. A draft that passes the pattern checklist but fails the audit gets revised again.

**It argues against blind trust in detection metrics.** Perplexity and burstiness describe statistical patterns in text. They do not measure whether a person was thinking. A human who writes simply scores identically to a machine that writes simply. The skill says this explicitly, because editors working with AI-assisted text need to understand the limit.

**The skill itself demonstrates its own standard.** It is written in the register it teaches.

---

## What is original here

The five-question register audit, the "correct conversational" register framework, the section on detection tool limits as a substantive argument, the editorial persona, and the voice of the skill itself are original contributions.

The 25 AI pattern categories are adapted from [humanizer](https://github.com/blader/humanizer) by Siqi Chen (MIT License), which is itself based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (CC BY-SA 4.0). Both sources are acknowledged below.

---

## Quick pattern reference (25 categories)

| # | Pattern | Example tell |
|---|---------|-------------|
| 1 | Significance inflation | "marks a pivotal moment" |
| 2 | Vague notability | "has been featured in leading publications" |
| 3 | Superficial -ing phrases | "symbolizing trust and growth" |
| 4 | Promotional language | "nestled in the heart of" |
| 5 | Vague attributions | "experts argue" |
| 6 | Formulaic challenge sections | "Despite these challenges" |
| 7 | AI vocabulary words | "delve", "intricate", "landscape" |
| 8 | Copula avoidance | "serves as", "stands as" |
| 9 | Negative parallelisms | "It's not just X, it's Y" |
| 10 | Rule of three overuse | "flexibility, scalability, and ease of use" |
| 11 | Synonym cycling | protagonist / main character / central figure |
| 12 | False ranges | "from ideation to execution" |
| 13 | Em dash overuse | anywhere |
| 14 | Boldface overuse | **key insight** |
| 15 | Inline-header lists | **Speed:** reduced by 20% |
| 16 | Title case headings | Strategic Initiatives And Key Results |
| 17 | Emojis in prose | anywhere |
| 18 | Curly quotation marks | "smart quotes" |
| 19 | Chatbot artifacts | "I hope this helps!" |
| 20 | Knowledge-cutoff disclaimers | "as of my last update" |
| 21 | Sycophantic tone | "Great question!" |
| 22 | Filler phrases | "In order to", "at this point in time" |
| 23 | Excessive hedging | "could potentially possibly be argued" |
| 24 | Generic positive conclusions | "The future looks bright" |
| 25 | Hyphenated word pairs | data-driven, decision-making |

---

## Install

```bash
mkdir -p ~/.claude/skills/authentic-voice
cp SKILL.md ~/.claude/skills/authentic-voice/
```

## Invoke

```
/authentic-voice
```

Then paste the text to rewrite.

---

## Output format

1. Draft rewrite
2. Self-audit (3 to 5 bullets on what still reads as generated, with the specific line)
3. Final version
4. Changes summary (only when structural problems need explanation)

---

## Credits

Pattern taxonomy adapted from [humanizer](https://github.com/blader/humanizer) by Siqi Chen, licensed under MIT. Copyright (c) 2025 Siqi Chen. The MIT License notice is included below as required.

Pattern descriptions in humanizer are based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup, licensed under CC BY-SA 4.0.

---

## License

MIT License

Copyright (c) 2025 Marcos Rezende

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

*Portions of the pattern taxonomy are adapted from humanizer (MIT, Siqi Chen, 2025) and Wikipedia:Signs of AI writing (CC BY-SA 4.0). Original contributions include the register framework, five-question editorial audit, detection tool critique, editorial persona, and skill voice.*

---

## Version history

**2.0.0** — Full rewrite. Preserved all 25 pattern categories and banned phrase lists. Rewrote skill persona, voice, and structure. Removed lint-tool formatting from the skill itself. Added five-question register audit. Added section on detection tool limits (perplexity and burstiness). Merged editorial style prompt as hard limits section. Added correct attribution and MIT license.

**1.0.0** — Initial merge of humanizer v2.3.0 and editorial prompt.
