# MEMORY.md — NEWS VIEW Bio

## Project Structure
- `index.html` — Single-file static site (HTML + inline CSS + vanilla JS)
- `avatar-nv.png` / `avatar-nv.svg` / `avatar.jpg` — Profile assets
- `.git/` — Git repository (remote: `origin: https://github.com/nonovlt/news-view-bio.git`)

## Architecture Decisions
- **Stack**: Plain HTML/CSS/JS, no build step, no framework
- **Fonts**: System font stack (`-apple-system`, `SF Pro Display`, `SF Pro Text`) + Outfit via Google Fonts
- **Styling**: CSS custom properties (`:root`), glassmorphism with `backdrop-filter: blur`
- **Deployment**: GitHub Pages via `main` branch at `https://nonovlt.github.io/news-view-bio/`
- **Mobile**: Responsive via `@media (max-width: 480px)` + `env(safe-area-inset-*)` for iPhone notch/home indicator

## Modified Modules (Latest)
| File | Change | Commit |
|------|--------|--------|
| `index.html` | Dark iOS-style theme: glassmorphism, crimson glow, blur backdrop, spring animations | `42cbca8` |
| `index.html` | Mobile responsive: `max-width: 100%`, smaller avatar/padding/font, safe-area insets | `42cbca8` |
| `index.html` | Premium UI/UX: animated mesh gradient, floating crimson orbs, stronger glassmorphism, avatar glow, link hover glow | `388c9d4` |
| `.clineignore` | Skip lockfiles, media, build artifacts untuk hemat token Cline | `ba4d155` |

## Pending Tasks
- None currently

## Communication Rules (Principal Software Engineer)
- Bahasa Indonesia, concise, no filler greetings
- Plan-first: map files before editing, targeted `replace_in_file` only
- No `// ... existing code ...` placeholders
- Verify after changes (git status/log, build if applicable)
- Never hardcode secrets; use env vars