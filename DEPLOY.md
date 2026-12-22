# Deploy (GitHub Pages) — needs Raka's GitHub auth, one time
Checked 2026-12-23: `gh auth status` = not logged in; no git credentials on this VM.
This folder is a clean, committed, deploy-ready repo. After auth, King runs:

    gh repo create rakapangestu-ly/sunset-apex-karts --public --source=. --push
    gh api repos/rakapangestu-ly/sunset-apex-karts/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'

Result: https://rakapangestu-ly.github.io/sunset-apex-karts/
Download link for Chroma: https://github.com/rakapangestu-ly/sunset-apex-karts/archive/refs/heads/main.zip

Auth options for Raka (pick one):
A) On this VM via King: run `gh auth login` device flow — Raka opens
   https://github.com/login/device and types the one-time code King shows.
B) Create the empty public repo `sunset-apex-karts` on github.com himself and
   upload these files via web UI (Add file -> Upload files), then
   Settings -> Pages -> Deploy from branch main / (root).
