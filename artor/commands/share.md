---
description: Create, list, edit, extend, or turn off an anonymous public link to an Artor version, or give the prototype a readable custom URL - no other org access, but the prototype itself is fully interactive, with optional guest commenting.
---

`artor share` mints **anonymous** links — anyone with the URL sees the prototype with
no Artor login (a custom URL, below, is for the organization unless you open it to anyone). This is the **only** way org content leaves the closed garden, so confirm intent
before creating one, and never expose a version the user didn't mean to make public.

Public links are **view-only in terms of org access**: no source pull, no remix, nothing else in
the org, and server-only secrets never load for a public visitor. The **prototype itself**, though,
is fully interactive for anyone holding the link - its forms, API routes, and server actions run
normally for a visitor, exactly as they do for a signed-in member. **Guest commenting** (below) is
a separate, optional toggle: it only controls whether an accountless visitor can post through
Artor's own review-comment widget, not whether the prototype's own routes accept writes (those
always do, regardless of this setting). Treat a shared link as a demo, not a place for real
credentials or destructive actions - a shared prototype's own cross-site request protections can't
be relied on inside a shared preview.

## Create a link

The version must already be **published** (`artor share` does not build or ship anything — run
`/artor:publish` first if needed).

**Ask whether they want comments.** If the user hasn't said either way, ask ONE short question
before minting: who should be able to comment, nobody, only the team, or also visitors without an Artor
account (and then anonymous, with a name, or with a name and email)? Then pass the answer explicitly:

```bash
# Follows the newest publish (default mode):
artor share add [--days <n>|none] [--warn] [--comments off|members|anyone|name|name-email]

# Pinned to ONE fixed version (its bytes never change):
artor share add --mode pinned --deployment <id> [--days <n>|none] [--comments off|members|anyone|name|name-email]

# With a link password (see "Link passwords" below - pipe it, never put it in argv):
printf '%s' "$PW" | artor share add --password-stdin

# With the review widget hidden for everyone who opens the link, guests included:
artor share add --hide-widget
```

- `off`: nobody comments through the link; `members`: signed-in org members only; `anyone`: visitors too,
  as "Anonymous guest"; `name` asks a visitor for a name; `name-email` for a name and an email. The
  prototype's own routes accept writes either way. A CLI before 0.33.0 takes
  `off|anonymous|name|name-email` instead, for visitors only: run `artor update`.
- **The URL is a per-share subdomain**, e.g. `https://s-a1b2c3d4e5f6g7h8i9.preview.artor.app`
  (`s-` plus 18 lowercase alphanumeric characters), serving the shared version directly at its
  root. It's stable for the life of the share: safe to copy from the address bar and refresh-safe.
  An older link (`https://share.preview.artor.app/{token}`) still works — it auto-redirects to
  the new subdomain, no reshare needed.
- Without `--comments`, a non-interactive run (any agent-driven run) silently keeps the org's
  admin-set default, fine when the user says "just use the default", wrong when they had a
  preference you never asked about. On an interactive terminal the CLI itself asks with a picker.
- `share add` prints the comments mode the link ended up with; report it back alongside
  the URL. On an older server that predates guest commenting, the CLI prints a notice that the
  link is view-only - relay that honestly, but don't let it imply the prototype won't work: it
  means no org access beyond the prototype and no guest-comment feature on this link, not that
  the prototype's own forms, API routes, or server actions are disabled (they run normally for
  any visitor, on any server version).
- **Guest comments are contained**: a commenting guest writes through the review widget only,
  own-threads-only visibility, self-asserted identity, nothing else in the org. Guest threads
  show up in `artor comments` marked `guest <alias>`; filter with `--guests-only` / `--no-guests`.
- **A live link is recopyable.** The full URL prints at `share add` **and** is re-displayed by
  `artor share list` while the link is live — so a lost link isn't gone, just run `share list`. A
  **disabled** (turned-off) link shows `(off - reshare to copy)` (CLI 0.22.0 and older print an
  em-dash variant, `(off — reshare to copy)` - match either); an **expired** or **legacy**
  (pre-encryption) row shows `(reshare to copy)` — those have no recoverable URL, so re-add for a
  fresh one.
- **`--hide-widget`** creates the link with Artor's in-page review widget hidden for everyone who
  opens it, guests included (a valueless boolean flag; `--hide-widget=true` is refused, not
  silently dropped). Default is shown. Use it when the user wants a clean demo link with no review
  widget - it doesn't change the prototype itself, and nobody gets the in-page review widget
  through that link. It
  matches the dashboard Edit dialog's "Show the review widget" switch, off, and can be changed
  later from that dialog. Against an older server that ignores the field, `share add` prints "This
  server doesn't support hiding the review widget at create time - everyone will still see it.
  Change it from the dashboard, or update the server." and still exits 0.
- **`--days <n>|none`** sets how long it lasts. A shorter limit of the organization or the server always wins over a
  number. With artor-cli **0.37.0+**, `share add` without `--days` makes a link that **never expires**, or one
  that lasts as long as the limit where there is one; older CLIs, and a server without links that never
  expire, mean 7 days. So pass `--days` whenever the user named a time, and report the expiry that the CLI
  prints. `--days none` asks for no end date: where a link needs one it is refused with exit 1. Tell the
  user and ask for a number; never put in a date yourself. `share extend` without `--days` asks for 7 days
  from now, so on a link that never expires it **adds** an end date. `share list` says `never expires`, and
  `expiresAt` is `null` in `--json`. `--warn` emails the sharer ~24h before expiry.

## Custom URL

A prototype can have one **custom URL** that people can read, such as `checkout.acme.artor.cloud`, next
to its other links (artor-cli **0.38.0+**, every plan, where the server has them). It always opens the
latest version. Run these in the prototype's folder.

- **Who may open it is the user's choice.** By default only people in the organization can, after signing
  in. Pass `--audience anyone` **only** when the user said that people outside may open it. A custom URL is
  easy to guess, so suggest a password for a prototype that isn't meant for everyone. A password and guest
  comments (`anyone`, `name`, `name-email`) need `--audience anyone`.
- **Turn it on:** `artor share add --custom-url <name> [--audience org|anyone]`, with the other options of
  `share add` except `--mode pinned` and `--deployment`. Ask for the name if the user gave none; the
  prototype's name is a good suggestion. A name has 3 to 50 lowercase letters, digits or single hyphens. If
  it's already on, or the name is taken or not allowed, it exits 1 and nothing changes; offer the user the
  free names it prints, never pick one yourself.
- **Hand out the right address.** The first time, the custom URL can take a few minutes: the CLI then prints
  `<address> will be ready in a few minutes.` and the link's own address, which opens for the same people at
  once. Give the user that one until the custom URL is ready. In `share list --json` that is `custom.url`
  while `custom.state` is `ready`, else `url`.
- **Change the name:** `artor share set <share> --custom-url <name>`. The old one keeps opening the prototype.
  Pass the **full link id**: a partial one is refused unattended.
- **Change who may open it:** `artor share set <share> --audience org|anyone`. `org` removes the password and
  guest comments, so say so before you run it. `anyone` opens it to people outside: only when asked.
- **Share one version at its own address:** `artor share set <share> --add-version <n>` gives version `n` an
  address such as `checkout--v2.acme.artor.cloud` that keeps opening that version. `--remove-version <n>`
  stops it. One version per command, with no other change.
- **Turn it off** with `artor share off <share>`. This one can come back: `share add --custom-url` turns it on
  again, and the prototype keeps its names, but no other setting and no shared versions.
- **`artor share release <name>`** gives a name up, so that any prototype of the organization can take it: an
  old one at any time, the current one only while the custom URL is off. Without a terminal it does **not**
  ask, so run it only when the user named that name. Links people saved with it then open whichever
  prototype takes it next.
- **`share list`** shows a live custom URL first, marked `custom URL`, with its old names, and each shared version
  in a row under it. Live links also show `audience: org` or `audience: anyone`. `--json` has `isCustomUrl`,
  `audience`, `custom`, `versions` and `oldNames`.
- A server without custom URLs says so and exits 1, and nothing in the command is applied.

## Manage links

```bash
artor share list [--json]             # this project's links (run in the linked dir)
artor share set <share> [--comments off|members|anyone|name|name-email]
artor share set <share> --remove-password          # take the password off
printf '%s' "$PW" | artor share set <share> --password-stdin   # set or change it
artor share extend <share> [--days <n>|none]
artor share off <share>
```

- **`<share>` is a link id from `share list`, or a unique 4+ character prefix of one.** A prefix
  resolves against the **linked** project's links (so run it inside the project); a full id works
  from anywhere. Anything shorter, or an ambiguous prefix, is refused with the candidates listed,
  never acted on. Because `off` is irreversible, a **prefix** there is confirmed with the resolved
  id named, and is **refused on an unattended run**: from an agent-driven run pass the **full id**.

- **`share list` line format** (human output, tab-separated):
  `<shareId>` `<mode>` `<state>` `<views>` `<url or hint>` and, on a **live** link only,
  a trailing `comments: off|members|anyone|name|name-email` (`off (review widget hidden)` while the widget is
  hidden). `<state>` is `off` for a turned-off link, else `expires in N days`, `never expires` or `expired`;
  `<views>` is `N view` / `N views`. The suffix is **absent** on a dead (turned-off or expired) link, whose mode
  is inert, and on an older server that doesn't send the field at all. A live custom URL has more, see
  "Custom URL" above. Prefer `--json` when you need to parse this; it carries `comments` as the raw enum
  (`name_email`). A CLI before 0.33.0 prints `guests: <mode>`, for visitors only.
- **Password state also shows on a live line**, after the comments suffix: `password` when the link
  asks for one, or `needs a password` when the organization requires a password and this link has
  none (so it currently opens for nobody). Neither appears on a dead link. In `--json` they are
  `passwordProtected` and `blockedByPolicy`; an older server omits both.
- **`set` changes a LIVE link's comments mode, its password, or both** in one call: same
  URL, same expiry, and the CLI prints what the link ended up with. Password flags go **after** the
  share id. Always pass
  a flag from an agent-driven run - a `set` carrying **no** flag at all fails loud unattended
  ("--comments is required when not running interactively") instead of quietly no-opping; on an
  interactive terminal that flag-less form asks with a picker instead (Esc cancels, printing
  "Cancelled - no changes.", and there is no "Org default" row because the link already has a
  value). A password-only `set` is a complete command: it never opens the comments picker. A dead
  (turned-off or expired) link answers "No such live link (it may have been turned off or
  expired)" - reshare for a fresh link. The caller must be the link's **creator or an org admin**,
  and the project's Space must be writable to them (a read-only Space viewer gets "this project's
  space is read-only for you"; the fix is joining the space, or org-admin break-glass). `set`
  needs the current `artor` CLI - if it comes back as an unknown command, run `artor update`.
- `extend` only changes a **live** link; without `--days` it asks for 7 days from now.
- From CLI 0.38.0 an unknown option or an extra word is refused with exit 1 and nothing changed; `share set`
  has no `--days`.
- `off` kills a link **permanently** — say **"turned off"**, never "revoked". A turned-off or
  expired link is **dead**; to share again, create a new link (fresh token). `extend` cannot
  resurrect a dead link. Only a custom URL can be turned on again with the same address.

## Link passwords

A link can ask for a **password** before it serves anything: available on **every plan**, off by
default, and it changes nothing about a link that has none. Needs artor-cli **0.26.0+** - an older
CLI rejects the flags as unknown, so run `artor update` and retry.

- **The password is never a flag value.** `--password` prompts for it on a terminal (hidden, typed
  twice) and takes **no** value: `--password=hunter2`, `--password hunter2` and
  `--password -hunter2` are all refused rather than silently creating an unprotected link. That
  keeps it out of shell history and `ps`.
- **From an agent-driven (unattended) run, always use `--password-stdin`** and pipe the value:
  `printf '%s' "$PW" | artor share add --password-stdin`. It takes no value either, reads stdin,
  strips exactly one trailing newline, and refuses a terminal ("--password-stdin expects the
  password on stdin (nothing is piped). Use --password to be prompted instead."), a non-UTF-8
  read, or an over-long one.
- **Ask the user for the password.** If they want you to generate one, generate a strong random
  value, show it to them **once**, and say plainly that it cannot be recovered later - Artor keeps
  only a hash and re-displays it nowhere, so a lost password means setting a new one. Never repeat
  a password back beyond what the user already wrote, never put it in argv, and never write it to
  a file in the project.
- **Rules:** 8 to 128 characters, no control characters, never trimmed (a space counts). A
  rejection prints a plain line, e.g. `Password must be at least 8 characters.`, and sends nothing.
- **Organization requirement.** If the organization requires a password on public links, an
  unattended `share add` without one is refused (403, `share_password_required`): "This
  organization requires a password on public links. Re-run with --password (or --password-stdin in
  scripts)." Get a password from the user and retry with `--password-stdin`. An interactive
  terminal is asked in place instead and the link is created without a re-run. While the
  requirement is on, `--remove-password` is refused: "This organization requires a password on
  public links, so it can't be removed."
- **Report back exactly.** `share add` prints "Password: on. Share it separately from the link; it
  can't be shown again." - so deliver the URL and the password through different channels.
  `share set` prints `password saved` or `password removed`.
- **Older server:** the CLI reports that the password was **not** applied and exits 1. On `add`
  the link exists **without** a password ("Run `artor share off <id>` to turn it off, or update
  the server.") - do not hand that URL out. On `set`, a `--comments` change sent in the same call
  is reported separately, because that half did land.
- **Visitor side:** the same URL shows a password page; the right password unlocks it for that
  browser session, up to 24h. Changing or removing the password re-locks every browser that had
  unlocked it. Org members who can already see the prototype's Space are never asked.

Report the link/token exactly as the CLI returns it; never invent one.
