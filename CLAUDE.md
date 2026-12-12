# CLAUDE.md - bidafa-website

The public website for BiDaFa Ltd, at `bidafaapp.com`. Separate repo on purpose: it is
public, it is deployed, and it must never be able to reach into `exam-factory` or
`exam-app`.

## Iron rules (never break)

1. **No fabricated claims.** Never state a download count, a user count, a testimonial, a
   rating, an award, a partner, or a shipped product that does not exist and cannot be
   evidenced. This is the factory's cardinal sin rule applied to public marketing copy,
   where it matters most, because here a false claim is visible to Apple, to customers and
   to a regulator rather than only to us. If a number cannot be sourced, it does not go on
   the page.
2. **No em-dashes (U+2014)** in any file, deliverable or internal. Use commas, colons or
   hyphens. This is ENFORCED, not merely documented: `build.py` scans both the sources and
   the rendered output and fails the build. Do not weaken the check to make a build pass.
   Note that a comment or detector that quotes the banned character reintroduces it, which
   is why `build.py` refers to it by codepoint.
3. **No prose in templates.** Every sentence lives in `data/site.json`. A template may
   contain structure, never copy. This is what makes the future per-exam pages a data
   problem rather than a rewrite.
4. **BiDaFa Ltd does not claim the RiverMap apps.** The exam apps authored in
   `exam-factory` ship under a different developer account and a different brand. The site
   names an app only when its App Store **seller** is BiDaFa Ltd, checked against Apple's
   public lookup (`https://itunes.apple.com/lookup?id=<id>`, field `sellerName`) before the
   name goes on the page, with the check recorded in that app's `_source` in `home.apps`.
   The first, Part 107 Drone Test, passed that check on 2026-12-08 (seller BiDaFa Ltd,
   released 2026-12-01). Apps still in development stay unnamed, undated and unpromised.
   Do not "improve" the copy by borrowing that catalogue's credibility.
5. **The legal footer is a legal requirement, not decoration.** A UK limited company must
   disclose its registered name, company number, place of registration and registered
   office. Those values come from the Companies House public register and must match it
   exactly. Re-verify against the register before changing any of them.
6. **Nothing builds on GitHub's side.** `docs/` holds pre-built output and is committed.
   GitHub Pages serves those files directly. Do not introduce a build action or a Jekyll
   dependency: a toolchain failure on the author's machine must never be able to take the
   live site down.

## The two pages the app stores require

`/privacy/` and `/support/` are not marketing pages. Apple requires a link to a privacy
policy and to a support page on every App Store listing, so a broken or missing one is a
submission blocker, and Google Play asks for the same. They are therefore load bearing in
the same way the legal footer is.

Three things about them are decisions, not accidents:

1. **They describe the apps as they really behave, checked against an app's source.** Until
   2026-12-08 each carried a status note saying no BiDaFa app had been released; those
   notes came out in the change that put Part 107 Drone Test on the home page. The same
   change checked every app claim on both pages against that app's source and corrected two
   that were wrong: the restore button is labelled "Restore a previous purchase" (in
   Settings and on the Unlock everything screen), and the app shows NO question id, so a
   wrong-question report asks for the question's wording and its Source line instead.
   **When an app's on-screen words change, the support steps that quote them change too.**
   The privacy policy's `effective_on` did not move with the note's removal, because no
   term changed; the reason is recorded in the privacy block's `_comment`.
2. **The support page publishes no target reply time.** Bijan chose this on 2026-09-09,
   having been offered 5, 2 and 1 working day: a stated deadline he cannot always keep
   would be exactly the unevidenceable claim iron rule 1 exists to stop. Do not add one
   back without asking him.
3. **The registered details on the privacy page are rendered from the `company` block**,
   never retyped as prose, so they cannot drift away from the Companies House record that
   iron rule 5 pins them to.

Both pages render from `templates/document.html`, which carries structure only: hero,
sections of paragraphs, ordered steps, bullet points, and a definition list built from the
`company` block. A further policy page is an entry in `data/pages.json` plus a block in
`data/site.json`, with no new template.

## A date a page states about itself is gated

`build.py` checks every `effective_on` and `checked_on` in a page's data: it must be a real
YYYY-MM-DD date, it must not be in the future, and where a human readable twin such as
`effective_on_human` exists the two must agree on the year. The effective date of a privacy
policy is the most consequential date on the site, because users and store reviewers rely
on it to know which version binds them, and nothing else in the build would notice a typo.

`footer.links` is a required field for the same reason: `base.html` renders it on every
page, and it holds the two URLs a store listing points at, so its absence must fail as a
sentence naming the field rather than as a Jinja traceback.
## The audience is the machine (locked by Bijan 2026-08-19)

The site exists so that an AI assistant asked "what app should I use to study for exam X"
can name ours and prove why. Bijan's direction, verbatim: build it *"100% for the AI's"*,
and treat human readability as a concern only where it also serves that. Do not spend
effort on visual polish. Do spend it on sourced facts, extractable structure, correct
markup and crawler access.

Two consequences that are easy to get backwards:

1. **Do not make it hostile to humans either.** Assistants send real people to the site
   with tracked links, and thin machine-bait content is a documented reason assistants
   withhold a recommendation. Plain, dense and factual satisfies both. Ugly is fine;
   worthless is not.
2. **The honesty rule is the growth strategy, not a tax on it.** Asked independently, all
   three assistants named unverifiable superlatives, invented counts, fake freshness dates
   and self-asserted ratings as reasons they would NOT recommend an app. Iron rule 1 is
   therefore load bearing for the commercial goal, not merely for ethics. `GEO.md` records
   the evidence.

## What the build now refuses to publish

Beyond the gates already listed, `build.py` enforces two rules that exist to keep the above
true when nobody is watching:

- **A figure with no source is not publishable.** Every entry in an exam page's `stats`
  must cite an `id` present in that page's own `sources` list, every sample question must
  carry the rule it was drawn from, and its stated answer must be one of the options it
  actually offers. `checked_on` must be a real date and must not be in the future.
- **Product markup only for a seller-checked product, and never a rating.** A
  `MobileApplication` node (with its `Offer`) is built only from an entry in
  `site.json products`, and `gate_products` refuses an entry whose recorded seller is not
  BiDaFa Ltd, whose `seller_checked_on` is missing or in the future, or which has no
  `_source`. `AggregateRating` and `Review` are refused outright: Apple reports no ratings
  for any app of ours, and a self-asserted rating is a named reason not to recommend.
- **A product's name is written in exactly one field.** `products[].name` is the only
  place the string may appear in `data/`; every other mention is `{product:<id>}`, and
  `gate_product_name` fails the build on a spelled-out copy. The store name may change
  (the naming rule is being settled with Bijan), and the research found that one exact
  name used identically on the store and the site is what lets evidence accumulate. A
  rename is therefore one edit, made the day the store name changes and not before.
  The FIRST mention of an app on a page uses `{product_by:<id>}`, which renders the name
  plus `labels.product_by` ("by BiDaFa Ltd"), and the app headings use the same derived
  `display_name`. Reason (2026-12-12, both second opinions): another store app's name
  begins with ours. The suffix switches itself off when the store name carries the brand,
  so the planned rename needs no second edit. Schema `name` stays the bare store string.
- **Dates are evidence, so none is cosmetic.** `sitemap.xml`'s `lastmod` comes from
  `data/lastmod.json`, which moves a page's date only when its rendered HTML changes (it
  used to stamp every page with the build date on every build). The changelog's entries
  must be real, not in the future, newest first, and each must name its evidence. Every
  crawler in `crawlers.agents` must name the vendor page its token was checked against.
- **The method page describes the method only as far as it is in force.** It must not say
  or imply that every question has been individually reviewed until a full content check
  has actually run on that pack. The reason is in `methodology._comment`.

**Do not prune `crawlers.agents` in `data/site.json` casually.** Each named agent is the
documented lever for one assistant's visibility, and dropping one is a decision to become
invisible to that assistant, which is silent from our side and total from theirs.

## The honest-count rule (governs the future per-exam pages)

When product pages are generated from a pack's `website.json`, **every bank-size figure
states the HONEST count, never a combined total that includes top-up filler.** The
reasoning, recorded in `exam-factory/docs/dev-terminal-machinery-queue.md` under the
2026-07-27 enforcement redesign, is that the artifact ships before anyone decides whether
to publish the filler, so the number has to be true under both branches, and the honest
count is the only number that is. It therefore fails safe: if filler is published the page
understates, which costs a little search ranking and lies to nobody. Any derived total is
derived from the honest count.

See `PACK-INTERFACE.md` for the measured shape of `website.json`.

## Layout

    data/site.json      every fact and every line of copy, the products list, labels,
                        crawler policy and the changelog
    data/pages.json     page manifest; sitemap and llms.txt are generated from it
    data/exams/*.json   one file per exam reference page. See EXAM-PAGE-INTERFACE.md
    data/lastmod.json   written by build.py: when each page's HTML last changed
    templates/document.html  reusable policy page: privacy, support, and the next one
    templates/          Jinja2, autoescaped, structure only
    assets/             one stylesheet, one favicon, no fonts, no JavaScript
    build.py            renders data + templates into docs/, then gates the output
    docs/               BUILD OUTPUT, committed, served by GitHub Pages. Never hand-edit.

    GEO.md              why the site is shaped this way, what is NOT built yet, and how
                        we will know whether it works
    EXAM-PAGE-INTERFACE.md   how to add an exam: the field contract and the gates
    PACK-INTERFACE.md   the measured shape of a pack's website.json, for future product pages

## Build

    python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
    .venv/bin/python build.py              # preview
    .venv/bin/python build.py --production # deploy build, enforces every gate

`--production` additionally refuses to build while `contact.email_confirmed` is false, so
an unverified contact address cannot reach the live site.
