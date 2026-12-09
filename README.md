# intake-form

Static **Auto Accident Intake** (`form.html`) for GitHub Pages.

- **Live (share this link):** https://manumasferral-ops.github.io/intake-form/form.html  
- **Local:** clone this repo (e.g. `~/intake-form-work`)

## Share with coworkers

Send them **one link** — no install, no login:

**https://manumasferral-ops.github.io/intake-form/form.html**

They can open it in Chrome, Safari, or Edge on any computer. Works offline after the first load (except address verify and auto-translate).

### Quick start for staff

1. **Bookmark** the link above.
2. **Law firm** — type your firm name once; it is remembered in that browser.
3. **Paste lead** — expand “Paste lead”, paste CRM text, click **Apply to form**.
4. **Save draft** — click **Save draft** (or `⌘S` / `Ctrl+S`). Drafts stay in **that browser only**.
5. **Export PDF** — when the intake is done, click **Export PDF**.
6. **MAN sheet** — click **MAN sheet**, enter clinic (column J), copy the sentence or A–M columns.

### Moving drafts between computers

Drafts are stored in the browser (`localStorage`), not on a server.

- **Backup:** Draft bar → **Export** → saves a `.json` file.
- **Restore:** Draft bar → **Import** → choose the `.json` file.

To hand off a case to a teammate, export your draft and send them the file; they import it on their machine.

### After you update the form

Push to `main` so coworkers get the newest version on the live link:

```bash
git push origin main
```

Hard-refresh the page (`Shift+Reload`) after GitHub Pages deploys (~1–2 min).


| File | Use |
|------|-----|
| [`.cursor/INTAKE-IMPROVEMENTS.md`](.cursor/INTAKE-IMPROVEMENTS.md) | Rules, Friday prompt, GPS/address notes |
| [`.cursor/agents/intake-form.md`](.cursor/agents/intake-form.md) | Cursor agent definition for this project |
| [`.github/workflows/weekly-intake-review.yml`](.github/workflows/weekly-intake-review.yml) | Friday GitHub issue reminder (enable Actions on `main`) |

Paste the **Friday prompt** from `INTAKE-IMPROVEMENTS.md` into Cursor or Claude Code when improving the form.

## Publish changes

```bash
git add form.html .cursor/
git commit -m "Your message"
git push origin main
```

Then hard-refresh the live URL after Pages deploys.
