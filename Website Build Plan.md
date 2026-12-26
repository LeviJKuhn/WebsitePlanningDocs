# Personal website build plan

**Goal:** a fast, recruiter-first site on GitHub Pages, with playful extras that never get in the way.
**Stack:** Astro 7, anime.js 5, Supabase for the drawing wall only. Your Node 24 is new enough.
**Page order:** intro, projects, resume, drawing wall, with socials in the intro and footer.

## Phase 1: Skeleton, live on day one
- [ ] Create the Astro project in the `LeviJKuhn.github.io` repo, replacing the "Testing" page
- [ ] Add a GitHub Actions workflow that builds and publishes on each push to `master`
- [ ] You: set Settings > Pages > Source to "GitHub Actions", then commit and push
- **Done when:** a placeholder page is live at https://levijkuhn.github.io/

## Phase 2: Recruiter content
- [ ] Intro with photo, one-liner and socials
- [ ] Projects generated from one Markdown file each, with demo and code links
- [ ] Resume section plus PDF download; leave phone and home address out of both
- [ ] Mobile layout, keyboard access, page title and link-preview image
- **Done when:** you would send the link to a recruiter. Everything after this is a bonus.

## Phase 3: Motion and playable projects
- [ ] Animated name intro that never delays the content, and respects reduced-motion settings
- [ ] Small live demo on one project card first, then others where it suits the project
- **Done when:** Lighthouse mobile performance is still 90 or higher

## Phase 4: Drawing wall
- [ ] Drawing canvas for mouse and touch, with colors, undo and clear
- [ ] Supabase storage: visitors can submit only; database rules hide unapproved drawings
- [ ] Size limits, rate limiting and a bot check on submissions
- [ ] Approve or reject from the Supabase dashboard; no custom admin page at first
- [ ] Draggable wall of approved drawings; the rest of the page works if Supabase is down
- **Done when:** tests confirm the public cannot read pending drawings or approve any

## Needed from you
- [x] Photo, one-line intro, resume PDF, social links ✅ 2026-12-24
	- I want this photo to be cropped so that it only include me. Here is the photo:![[Nice Selfie.png]]
	- One-line intro: "I'm a Machine Learning Engineer specializing in Agentic Workflows and Computer Vision."
	- Resume PDF: ![[Levi_Kuhn_Resume_NO.pdf]]
	- Socials: 
		- ljkuhn33@gmail.com
		- linkedin.com/in/levijkuhn
		- github.com/LeviJKuhn
- [x] Two to four projects, each with a sentence or two and any links ✅ 2026-12-24
	- A project I recently completed is a Solar Panel Defect Detection model using computer vision found here: https://github.com/LeviJKuhn/PanelVision. Come up with a single sentence for this project
	- A project Im currently working on is an agentic queue which will be used to complete this project found here: https://github.com/LeviJKuhn/AgenticQueue. Come up with a stand-in sentence for this project, it will likely change later
- [x] A free Supabase account, before Phase 4 ✅ 2026-12-24

## Open questions
1. Visual style? Recommend rauno.me-style restraint, with one bold accent color and anime.js-like motion.
	- I stated which site I design i want to emulate, you can choose the bold accent color right now which may be open to change later.  
2. Custom domain? Recommend starting on github.io; one can be added later.
	- Does it get more difficult the longer I wait? If not, add it as one of the more final (optional) steps
3. Who commits? Recommend that I edit and test locally, and you review, commit and push.
	- Agreed.
