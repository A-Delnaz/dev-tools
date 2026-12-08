# Standard for every project of A-Delnaz (instructions for Claude)

Read this when a new project starts, or when an existing project is moved to this standard.

## 1. Where the code lives

- Write the code directly to the project's private GitHub repository (github.com/A-Delnaz/<Project>).
- The user does not copy code by hand. On his PC he only uses dev.cmd.
- If the project uses a work branch, write to it (for example `dev`) and let the user publish with dev.cmd.

## 2. Files every project gets

| File | What |
|---|---|
| `dev.cmd` | Copy it unchanged from this repository. Never write a project-specific dev.cmd or dev.ps1. |
| `dev.json` | Project settings for the tool (see README.md and dev.example.json). |
| `.gitignore` | At least: `.env`, `venv/`, `.venv/`, `__pycache__/`, `*.pyc`, `db.sqlite3`, `media/`, `.local/`, `bin/`, `obj/` (what fits the type). |
| `.gitattributes` | `*.cmd`, `*.bat`, `*.ps1` with `eol=crlf`. |
| `.env.example` | Every setting with an empty or example value. Real values only in `.env`. |
| `VERSION` + `CHANGELOG.md` | Version number (MAJOR.MINOR.PATCH) and the change list in Persian, newest first. |
| `CLAUDE.md` | Rules of the project for later chats (Persian answers, versioning, how to publish). |

## 3. dev.json rules

- `port`: a port that no other project of the user has. Known ports:
  Network-Status 8000 (repository renamed from CCTV-Status), Shadow-GameNet 8001, Rokhdad 8002, ShadowGN-WebSite 8003, Domainator 5069, Gozar 8004.
  New projects: 8005 and up (and add them to this list).
- `setup_commands` must be safe to run again; `seed_commands` only create default data.
- Extra project scripts (build, release) go into `tools`, not into a new launcher.

## 4. Django projects

- `SESSION_COOKIE_NAME` and `CSRF_COOKIE_NAME` with the project's own prefix, so several sites
  can run on one PC without logging each other out.
- Read `APP_DEV=1` (set by dev.cmd) if the project needs a different database on the developer PC.
- Every model change has a migration.

## 5. Working with the user

- Answers in Persian, short sentences, few English words (in parentheses), code in separate blocks.
- He is not a programmer: give complete files and say exactly what to replace.
- Messages printed by terminal scripts (PowerShell, bash) are in English.
- Changes to the dev tool itself are made only in this repository (dev-tools), then pushed.

## 6. Updates for installed servers

Read docs/UPDATES-AND-LICENSES.md in this repository first. It has every decision about
updates (.adup packages, release repositories, mirror) and licences (.adlic files,
installation code, modules, trial), the file formats, and the status of each part.
Until a part is marked done there, keep the project's current update method.
A new licensed product also gets a line in mirror/products.json (its public releases repository).

Every licensed product must be obfuscated or compiled before release (decision 16 in
docs/UPDATES-AND-LICENSES.md): Nuitka for Python, Obfuscar for .NET (rename only private members and
the licensing namespace, keep the public API and the Razor/Data/model namespaces, turn on string
hiding). This is hardening only — the real enforcement is always the server-side licence check.

## 7. Licensing a program = License-Manager (the owner's rule)

Whenever the owner talks about licensing a program (in any project or chat), he means his own tool
**License-Manager** (repository A-Delnaz/License-Manager), unless he explicitly says otherwise:

- Keys, the product entry, licences and renewals are made in License-Manager — never with dev.cmd, never by hand,
  never with another licensing library or service.
- To add licensing to a product: in License-Manager open the product and press "بسته اتصال" (connection kit);
  the zip's `LICENSE-INTEGRATION.md` is the specification to follow exactly. If the owner has not given the kit yet, ask for it.
- License-Manager finds products by `update-keys.json` in the repository root (field `product`). Never change the
  `product` id of a product that already has licences: issued licences contain it and stop opening. If a rename is
  truly needed, tell the owner first that every customer needs a new licence.
