# Thought Diary

A single-page CBT thought diary you can use on mobile and desktop. Entries are saved on the device and, optionally, synced to a JSON file in a GitHub repository.

## Files

- `index.html`: the whole app (HTML, CSS, JavaScript)
- `data/thoughts.json`: storage file, created as `{"entries": []}`
- `README.md`: this file

## Setup (about 10 minutes)

1. **Create a repository** on GitHub, for example `thought-diary` (keep it private).
2. **Upload** `index.html` and the `data/` folder to the repository root and commit.
3. **Enable GitHub Pages**: Settings → Pages → Deploy from branch → `main` / root.
   Your app will be at `https://<your-username>.github.io/thought-diary/`.
4. **Create a token**: GitHub → Settings → Developer settings → Fine-grained tokens.
   - Repository access: only `thought-diary`
   - Permissions: Contents → Read and write
5. **Connect the app**: open the app → Settings → enter username, repo, branch, path and token → **Save & sync**.

## Using it

- **New entry**: date/time, event, automatic thought, feeling, intensity (0–10), and an optional balanced thought. Supportive prompts update as you type.
- **History**: search, sort newest or oldest first, delete entries.
- **Export**: TXT or PDF from the History tab.
- **Sync**: entries save locally first, then sync to `data/thoughts.json`. Syncing merges with the other device's copy, so nothing is lost.

## Privacy notes

- The GitHub token is stored in the browser's local storage. Use the app only on your own devices.
- Keep the repository private. Anyone with read access to it can read `data/thoughts.json`.
- PDF export loads jsPDF from a CDN; if offline, the Export PDF button falls back to the print dialog.

## Disclaimer

This is a self-help journaling aid based on Cognitive Behavioural Therapy techniques. It is not a substitute for professional care. If you are in crisis, contact local emergency services or a crisis helpline.
