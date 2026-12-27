# The 4 Cs of AI: stop chasing and get better while it gets better

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![The 4 Cs of AI](guia/assets/banner-en.jpg)](https://inematds.github.io/preparar-ia-2027/guia/en/)

## What it is

A free kit for people who use AI at work and feel they are always falling behind. Instead of chasing every new thing, you give AI a role: consultant, colleague, contractor or coach. Each role comes with a ready-made prompt and the signal for when to move on to the next one. All you need is an AI chat; there is nothing to code or install.

## 📖 User guide

**https://inematds.github.io/preparar-ia-2027/guia/en/**

## Ask your AI

```
I want to use AI with the four Cs method, where it has a role: consultant (answers), colleague (knows my work), contractor (does the job and stops where I tell it to) and coach (trains me).
Ask me one question at a time to find out which role fits my task this week. Then give me the ready-made prompt for that role and the signal that I can move on to the next one. Don't ask for data about clients, health or my finances.
```

## The 4 Cs sheet

| | 1 · Consultant | 2 · Colleague | 3 · Contractor | 4 · Coach |
|---|---|---|---|---|
| The AI | answers | thinks with you | does the job | trains you |
| You | ask better questions | think better | set stopping points and check | learn better |
| Move up when | even with AIMS, the output is generic because it doesn't know you | the result sounds like you | the recurring job has run for weeks, the stops work and you check | use it from day one |

Fill-in version: [kit/en/FICHA.md](kit/en/FICHA.md).

## How much it costs

The guide and the kit are free and open. You need an AI chat: many have a no-cost plan, with limits, and others require a subscription. The kit does not call any pay-per-use service.

## What's in the kit

This kit is for using AI in a clear role and continuing to learn. To do that, you get:

- [1 · Consultant](kit/en/1-consultor.md): a blank prompt with AIMS and the contract example.
- [2 · Colleague](kit/en/2-colega.md): introduction, interview and your idea first.
- [3 · Contractor](kit/en/3-contratado.md): a stopping-points sheet and what to check.
- [4 · Coach](kit/en/4-coach.md): rehearsal for a difficult conversation and the two buckets (information × transformation).
- [The 4 Cs sheet](kit/en/FICHA.md): the roles side by side and your next step.
- [Playbook](PLAYBOOK.en.md): four weeks to make it part of your routine.

---

## Technical setup

There is nothing to install: these are Markdown files. The `guia/` folder is a static page published by GitHub Pages.

## The process, from start to finish

1. 🧠 You open the [sheet](kit/en/FICHA.md) and mark your role for today.
2. 🧠 Paste the role's prompt into the AI chat and do a real task.
3. 🧠 Check the result and write down the signal for moving up.
4. 🧠 Whoever maintains the guide: edits the page body, builds and checks it with `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .`
5. ⚙️ `git push` publishes through GitHub Actions (`.github/workflows/pages.yml`).
