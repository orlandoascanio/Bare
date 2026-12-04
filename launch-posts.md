# Bare launch posts

Links used everywhere:
- Page: https://www.orlandoascanio.com/products/bare
- GitHub: https://github.com/orlandoascanio/Bare

Which platform gets which angle:
- **X** = the story + a short demo. Casual, funny, quick. A separate thread for devs with the technical bits.
- **LinkedIn** = the story first, then one or two technical decisions. It's mid-technical: recruiters and engineers both read it, so show how you think.
- **dev.to** = the deepest technical post: code, the tradeoffs, the rename edge case. (Your note "How Bare hides Mac Desktop icons with file flags" is already 80% of this.)
- **Reddit / Hacker News** = plain and short, no marketing words. These communities punish hype.

Attach a 5–10s screen recording to X, LinkedIn and Reddit: a messy Desktop → click the eye → clean → click again → everything back. That clip will do more than any sentence here.

---

## 1. X (main post)

Put the link in the first reply, not in the post. X shows posts with outside links to fewer people.

**Post:**

> I wanted to hide the icons on my Mac Desktop. That's it. That's the whole job.
>
> I tried 3 apps. All 3 wanted money before hiding a single folder lol
>
> So I built Bare. A small, boring menu bar app that does one thing: click the eye, Desktop is clean. Click again, everything's back.
>
> Free and open source.
>
> [video]

**Reply 1:**

> Download (notarized, macOS 13+): https://www.orlandoascanio.com/products/bare
> Source: https://github.com/orlandoascanio/Bare

**Reply 2 (optional):**

> The part I actually use every day: hide only the screenshots and keep the project folders visible.
>
> Right-click the eye → Choose Types → Only Screenshots & Recordings.

### Short alternatives (for reposts later in the week)

> On Windows, hiding Desktop icons is right-click → View → uncheck. On a Mac people charge you for it.
>
> I made a free one. It's called Bare.

> 40 screenshots on my Desktop and a screen share in 2 minutes. This is why I built Bare.

> Bare does one thing. On purpose. Hide your Mac Desktop icons in one click, free and open source.

---

## 2. X (technical thread, post 2–3 days after the main one)

> **1/** How do you hide Mac Desktop icons without moving, renaming or deleting a single file?
>
> You flip one bit. Here's how Bare works 🧵

> **2/** macOS has a filesystem flag called UF_HIDDEN, the same one `chflags hidden` sets. Finder stops drawing the file right away. No Finder restart needed.

> **3/** Bare reads the current flags, changes only the hidden bit, and writes them back:
>
> ```
> flags |= UInt32(UF_HIDDEN)
> lchflags(path, flags)
> ```
>
> The other flags stay as they were. And `lchflags` (not `chflags`) means a symlink gets hidden while the file it points to is left alone.

> **4/** The tricky part is "show again." If you had already hidden some files yourself, a naive "unhide all" would expose them.
>
> So Bare saves the names of the items *it* hid, and only un-hides those.

> **5/** Known edge case: if you rename a file while it's hidden, it leaves that saved list. I wrote it down in the docs instead of pretending it doesn't happen.

> **6/** New screenshots hide as soon as they land: a DispatchSource watches ~/Desktop, with a 0.4s debounce so a burst of events triggers one rescan.
>
> The global shortcut uses Carbon's RegisterEventHotKey, so no Accessibility permission.

> **7/** Free, MIT, notarized.
>
> Full write-up: https://www.orlandoascanio.com/notes/how-bare-hides-desktop-icons-macos
> Code: https://github.com/orlandoascanio/Bare

---

## 3. LinkedIn

No links in the post body (LinkedIn shows those posts to fewer people). Put both links in the first comment and say "links in the comments."

> I wanted to hide the icons on my Mac Desktop before screen shares. A small thing.
>
> I tried three apps for it. All three wanted me to pay before they hid a single folder. Windows does this with a right-click.
>
> So I built Bare, a small menu bar app that does one job: click the eye and your Desktop is clean, click again and everything is back where it was.
>
> It's a boring app on purpose. But a few decisions in it were more interesting than I expected:
>
> → **It never touches your files.** Bare doesn't move them to a hidden folder. It sets the UF_HIDDEN flag that macOS already has (the same one `chflags hidden` uses). Finder stops drawing the file right away, and it still opens from Spotlight and every app.
>
> → **"Show" has to be honest.** If you'd already hidden some files yourself, a simple "unhide everything" would expose them. Bare remembers exactly which items it hid and only brings those back.
>
> → **I documented the limitation.** Since Bare tracks items by name, renaming a file while it's hidden takes it off that list. I wrote that down publicly instead of hiding it.
>
> → **No extra permissions.** The global shortcut uses an old macOS API that doesn't need Accessibility access. The app has no network access, no analytics and no account.
>
> It also sorts your Desktop by type, so you can hide last week's 40 screenshots and keep your project folders visible.
>
> It's free, open source (MIT) and notarized by Apple. Links in the comments 👇
>
> #macOS #Swift #OpenSource #BuildInPublic

**First comment:**

> Download: https://www.orlandoascanio.com/products/bare
> Source code: https://github.com/orlandoascanio/Bare
> How it works (technical write-up): https://www.orlandoascanio.com/notes/how-bare-hides-desktop-icons-macos

---

## 4. dev.to

dev.to lets you set a **canonical URL**. Point it to your note so Google credits your site, not dev.to:
`canonical_url: https://www.orlandoascanio.com/notes/how-bare-hides-desktop-icons-macos`

Tags: `macos`, `swift`, `opensource`, `showdev`

**Title options (pick one):**
1. I built a free Mac app that hides Desktop icons by flipping one bit
2. Hiding Mac Desktop icons without moving a single file
3. The paid Mac apps disappointed me, so I built a boring one
4. How UF_HIDDEN, lchflags and a Set<String> became a menu bar app
5. Building Bare: a one-job macOS menu bar app in Swift

My pick: **#1**. It has the story and the technical hook in one line.

**Body:**

~~~markdown
---
title: I built a free Mac app that hides Desktop icons by flipping one bit
published: false
tags: macos, swift, opensource, showdev
canonical_url: https://www.orlandoascanio.com/notes/how-bare-hides-desktop-icons-macos
---

I wanted to hide the icons on my Mac Desktop. That was the whole requirement.

I tried three apps. All three wanted money before hiding a single folder, and
none of them let me hide *only* the screenshots while keeping my project folders
visible. On Windows this is right-click → View → uncheck "Show desktop icons."

So I built **Bare**: a small menu bar app with one job. Click the eye, the
Desktop is clean. Click again, everything is back.

👉 [Download](https://www.orlandoascanio.com/products/bare) · [Source on GitHub](https://github.com/orlandoascanio/Bare)

Here's how it works, including the part I haven't solved.

## Don't move the files. Flip a bit.

The obvious approach is moving Desktop items into a hidden folder. I didn't
want that: moving files breaks recent-file lists and app references, and if
the app crashes halfway, your stuff is somewhere you don't expect.

macOS already has a "hidden" flag on the filesystem: `UF_HIDDEN`, the same
one `chflags hidden` sets. Finder respects it right away, with no restart.

```swift
var st = stat()
guard lstat(path, &st) == 0 else { return false }
var flags = st.st_flags
if hidden {
    flags |= UInt32(UF_HIDDEN)
} else {
    flags &= ~UInt32(UF_HIDDEN)
}
return lchflags(path, flags) == 0
```

Two details matter here:

- **Read, modify, write.** Only the hidden bit changes, so any other flags on
  the file stay as they were.
- **`lstat` + `lchflags`, not `stat` + `chflags`.** If a Desktop item is a
  symlink, Bare hides the link itself and never touches the file it points to.

The hidden flag doesn't protect or encrypt anything. It's only about what
Finder draws. That's exactly the scope I wanted.

## "Show" has to only undo what Bare did

If you'd already hidden some files yourself, a simple "unhide everything"
would reveal them. So Bare keeps a set of the names it hid:

```swift
let ours = tracked.contains(item.name)
if item.isHidden && !ours { continue }
```

A hidden item that isn't in the set was hidden by someone else, so Bare skips it.

### The edge case I haven't solved

Tracking by name means that if you **rename a file while it's hidden**, it
leaves the set, and "Show" won't bring it back. You can still find it in
Finder with ⌘⇧. and unhide it. I'd rather write this down than pretend it
doesn't happen. If you have a better idea, I'd like to hear it.

## Sorting the Desktop by type

The feature I use most is "hide only screenshots." The classifier checks
aliases/symlinks, apps, folders, then screen captures, then everything else.

For screenshots it looks for the `com.apple.metadata:kMDItemIsScreenCapture`
extended attribute, then falls back to filename prefixes like `Screenshot`,
`Screen Shot` and `Screen Recording`.

## New screenshots hide as they land

A `DispatchSource` file-system object watches `~/Desktop`. Saving a file can
fire several events, so the rescan is debounced by 0.4 seconds. A new
screenshot might show for a moment before it disappears. That's the tradeoff.

## A global shortcut without Accessibility permission

Most global-hotkey code asks for Accessibility access. Carbon's
`RegisterEventHotKey` doesn't need it, and it's still the simplest way to do
one global shortcut on macOS. The default is ⌃⌥⌘H and you can record your own.

## Disk icons are a different thing

Drives and servers on the Desktop aren't files, so the flag doesn't work for
them. For those, Bare flips Finder's own `ShowHardDrivesOnDesktop`-style
preferences, saves your original values, and relaunches Finder.

## What it doesn't do

No network access, no analytics, no account, no Dock icon. It manages Desktop
visibility and nothing else. That's on purpose.

It's MIT-licensed and notarized. If you have a cleaner answer to the rename
problem, I'd love an issue or a PR:
[github.com/orlandoascanio/Bare](https://github.com/orlandoascanio/Bare)
~~~

---

## 5. Reddit: r/macapps

r/macapps allows developer self-promo if you say you made it. Check the subreddit rules for the flair (usually "Free" or "Self-Promotion").

**Title:**
> [Free/Open Source] Bare: hide your Desktop icons from the menu bar, or just the screenshots

**Body:**

> Hey, I'm the dev. I wanted to hide my Desktop icons before screen shares, and the apps I tried were paid and couldn't hide *only* screenshots. So I made a small one.
>
> - Click the menu bar eye to hide/show
> - Choose types: folders, screenshots, photos, docs, DMGs, apps…
> - New screenshots auto-hide while hiding is on
> - Custom global shortcut
> - Uses macOS's own hidden flag, so files are never moved or deleted
> - No network, no analytics. MIT, notarized, macOS 13+
>
> Page: https://www.orlandoascanio.com/products/bare
> Source: https://github.com/orlandoascanio/Bare
>
> Feedback welcome, especially bugs with iCloud Desktop or multiple displays.

---

## 6. Hacker News: Show HN

HN likes plain titles and dislikes marketing. Post it from the GitHub link, then add a comment yourself right away.

**Title:**
> Show HN: Bare – Hide macOS Desktop icons by setting UF_HIDDEN

**URL:** https://github.com/orlandoascanio/Bare

**Your first comment:**

> I wanted to hide my Desktop icons before screen shares. The apps I found were paid and couldn't hide only screenshots, so I wrote a small menu bar app.
>
> It sets UF_HIDDEN with lchflags (read-modify-write, so other flags stay; symlinks are hidden without following them), and keeps a set of the names it hid, so "show" doesn't expose files you'd hidden yourself. The known gap: renaming a file while it's hidden takes it off that set. I wrote up the details here: https://www.orlandoascanio.com/notes/how-bare-hides-desktop-icons-macos
>
> Happy to hear better ideas for tracking items across renames.

---

## Posting order (suggested)

| Day | Where | What |
|---|---|---|
| 1 | X + LinkedIn | Story post with the video |
| 1 | r/macapps | Self-promo post |
| 2 | dev.to | Technical article (canonical → your note) |
| 3 | Hacker News | Show HN, a weekday around 8–10am US Eastern |
| 3–4 | X | Technical thread, linking the dev.to / note |
| Later | X | Reuse the short alternatives as you get replies and stars |

Reply to every comment in the first 2 hours. That matters more than the exact wording on all of these platforms.
