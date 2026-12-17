# Scholtz Cube Clock 🧊

Family Rubik's Cube solve timer and leaderboard.

- **Live:** https://dmanbruce.github.io/family-rubiks-leaderboard/
- One static page, `index.html`, using supabase-js from a CDN. No build step.
- Data lives in a Supabase project. Anyone can view; adding and deleting need the family passcode.
  The passcode is stored only as a bcrypt hash in the database and is not in this repo.
- The Supabase key in `index.html` is the public publishable key, which is safe to share.
