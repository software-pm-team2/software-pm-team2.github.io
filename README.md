# AI-Powered Quality Control Station · Presentation Site

**Live site:** https://software-pm-team2.github.io

An interactive presentation site for our team project in **INE 338 Project Management Applications** (Team 2, Istanbul Aydın University). Our project is a small conveyor line where a camera and an AI model check every product and a gate removes the defective ones. This site sits next to our PowerPoint and shows *why* the project matters.

## What's inside

| Slide | What it does |
|---|---|
| Spot the defect | A 6-second game: the audience tries to find 2 defective rings among 40 |
| 3D station | A live 3D model of the station. Click a part to see what it does, and watch defective parts get sorted out |
| How the AI sees it | A before/after slider: the human view vs. the AI view with the defect marked |
| Why it's worth it | Manual check vs. our station, plus machine vision market data |
| Risks & solutions | Each risk opens its solution and links to the related part in 3D |
| Closing | A live counter of how many products the station could have checked during our talk |

Other features: a QR code on the cover so the audience can open the site on their phones, presenter notes (press **N**), and keyboard navigation. It is one HTML file that also works offline.

## How I built it with AI

I built this site together with **Claude (Anthropic's AI assistant)**. The AI wrote most of the code. My job was to decide what the site should be, guide it, test it and put it online. Here is what I learned along the way:

- **Directing an AI on a real project:** I gave it our project PDF and photos, decided what to keep and what to cut (for example, I removed slides that repeated the PowerPoint), and asked for revisions until the result fit our presentation.
- **Thinking like the audience:** I focused on what would convince our instructor: an interactive game, a live demo and real market data, instead of more text.
- **Testing on real devices:** I checked the site on desktop and phones and found real problems: a host badge covering the navigation buttons, and a QR code showing a long preview address.
- **Deployment and hosting:** I first published the site on Netlify and learned about deploy previews, publishing, and free-plan credit limits.
- **Debugging a real-world problem:** A teammate could not open the Netlify site on mobile data. We found that some networks can block `*.netlify.app` addresses, so I moved the site to **GitHub Pages**.
- **GitHub for teams:** I created a GitHub organization for our team, transferred the repository into it, and set it up so the site lives at a short team address instead of my personal one.

**Takeaway:** AI can write code fast, but someone still has to make the decisions, check the result and get it working in the real world. This project taught me that part.

## Tech

HTML, CSS, JavaScript · [three.js](https://threejs.org/) for the 3D model · [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) for the QR code · hosted on GitHub Pages

*The 3D station is a concept model. Our prototype is not built yet, so the simulation shows how the station is meant to work, not measured results.*
