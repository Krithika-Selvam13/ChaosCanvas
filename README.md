# ChaosCanvas 

**Inventor:** S Krithika

## The Problem
Developers and designers ship interfaces without real-world stress-testing, relying on slow, expensive manual QA. Existing AI review tools only give generic bullet-point critiques on static images without resolving conflicting UX trade-offs or letting you preview actual code fixes.

## How It Solves It
ChaosCanvas is a sandboxed UI testing engine where you upload a screenshot or paste raw HTML/Tailwind code and unleash a Mini-Dora Army of 4 adversarial AI user personas. The engine maps spatial friction coordinates, simulates an eye-tracking gaze path, runs a 2-round persona debate to resolve conflicting feedback, and generates a live Before vs. After code patch.

## Key Features
- **Spatial Vision & Gaze Mapping:** Gemini Vision scans the UI and outputs structured JSON bounding boxes, severity weights, and a predicted human eye-tracking scanpath.
- **Interactive Canvas & Live Diff Overlay:** Renders animated SVG gaze paths, glowing rage-click heatmaps, and clickable flaw pins directly over the UI, plus a side-by-side Before vs. After live preview.
- **2-Round Multi-Agent Debate:** 4 specialized AI agents (70-Year-Old Accessibility Advocate, Colorblind User, Rage-Clicking Gamer, Distracted Mobile User) critique independently, then debate each other to produce a single UX patch and a Usability Survival Score (0–100).
- **One-Click Code Export:** Generates copy-pasteable Tailwind/CSS fixes and exports the audit as Markdown / GitHub Issues.
## Tech Stack
React + Vite + Tailwind CSS, Gemini Vision API, HTML5 Canvas/SVG overlay.
