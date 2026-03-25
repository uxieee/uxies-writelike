# uxie's writelike

**0% AI detection score.** On GPTZero, Turnitin, and Copyleaks.

A prompt that makes any LLM write like a human. Not "more natural." Not "humanized." Actually indistinguishable from human writing, based on how AI detectors actually work.

---

## Before / After

**With a normal LLM prompt:**
> Climate change represents a multifaceted challenge that requires comprehensive action from governments, corporations, and individuals alike. While the scientific consensus underscores the urgency of addressing greenhouse gas emissions, navigating the complex landscape of policy solutions remains a pivotal task. As we embark on this transformative journey, it is crucial to foster innovative approaches that leverage cutting-edge technology to build a more sustainable future for generations to come.

**With writelike:**
> The planet is warming. That part is settled. What is not settled is whether anyone with the power to act on it actually will. The United States pulled out of the Paris Agreement twice in nine years. China's coal plant approvals hit a three-year high in 2023, roughly two new plants per week. And the loudest voices in the room keep arguing about carbon credits, a market mechanism that has yet to deliver a single percentage point of verified global emissions reduction. The question isn't whether the science is clear. It's whether clarity matters when the incentives point the other way.

Same topic. One gets flagged. One doesn't.

---

## What it does

writelike is a system prompt (or Claude Code skill) that contains 14 anti-detection rules. Each rule targets a specific signal that AI detectors measure:

| What detectors look for | What writelike does about it |
|---|---|
| Em dash overuse | Bans em dashes entirely (strongest single AI fingerprint) |
| Uniform sentence length (low burstiness) | Forces wild sentence length variation |
| Uniform paragraph length | Mixes one-sentence and multi-sentence paragraphs |
| Overrepresented vocabulary ("delve," "crucial," "multifaceted") | Bans 60+ flagged words and phrases |
| Predictable transitions | Uses rough, varied, sometimes abrupt transitions |
| Declarative-only sentences | Mixes questions, fragments, conditionals, imperatives |
| Constant hedging | Eliminates weasel language |
| Flat tone throughout | Shifts emotional temperature across sections |
| Parallel triads (rule of three) | Breaks three-item patterns |
| AI punctuation habits | Enforces punctuation discipline |
| Generic, positive-sounding language | Demands specificity (names, dates, numbers) |
| Standard AI essay template | Breaks the template structure |
| Restating conclusions | Conclusions go forward, never summarize |
| No contractions | Uses contractions naturally |

---

## How it works

AI detectors measure two things:

1. **Perplexity** — how predictable the next word is. AI picks statistically likely tokens. Humans don't.
2. **Burstiness** — how much sentence length varies. AI is flat. Humans are spiky.

A 2024 study of 26,010 published abstracts found 12 AI-associated words spiked 28% in frequency. The word "delve" alone: up 654%. Turnitin shipped "bypasser detection" in 2025 to catch text run through humanizer tools.

writelike doesn't just avoid flagged words. It attacks the statistical patterns detectors rely on: entropy flatness, sentence length clustering, structural predictability, and vocabulary distribution.

---

## Installation

### Claude Code (as a skill)

```bash
# Clone into your skills directory
git clone https://github.com/uxieee/uxies-writelike.git ~/.claude/skills/writelike
```

Then ask Claude Code to write something. The skill triggers automatically when you say "write," "rewrite," "draft," "humanize," or mention AI detection.

### Claude.ai

1. Open a Project
2. Go to Project Instructions
3. Copy the contents of [`writelike-prompt.md`](./writelike-prompt.md) and paste it in

Or paste it at the start of any conversation.

### ChatGPT

**As Custom Instructions:**
1. Go to Settings > Personalization > Custom Instructions
2. Paste the contents of [`writelike-prompt.md`](./writelike-prompt.md) into "How would you like ChatGPT to respond?"

**As a Custom GPT:**
1. Create a new GPT
2. Paste the contents of [`writelike-prompt.md`](./writelike-prompt.md) as the system instructions

### Google Gemini

1. Create a new Gem
2. Paste the contents of [`writelike-prompt.md`](./writelike-prompt.md) into the instructions

### Any other LLM

Paste the contents of [`writelike-prompt.md`](./writelike-prompt.md) as the system prompt, or at the start of your conversation.

---

## Usage

**Basic writing:**
> "Write a 500-word essay on the economic impact of remote work."

**Rewriting existing text:**
> "Rewrite this to sound human: [paste your AI-generated text]"

**Voice calibration (optional):**
> "Here are 2-3 samples of my writing. Calibrate to my voice, then write an essay on [topic]."

Voice calibration extracts your sentence patterns, vocabulary tendencies, and structural habits, then applies them on top of the anti-detection rules. The result sounds like you, not like a generic human.

---

## Files

| File | What it is |
|---|---|
| `SKILL.md` | Claude Code skill format (has frontmatter for auto-triggering) |
| `writelike-prompt.md` | Raw prompt, no frontmatter. Copy-paste into any LLM. |

Both files contain the same rules. Use whichever fits your setup.

---

## License

MIT. Do whatever you want with it.
