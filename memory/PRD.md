# idk's development — Roblox Studio Landing Page

## Problem Statement
"Make me a website for my roblox game studio, 'idk's development'. Make it so like you have multiple buttons for many links and make it modern with animations and a constellation"

## User Choices
- Links: Roblox Group, Discord, Google Forms (multiple applications)
- Theme: Deep space navy with white stars
- Layout: Minimal — hero + buttons
- Logo: Placeholder (user will upload later)

## Architecture
- Frontend only (static, no backend persistence needed)
- React + Tailwind + framer-motion + lucide-react
- Custom Canvas constellation (no extra deps)
- Font: Outfit (Google Fonts)

## Implemented (Dec 2025)
- Animated constellation background with mouse interaction (stars + connecting lines, twinkle, mouse glow)
- Hero section with gradient title, badge, subtitle, stat grid
- Community links: Roblox Group, Discord
- Application links: Builder, Scripter, 3D Modeler, UGC/Designer (placeholder URLs)
- Glass-morphic buttons with shine sweep on hover
- Aurora glow + noise overlay for depth
- Asymmetric minimal layout, fully responsive
- Footer with copyright

## Backlog (P1)
- User to provide real Roblox group / Discord / Google Forms URLs
- Real studio logo upload
- Featured games showcase (deferred per user choice "minimal")

## Backlog (P2)
- Team section
- Newsletter signup
- Analytics / link click tracking
