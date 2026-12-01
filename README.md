# Influur Pulse · AI Campaign Generator + Analytics (concept)

**Iteration 1 answered "what campaign should I run?" Pulse answers "is it worth it?"** It keeps the prompt-first AI flow and puts audience targeting and expected impact on the same screen as the creative.

**[Open the live demo →](https://v0-influur-pulse-rosy.vercel.app)**  ·  Next.js · React · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion

> Independent design-engineering concept inspired by Influur. Not an official Influur product. See iteration 1 in **[Influur](https://github.com/KiranChandY/Influur)**.

---

## What changed from v1, and why

| v1 gap | Pulse change | Why |
|---|---|---|
| The AI guessed the audience | **Audience targeting** step before generating | Audience is the one input that changes both the creator match and the numbers, so it's worth asking for explicitly |
| A single "loading" moment | **Thinking → Generating** states | Two named states tell people what the AI is doing, which makes the wait feel shorter and more trustworthy |
| Creative with no numbers | **Estimated reach, engagement rate and campaign budget** next to the creative | The decision stays on one screen instead of sending people to a separate analytics dashboard |
| — | Same scroll-driven motion language | Continuity: v2 should feel like the same product, not a new one |

## Design decisions

**Analytics as context, not a destination.** Most tools put performance numbers in a separate dashboard. Here the three numbers that matter for a go / no-go decision sit right beside the creative. A brand can judge the idea and its cost in one look.

**Show fewer numbers.** Three metrics, not twelve. Reach, engagement and budget answer "is it worth it?". Anything more belongs in a post-launch report.

**Ask only for what the AI can't infer.** Platform and audience are explicit choices. Everything else comes from the prompt.

## Scope

This is a **front-end prototype**. The AI step is simulated with timed thinking and generating states, and the campaign and metrics use placeholder data. The focus is the interaction model and the information design. Real estimates would come from an LLM with structured output plus historical campaign data.

## Built with

| Area | Tools |
|---|---|
| Framework | Next.js (App Router), React, TypeScript |
| Styling | Tailwind CSS, shadcn/ui (Radix primitives) |
| Motion | Framer Motion |
| Prototyping | v0, deployed on Vercel |

## Structure

```
app/
  page.tsx              # prompt, platform and audience selection
  result/page.tsx       # generated campaign + analytics
components/
  animated-ai-chat.tsx  # AI prompt input with thinking and generating states
  menu-bar.tsx          # top navigation
  card/                 # result cards and grid
```

## Run locally

```bash
pnpm install
pnpm dev
# open http://localhost:3000
```

## What I'd do next

- Connect the prompt to an LLM that returns a structured campaign (creator, concept, channels) so the result is real.
- Show the confidence behind each estimate, so a brand can tell a solid number from a rough guess.
- Let people compare two generated campaigns side by side before choosing.

---

Designed and built by **[Kiran Chand Yellamelli](https://github.com/KiranChandY)**, design engineer · [Portfolio](https://kiranchandy.framer.website) · [LinkedIn](https://www.linkedin.com/in/kiran-chandy/)
