# Slot Machine Demo â€” nameeddtime

Playable 5x3 slot machine demo (Phaser 3 + TypeScript). Demo coins are stored in browser localStorage.

Quick start (dev)
1. Install dependencies
   npm install
2. Run dev server
   npm run dev
3. Build for production
   npm run build
4. Deploy to GitHub Pages
   npm run deploy

Features (MVP)
- 5x3 slot, 20 paylines
- Virtual reel-strips RNG, configurable RTP (~95% default)
- Wilds, Scatter -> free spins
- Demo coin balance persisted to localStorage (default starting balance: 1000)
- Admin top-up modal (password-protected; default password: admin123) â€” change this in src/config.ts
- Mobile responsive
- Phaser 3 + TypeScript + Vite

Notes
- Assets are placeholders. Replace assets/ contents with your preferred art and SFX.
