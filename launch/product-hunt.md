# Product Hunt launch page — Visual Study Codes

**Status:** Draft prepared; not published.  
**Product:** https://github.com/kkkkkkkaro-cyber/visual-study-codes

## Product listing

- **Name:** Visual Study Codes
- **Tagline (49/60):** 16 reusable commands for clearer AI study visuals
- **Description (under 500 characters):** Turn topics, notes and your own plans into structured visuals with 16 reusable slash commands. Make sketchnotes, roadmaps, flowcharts, timelines, decision matrices and planners in Claude or Codex. Bilingual English/Chinese instructions. ChatGPT users can follow the prompt-based setup guide.
- **Website:** https://github.com/kkkkkkkaro-cyber/visual-study-codes
- **Pricing:** Free / open source (MIT). No paid tier is being claimed.
- **Suggested tags:** Productivity; Education; Artificial Intelligence
- **Launch type:** Maker launch (the repository owner must select the maker role and connect their own Product Hunt account).

## Gallery order

1. `../examples/launch-sketchnotes.svg` — sample output: retrieval-practice sketchnotes.
2. `../examples/launch-flowchart.svg` — a decision flow for choosing the next study action.
3. `../examples/launch-decision-matrix.svg` — compare study techniques by use case.
4. `assets/logo.svg` — square logo.

Product Hunt's current help page recommends a 240×240 logo and a 1270×760 gallery image. The logo and gallery media must be uploaded in a supported raster format in the Product Hunt editor; these SVG masters should be exported to PNG before upload. Include at least one gallery image; three or more is preferable. See [Product Hunt's product-page guide](https://help.producthunt.com/en/articles/17834537-4-build-your-product-page).

## Maker's first comment (draft)

Hey Product Hunt 👋

I built Visual Study Codes because I kept seeing the same problem: asking an AI assistant to explain something visually often means writing a long prompt again and again, and the output format changes every time.

This project turns that into a small, reusable command system. Type a code such as `/sketchnotes`, `/flowchart`, `/roadmap`, or `/decision-matrix`, then add a topic or your own notes. There are 16 formats in total, with English and Chinese instructions.

It works as a Skill in Claude (Claude Code and Claude web/desktop custom Skill upload) and Codex. ChatGPT supports native Skill upload in eligible Business, Enterprise, Healthcare and Edu workspaces where the feature is enabled; other accounts can use the documented prompt-based adaptation.

It's free and MIT-licensed. I'd especially value feedback on three things:
1. Which visual format would you actually use more than once?
2. Is the setup clear enough for someone who has never installed an Agent Skill?
3. Where does a normal AI response already do this well enough, making a separate command system unnecessary?

Honest criticism is welcome. Thanks for taking a look.

## Product Hunt FAQ

**Is it free?**  
Yes. The repository is MIT-licensed and the current project is free.

**Which assistants are supported?**  
Claude Code and Codex use the Skill from their local skills directories. Claude web/desktop supports custom Skill ZIP uploads on Free, Pro, Max, Ultra, Team and Enterprise plans when code execution is enabled; organization admins may restrict this. The ZIP must contain a folder named `visual-study-codes` at its root. See [Anthropic's official guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude). Eligible ChatGPT Business, Enterprise, Healthcare and Edu workspaces can upload the repository ZIP as a Skill, subject to workspace permissions. Other ChatGPT accounts can use `CHATGPT.md`. See [OpenAI's Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

**Does it generate images?**  
The skill asks the assistant to create structured visual outputs, preferably with the visual tools available in that environment or as a self-contained HTML file. The exact rendering depends on the assistant and tools available.

**Does it make up tasks in planners?**  
No. The planner instructions say to use only the user's supplied tasks, dates and habits, leaving missing information blank.

## Pre-launch checks

- [x] Export SVG masters to PNG at the required dimensions; verify all four PNG dimensions and visually inspect the three gallery images and logo. (25 Dec 2026; maker upload still pending)
- [ ] Confirm the maker's Product Hunt account and profile are ready.
- [ ] Confirm all three demo outputs render correctly in the repository.
- [ ] Test the installation from a clean Claude/Codex environment.
- [ ] Decide the launch date only after the above checks.
- [ ] Owner publishes and remains available to answer comments.

## Claims we must not make

- Do not say ChatGPT natively installs the GitHub Skill.
- Do not claim users, downloads, retention, ratings or revenue without evidence.
- Do not claim the tool is scientifically validated; the research references support example content, not product efficacy.
- Do not ask for upvotes or incentives in exchange for votes.

## Asset audit — 27 November 2026

The official Product Hunt help page was checked again today: logo recommended at **240×240 px** (JPG, PNG or GIF, up to 2 MB), gallery images recommended at **1270×760 px**, with at least one image required and three or more listed as a recommended enhancement. [Official Product Hunt guide](https://help.producthunt.com/en/articles/17834537-4-build-your-product-page).

The three gallery masters and logo are present as SVGs in the repository, but they are **not yet upload-ready**: raster exports (PNG/JPG) and a final visual inspection are still required. This launch remains unpublished.

## Demo render check — 27 November 2026

A live browser check of the rendered README confirmed that all three SVG gallery samples are visibly displayed in the README itself. Direct GitHub SVG code-viewer pages may show the source view rather than the diagram; that is not a broken image in the README. The Product Hunt gallery still needs PNG/JPG exports and inspection before upload.


## Documentation compatibility check — 4 December 2026

OpenAI's current [Skills in ChatGPT guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) now documents native Skill upload for eligible Business, Enterprise, Healthcare and Edu workspaces, subject to workspace permissions and availability. The README and `CHATGPT.md` have been updated to distinguish this route from the prompt-based adaptation available to accounts without Skills upload access. The Product Hunt FAQ now reflects the same distinction.

The repository remains MIT-licensed and free. The Product Hunt page is still a draft. The three gallery masters are SVG files at 1270×760 and the logo master is SVG at 240×240; the official Product Hunt uploader currently specifies JPG, PNG or GIF for the logo and image uploads. Raster exports and final inspection remain outstanding. See the [official Product Hunt page guide](https://help.producthunt.com/en/articles/17834537-4-build-your-product-page).


## Asset export — 25 December 2026

PNG upload assets have now been exported from the repository SVG masters for the Product Hunt editor:

- `launch-sketchnotes.png` — 1270×760
- `launch-flowchart.png` — 1270×760
- `launch-decision-matrix.png` — 1270×760
- `logo.png` — 240×240

The exports are available in the companion ZIP prepared for the maker: `visual-study-codes-product-hunt-png-assets.zip`. The ZIP is not committed to this repository. The Product Hunt draft is still unpublished; the maker must upload the assets, review the rendered page, verify their personal account, and submit/schedule the launch.

## Asset verification — 1 January 2027

The four PNG exports in the maker's companion ZIP were re-opened and checked in the working environment:

- `launch-sketchnotes.png` — valid PNG, 1270×760
- `launch-flowchart.png` — valid PNG, 1270×760
- `launch-decision-matrix.png` — valid PNG, 1270×760
- `logo.png` — valid PNG, 240×240

All three gallery images and the logo were visually inspected after extraction. The images are sample outputs, not screenshots of an interactive product session or testimonials. The ZIP remains a local maker deliverable and is not committed to the repository. The Product Hunt page has not been created or published; the maker must upload the images, check the rendered page and submit from their personal account.

The Claude upload instructions in the README were also refreshed on 1 January 2027 to include the current alternative navigation path: Customize → Skills → + → Create skill → Upload a skill, while retaining the Plugins → Add → Upload plugin route shown in Anthropic's help article.
