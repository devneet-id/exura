# core/

The three packages, cloned by `php cast init` — never copied by hand, never committed (git-ignored):

| Folder | Repository | Pages get |
|---|---|---|
| `exuracss/` | devneet-id/exuracss | `/core/exura.css`, `/core/exura-clip.css` ← `dist/` |
| `exurajs/` | devneet-id/exurajs | `/core/exura.js` ← `dist/` |
| `exuraphp/` | devneet-id/exuraphp | PHP requires `core/exuraphp/dist/exura.php` |

Each clone is on `1.x`; `php cast use --exurajs=<branch>` puts one on another branch, `php cast use` puts them all back, `php cast update` pulls them.
