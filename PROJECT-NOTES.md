# Project notes: johnblanchette.co

A running record of decisions, so any new working session can pick up where we left off.
The full brief is in `CLAUDE.md`. Mockups are in `mockups/`; the current homepage mockup is `mockups/concepts-v4.html`.

## Decided

**Homepage**
- Header: a real night sky (Hipparcos stars around Ursa Major) in a rounded card. The Big Dipper emerges in three steps: field, seven stars, lines drawn one by one. No labels in the sky.
- "Making complexity **clear.**" The word "clear." (with its period) turns amber as the final line of the Dipper is drawn.
- Tagline, no period, one font (Libre Franklin Light), plain "&":
  Turning data into insights / & insights into stories
- Parallax on the header: locked in.
- Title always above or beside the Dipper (stacks below 1200px wide).
- Sections: sky header, Featured work (on paper), All work (on night), footer.

**Colour and type**
- Palette "Signature": paper #F6F4EF, navy #1F2E45, red #C21F2A, night #18263A, amber #FFB24A. No yellow.
- Headlines Newsreader, text Libre Franklin, labels IBM Plex Mono.

**Work grid**
- Pieces at their own proportions (justified rows, no square cropping), on the night background.
- White mat with rounded corners around each piece. No drop shadows on night.
- Hover: navy overlay covering the whole tile (mat included) with title, one-line hook and call to action, plus an amber glow and slight lift.
- Tiles too small for text, and all tiles under 900px wide: amber glow and lift only.
- Click: project page if there is one, otherwise an enlarged view.
- Digital work only. Hand-drawn sketches and photographed physical pieces go on the Visual Explorations page, not the grid.
- Shark boards shown without the big letters on top.

**Light backgrounds**
- Subtle drop shadows on images that sit on paper (Featured cards, project pages).

**Project pages**
- Our own format (not Visual Cinnamon's): title, one-line finding and facts first, then a framed hero image.
- Chapters joined by a constellation progress line; stars light in amber as you read.
- Scrollytelling where it helps tell the story.
- Beachscape chapters borrow John's deck titles: Tide of Information / Wave of Questions / Sea of Choices, Who it's for, Casting the Net / Reeling it in, Beachcombing for Insights, Smoothed by the Sea, Out with the Tide, Chart Your Course, Future work.
- Link the full write-up PDF at the bottom. Don't embed the deck.
- Master's program mentioned once, in the facts panel.

## Facts to use

- Cape Cod Beachscape: **147** public saltwater beaches, **1,119** Google reviews (say "1,100+"), 15 towns. Call it a "published guide" (not prototype / proof-of-concept).
- Worcester Cookoff polls: cider donuts 174 votes (2021), Italian subs 617 votes (2022).
- Links: LinkedIn https://www.linkedin.com/in/johnblanchette/ · Tableau Public https://public.tableau.com/app/profile/john.blanchette6406/vizzes · Beachscape StoryMap https://storymaps.arcgis.com/stories/ea06169c9fd945e0955f4553db8631ce · Instagram https://www.instagram.com/worcestercookoff/ and https://www.instagram.com/capecodbeachscape/
- About page: use the "Recent Cape Explorer. Longtime Cataloger, Categorizer." thread (Cookoff led to Beachscape).
- Power Plants (Tableau Public): published title "Connecting the Community: Meet Your Neighborhood Power Plants" (use on its page; short name "Meet Your Neighborhood Power Plants" in the grid); MVP titled "Knowledge is Power". Goal: community awareness of energy production; audience: US homeowners who pay the electric bill, energy-conscious. Data: Global Power Plant Database (WRI), 2019; 9,659 active US plants; renewables are 64% of plants but 17% of energy. Tools: R, Tableau. Key iteration: dark MVP to bright final (approachable, renewable emphasis); user testing added tooltips and narrative. Name-tag ("Hello, my name is") idea for local plants. Personas: Retiree Robert, Multi-Tasking Melinda.
- Proofreading note: Power Plants write-up says "an even further to a local level" (should be "and even further").

## Positioning

- Target roles: insights & intelligence leadership, with a focus on data storytelling.
- Site descriptor: "Strategic analytics & insights leadership, grounded in data storytelling." (Alternative: "Strategic analytics · Insights & intelligence · Data storytelling".) Keep "customer & product intelligence" in the About page and page metadata.
- Lead with identity; employers are proof. Running text order: Bose, General Motors, Hasbro ("nearly 18 years across..."). Job title appears only in the About page experience list (newest first).
- Leadership is by influence, no direct reports: say "leadership", not "leader". Proof points: led GM's Visualization Community of Practice; mentored at GM (formally) and Bose (informally); directed offshore consultants' work.
- Naming GM is fine (also on LinkedIn); describe the role generally, never show GM work, no implied endorsement. John to check GM's policy.
- Align LinkedIn and Tableau Public bios with the descriptor.

## Status (December 2026)

- **Live:** johnblanchette.co serves `index.html` from the `main` branch (GitHub Pages, Namecheap DNS, CNAME file). Only site files go on main: `index.html`, `assets/`, `.nojekyll`, `CNAME`. Mockups and notes stay on the working branch.
- Homepage links point to hosted versions for now: Beachscape → StoryMap (fireworks → Beachscape Instagram), Cookoff → Instagram, Food Swaps → Figma, Making a Splash → Figma, Power Plants → Tableau dashboard. Pieces without a hosted version open enlarged.
- To add a work piece: add a line to the `WORK` list in `index.html` and 800px/1600px images to `assets/img/`. Rows rebalance automatically so every row stays full.
- **In progress:** Beachscape project page (`mockups/project-beachscape-v3.html`). When ready, publish it and point the Beachscape links at it.
- **Open:** Adobe Stock license answer from the school; "What I learned" text for Beachscape; walkthrough video; Cookoff project page; About page; self-host fonts; flat export of Making a Splash.

## Open items

- **Adobe Stock photos:** likely licensed through the school's plan, so probably not usable on the portfolio. Don't use them until confirmed. Prefer John's own photos or a new personal license.
- **School license:** John is asking the school whether Adobe Stock assets (photos, the name-tag graphic) can be used in a personal portfolio. Affects Beachscape and Power Plants imagery.
- **Other Tableau vizzes** on the profile (dogs vs. cats; Ophidiophobia, fear of snakes): include as explorations?
- **Physical data photos** show the kids' names. Decide: keep, blur, or relabel.
- **Video:** a 60–90 second cut of the StoryMap walkthrough for the Beachscape page, hosted on YouTube or Vimeo, loaded only on click.
- **Grid text on narrow tiles:** revisit once the final images are in (taller rows or compact text).
- **Final step before launch:** proofread every page and every piece of work for spelling and grammar.

## How files arrive

Zipped batches attached in the chat, with one folder per project (`photos/`, `visuals/`). Only resized web versions go into this repository; originals stay out.
