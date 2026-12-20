# radcom-ai

Files for "A synthetic panadapter built with agentic AI" by John Carter, N6YU, RadCom, February 2027, pp 24-27.

Follow the article's steps with the files here, then build your own app. The finished app is at [synthetic-panadapter](https://github.com/jcarter-labs/synthetic-panadapter).

![Masterplan generator flow: the Masterplan Generator, an idea and a screenshot feed the Masterplan Phase (Ground Rules, Project Brief, Architecture, Task Plan), which produces a customised masterplan for the Coding and Testing Phase (Task 1, Task 2 ... Verified App)](figures/fig-5-masterplan-flow.png)

## Changes since print

The article's figures and prompts were fixed before printing. I have revised some files since, so this repository differs from the printed pages.

- **The masterplan has been revised.** [`masterplan/masterplan.md`](masterplan/masterplan.md) is not the version printed in Figure 6. Most changes are wording; about six change what the agent does.
- **Figures 2, 6, 7 and 8 are revised:** a newer window of the finished app (2), the revised prompts (6), a starter screenshot with FREQ, BW, LOC and Fade buttons (7), and an `idea.md` for an app built on Windows 11 (8).

## Try it

1. Create a Projects folder if you don't have one, and a folder in it for your app idea, for example `myapp`.
2. Download [`masterplan-generator.md`](masterplan/masterplan-generator.md) into that folder. On GitHub, open the file and use the "Download raw file" button; saving the page's link can save a web page instead of the file. The article calls this file `masterplan.md`; [`masterplan/masterplan.md`](masterplan/masterplan.md) is an identical copy.
3. Add a text description of your idea (`idea.md`) and a screenshot or sketch of the screen you want (`screenshot.png`).
4. Make the folder its own Git repository, create a private GitHub repository for it, then commit and push the files.
5. Run your agent from that folder: Claude Code or Codex. I have tested both. I have not tested Gemini CLI.
6. Paste:

   ```
   Read and review the masterplan-generator.md and use it to customise a masterplan.md for myapp and screenshot.
   ```

7. Paste:

   ```
   Read and follow all the Ground Rules, and then execute the prompts in the masterplan.
   ```

8. When the agent has saved the customised masterplan, close the session and start a new one in the same folder (in Claude Code, type `/exit`, then `claude`). Paste:

   ```
   Build from masterplan.md, starting with Task 1. Keep going unless a test fails or you need my decision.
   ```

For the steps in between (review, tighten and commit the masterplan) and tips for when a build goes wrong, see [`masterplan/masterplan-expanded.md`](masterplan/masterplan-expanded.md), the same generator with added commentary.

![The masterplan generator template, revised after printing: 20 prompts arranged under four sections](masterplan/masterplan-generator.png)

## Figures

The eight figures are in `figures/`. Figures marked revised after printing differ from the printed pages.

| Fig | Description | Image |
|---|---|---|
| 1 | Desert photo (my portable operating position) | [fig-1-desert-operations.jpeg](figures/fig-1-desert-operations.jpeg) |
| 2 | DX Spotter screenshot, **revised after printing** (the finished app on Windows: RBN spots on the left scale, POTA on the right) | [fig-2-screenshot-app.png](figures/fig-2-screenshot-app.png) |
| 3 | POTA.app spots from web pass through | [fig-3-dx-spotter-flow.png](figures/fig-3-dx-spotter-flow.png) |
| 4 | The steps of setting up GitHub | [fig-4-github-setup-flow-v7.png](figures/fig-4-github-setup-flow-v7.png) |
| 5 | Masterplan flowchart (inputs to a verified app) | [fig-5-masterplan-flow.png](figures/fig-5-masterplan-flow.png) |
| 6 | Masterplan generator template, **revised after printing** (20 prompts in four sections) | [fig-6-masterplan-template.png](figures/fig-6-masterplan-template.png) |
| 7 | Band-map starter screenshot, **revised after printing** (FREQ, BW, LOC and Fade buttons), given to the agent to show the general look wanted | [fig-7-screenshot-starter.png](figures/fig-7-screenshot-starter.png) |
| 8 | `idea.md`, **revised after printing** (the app brief, for an app built on Windows 11) | [fig-8-idea-clean.png](figures/fig-8-idea-clean.png) |

## Layout

- `masterplan/masterplan-generator.md` - the masterplan generator
- `masterplan/masterplan.md` - an identical copy, named as the article calls it
- `masterplan/masterplan-expanded.md` - the generator with commentary, getting-started steps and wrap-up
- `masterplan/masterplan-generator.png` - an image of the generator
- `figures/` - figures 1 to 8 for the article (screenshots as lossless PNG)
- `CITATION.cff` - how to cite this repository
- `LICENSE` - the Creative Commons Attribution 4.0 licence

## About the article

Operating remotely from the Mojave Desert with a KX3 and no panadapter, I wanted a synthetic panadapter, a display showing locally heard RBN and POTA spots on a single frequency scale, and I couldn't find an existing program that did both. Asking an AI chat window to build one gets you started quickly, but the result rests on silent assumptions and can't be reproduced a few months later.

This article shows a more dependable method, borrowed from the workbench: write a masterplan, which is the software equivalent of a schematic, before any code is built. I begin with a short guide to setting up Claude Code and GitHub for readers who have never used a terminal, then follow the masterplan's four parts (Ground Rules, Project Brief, Architecture and Task Plan) from a one-paragraph idea and a single screenshot to a working program. The masterplan, not the AI's output, is what you keep and share.

It grew from my 2026 RSGB Convention talk, "The Spec Is the New Schematic" (slides and template: [rsgb-sdd-n6yu](https://github.com/jcarter-labs/rsgb-sdd-n6yu)).

## Licence

Everything in this repository, including the masterplan generator and the figures, is released under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0; see [`LICENSE`](LICENSE)). You may copy, adapt and share it, including commercially, if you credit John Carter and say if you made changes. Copyright 2026 John Carter.
