# Turn on the shared leaderboard

The game is ready for Supabase. Players do not need an account; they enter only a nickname. Their nickname, score, number correct, and completion time are stored so the Top 10 board can be shared across phones.

## One-time setup

1. Create a free project at [Supabase](https://supabase.com/dashboard).
2. Open **SQL Editor**, create a new query, paste everything from `supabase-setup.sql`, then select **Run**.
3. In **Project Settings → API**, copy the **Project URL** and the public **anon** (or **publishable**) key. Do not use the `service_role` key.
4. Open `supabase-config.js` in a text editor and replace both values between the quotation marks. Keep the file name unchanged.
5. Upload the entire `save_the_heart` folder to your GitHub repository: `index.html`, `supabase-config.js`, `supabase-setup.sql`, this guide, and the `assets` folder. GitHub Pages needs `index.html`, `supabase-config.js`, and `assets` to stay together in the same published folder.
6. Open the GitHub Pages link, enter a nickname, complete the game, then check that the Top 10 board shows the score.

## Important

- The anon/publishable key is meant to be visible in a browser. The SQL file enables Row Level Security so visitors can only read the board and submit a limited score record; they cannot edit or delete existing scores.
- Use nicknames only. The game does not collect email addresses, student IDs, or other personal details.
- A browser game cannot fully stop someone from trying to submit a fabricated score. For a high-stakes competition, use staff moderation or a server-side verification layer.
