# Content model

This page covers what lives in `content/`, the front matter each kind of page uses, and how page descriptions are derived.

**Source of truth:** `docs/site-system.yaml` (`page_inventory`, `pages_cut`, `content_model`), `content/`, `archetypes/`, `layouts/partials/page-description.html`.

## Sections

| Path | Rendered? | Layout | Notes |
|---|---|---|---|
| `content/_index.md` | ✅ `/` | `layouts/index.html` | Module order is set in `site-system.yaml` → Home. |
| `content/work/` | ✅ | `layouts/work/` | Page bundles, one per project (see below). |
| `content/blog/` | ✅ | `layouts/blog/` | Posts, either single files or bundles with images. Each ends in a CTA block unless it sets `hide_cta_block = true`. |
| `content/services/_index.md` | ✅ | `layouts/services/list.html` | New Site, Site Rescue, and "What it costs". `seo_title` ("Websites for Artists & Bands: Services & Pricing") sets the search title; the visible h1 stays "Services". |
| `content/services/site-rescue/index.md` | ✅ | `layouts/services/single.html` | Services detail page, linked from the Site Rescue box. Front matter: `title`, `description`, `lede`; optional `seo_title` (the `<title>` tag only), `invitation`, `price_note`, `price_from` (feeds Service JSON-LD), `directness`, `closing_title`, `closing_text`, and `proof_count` (how many of the newest rescues, by work `weight`, to show in the proof strip). Each rescue work entry supplies its blurb as `rescue_problem` + `rescue_result` (falls back to `description`). Don't give it a future `date` — Hugo won't publish it. |
| `content/contact/_index.md` | ✅ | `layouts/contact/list.html` | Converter page. One job, minimal form. |
| `content/thanks/` | ✅ (noindex) | `layouts/thanks/list.html` | The Formspree landing page. |
| `content/archive-worksheet/` | ✅ (not in nav) | own `baseof` | Family archive intake. Soft launch, linked only from the family archive post. |
| `content/client-hub/_index.md` | ✅ (not in nav, noindex) | `type = "thanks"` | Where Cloudflare Access sends people it refuses. Deliberately does **not** link to the hub; see its comments. |
| `content/about/`, `features/`, `resources/`, `draft-proposals/` | ❌ | — | `_build` cascade with `render = "never"`. Listed under `pages_cut`. |
| `content/domain-names/` | ❌ | — | `draft = true`. The footer links to the external domain store instead. |

To retire a section, add the same `[cascade._build] render = "never", list = "never"` block to its `_index.md` and move it to `pages_cut` in `site-system.yaml`. Don't leave pages half-public.

## Work entries

Each work entry is a page bundle: `content/work/<slug>/index.md` plus one `screenshot.*` image. `.Resources.GetMatch` picks the screenshot up for the card, the entry page and the social card.

```toml
title = "Verdèzul"
date = 2026-07-24
client_type = "band"          # lowercase, free text, printed verbatim (CSS capitalizes it on card/page, llms.txt doesn't)
site_type = "new"             # new | rescue | open-source → drives the badge and the derived description
live_url = "https://..."      # the hosted site (or demo, for open-source entries)
repo_url = "https://..."      # optional; renders next to live_url
live_label = "..."            # optional; overrides "Visit the live site ↗" / "View the live demo ↗"
designer = "..."              # optional; adds a prose credit under the screenshot
designer_url = "https://..."  # optional; links the designer's name
description = "..."           # strongly recommended; see below
case_study = true             # enables the "Read story" link to the full page
weight = 1                    # ascending sort on /work/; the lowest 3 also feature on the homepage
```

`client_type` vocabulary in use: visual artist, band, photographer, family archive, travel archive, open source theme, open source tool, tutoring / education, other. It is a convention, not a constraint. `site-system.yaml` (`content_model.work_entries`) is the authority on these fields, so update it when they change.

Open-source projects (Ryder, Screenshot-a-Day) use `site_type = "open-source"`. They are badged so they read as contributions to the ecosystem, not as client work.

### Filtering by type

`/work/` and three filter pages share one template, `layouts/work/list.html`:

| URL | Shows | `site_type` |
|---|---|---|
| `/work/` | All work | (none) |
| `/work/new-sites/` | New sites | `new` |
| `/work/rescues/` | Site rescues | `rescue` |
| `/work/open-source/` | Open source | `open-source` |

The filter pages are branch bundles with no children: `content/work/{new-sites,rescues,open-source}/_index.md`, each setting `filter` (the `site_type` to show) and `eyebrow`. Projects stay in `content/work/<slug>/`. Each filter page has its own title, description, canonical and social card, and every filter link is a plain `<a href>` — there is no filter JavaScript. The nav shows computed counts and marks the current page with `aria-current="page"`. The same markup is a scrolling tab rail below `md` and plain text links from `md` up; a three-line script scrolls the current tab into view on narrow screens and is optional.

The templates that list projects use `where site.RegularPages "Section" "work"`, so these child sections are never listed as projects. Adding a fourth `site_type` means a new `_index.md`, a new entry in the `$filters` array in `layouts/work/list.html`, and a card (`npm run build && npm run og`).

### Adding a work entry

1. Create `content/work/<slug>/index.md` with the fields above, and add `screenshot.png` (or `.jpg`/`.webp`) next to it.
2. Write a `description` in the house voice (see [`writing-style.md`](writing-style.md)).
3. Pick a `weight`. Entries 1–3 are on the homepage, so only take one of those slots on purpose.
4. Run `npm run build && npm run og`, then commit the new card in `static/og/work/<slug>.jpg` and `data/og/manifest.json`.
5. Run `npm test`.
6. If it changes the portfolio story, update `page_inventory` → Work in `site-system.yaml`.

## Blog posts

`hugo new blog/<slug>.md` uses `archetypes/blog.md`, which gives you a title, date, `draft = true` and an empty `description`. Use a bundle (`content/blog/<slug>/index.md` plus images) when the post has figures, and the built-in `{{< figure >}}` shortcode with real alt text.

Every post:
- has its own `description`
- ends with a route to Contact (the CTA block is in `layouts/blog/single.html`). A post whose closing paragraph is already a personal invitation to get in touch can set `hide_cta_block = true` so the generic "Ready to Talk?" strip doesn't follow it. The rescue and invisible-website posts do. That paragraph then has to carry the link to `/contact/` itself.
- gets an entry in `site-system.yaml` → `page_inventory` → Blog notes, explaining why it exists
- gets its social card committed

The homepage "Studio notes" callout (`layouts/partials/modules/latest-post.html`) automatically shows the newest post.

## FAQs

Any page can carry a FAQ. Add `[[faq]]` tables at the end of its front matter:

```toml
[[faq]]
q = "Can you rescue a site that's already offline?"
a = "Often, yes, though not always. …"   # markdown allowed
featured = true                           # shown open on the page; omit to fold into an accordion
```

`layouts/partials/modules/faq.html` renders them (featured questions open, the rest as `<details>` accordions under a "Common questions" heading; `faq_title` in front matter overrides it), and `layouts/partials/head/json-ld.html` emits a matching `FAQPage` block from the same list, so the visible text and the schema can't drift. It's already called from `services/single.html`, `blog/single.html` and `work/single.html`; a page with no `faq` renders nothing. Keep it to 3–4 featured questions and answers of a few sentences, in the first-person voice from [`writing-style.md`](writing-style.md). Only write answers that are true of how the studio actually works. Google no longer shows FAQ rich results for most sites, so the visible answers matter more than the schema.

## Page descriptions

`layouts/partials/page-description.html` returns one string, which is used for `meta description`, `og:description`, `twitter:description` and the social card. In order of preference:

1. front matter `description`, passed through untouched with no truncation
2. the page `.Summary`, plainified and trimmed to 160 characters
3. for a work entry with no body, a line built from its front matter, e.g. "A site rescue for X, rebuilt and migrated by Arts-Link — live at x.com."
4. `.Site.Params.description`

`tests/smoke.test.js` **fails if any two indexable pages share a description**. Write a `description` whenever the derived one is weak.

## Keeping a page out of search

Utility pages — the two thank-you screens (`content/thanks/`, `content/archive-worksheet/thanks/`) and the client-hub signpost — set both of these in front matter:

```toml
noindex = true
[sitemap]
  disable = true
```

`noindex` makes the page shell (`layouts/_default/baseof.html`, and the worksheet's own `layouts/archive-worksheet/baseof.html`) emit `<meta name="robots" content="noindex">` and drop the canonical; `sitemap.disable` keeps it out of `sitemap.xml`. Set both, always: a smoke test fails if a page in the sitemap is noindex. Don't use this on a page you want found.
