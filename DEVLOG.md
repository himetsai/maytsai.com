# Development log

## 2026-11-09 — Establish the redesign baseline

### Decisions and reasons

- Use the GitHub-connected `redesign` branch for development so each approved
  change can be recovered locally and backed up to GitHub.
- Keep the homepage separate, with the “May Tsai was here” artwork in its
  current position. Preserve the existing fonts, colors, and mobile layout.
- Use four navigation sections in this order: About, Travel, Exchange,
  and Notes & Thoughts. Shared navigation and footer files are proposed.
  Simple placeholder pages are proposed for the three unfinished sections
  so visitors can follow every link. Implementation is awaiting approval.

### Work completed and checks

- Compared the GitHub clone with the earlier Downloads copy. The homepage,
  artwork, stylesheet, and Rosenlaui post matched. The clone already has
  a reusable category layout for Travel.
- Tested a build from the clone. It stopped while converting the Rosenlaui
  post because the Gemfile did not declare `kramdown-parser-gfm`.
- Tested the missing dependency in a temporary Gemfile. The build passed,
  and the homepage, Travel listing, and article all loaded in local preview.
  The repository Gemfile still needed the fix at this point.
- Git reported a clean working tree on `redesign` after the preview check.

### Next step recorded on November 9

Review the proposed one-line Gemfile change. Once approved for implementation,
apply it in the repository and verify the build before resuming navigation work.

## 2026-11-15 — Record the development workflow and fix the Markdown build

- Added the approved workflow to `AGENTS.md` and started this development log.
  Future task summaries will point to the dated entry and the approved commit.
- Added both records to the Jekyll exclude list so they stay out of the built site.
- Declared `kramdown-parser-gfm` in the Gemfile so Bundler can load the parser
  when Jekyll converts posts to HTML.

### Test results

- Bundler resolved the updated Gemfile using the gems already installed on this
  Mac. The check used an identical temporary copy of the Gemfile to keep the
  generated lockfile outside the checkout.
- Jekyll built the repository source successfully. The generated homepage
  matched the source HTML, the Travel listing linked to the Rosenlaui article,
  and the article HTML contained the expected title.
- Confirmed both documentation files were absent from the build output.
  RubyGems printed its existing version warning during the successful build.

### Next step

May will review the four file changes before deciding whether to commit.

## 2026-11-15 — Website Foundation v0.1

### Implementation and design decisions

- The homepage and interior layout now use the same navigation and footer
  includes. Editing either include updates all pages.
- “May Tsai” links home. The four sections are About, Travel, Exchange, and
  Notes & Thoughts, in that order. About, Exchange, and Notes & Thoughts each
  have a title and “Coming soon” so every menu link has a working destination.
- The homepage keeps its own layout to preserve the “May Tsai was here”
  artwork, fonts, colors, and spacing. Two small CSS adjustments keep the
  site name free of an underline and preserve the original footer spacing.
  Travel continues to use its category listing and existing article layout.

### Test results and review

- Jekyll built successfully. All six page URLs loaded: home, the four sections,
  and the Rosenlaui article. Checks confirmed the menu order, home links, and
  the link from Travel to the article.
- WebKit checks at 320, 390, and 1280 pixels confirmed that the five header
  links fit and could receive clicks on every page, without horizontal overflow.
- Opened the local preview in Safari and enabled access over Wi-Fi for iPhone
  review. The Mac successfully requested the homepage and Travel over its
  Wi-Fi address.
- May tested the preview on her iPhone and confirmed that both the desktop
  and mobile versions worked well. She approved Website Foundation v0.1.
- Typography, spacing, and other visual refinements are planned for a later
  design phase.

## 2026-11-25 — Add the first Journal increment

### Implementation and decisions

- Added /journal/ using the shared page layout and existing posts, newest first.
  Travel posts also appear in Journal through their existing URLs.
- Extracted the category listing markup into entry-summary.html for reuse by
  Travel, Journal, and the homepage.
- The existing Recent writings section shows the newest post marked
  featured: true, followed by up to two other recent posts. With no featured
  post, it shows up to two recent posts. If several posts are marked featured,
  the newest one is selected. Empty states work with zero published posts.
- Added a View Journal link and minimal homepage summary spacing and metadata
  styles using the existing colors and fonts. The homepage artwork and shared
  navigation retain their existing markup and styling.
- Photos, short thoughts, and longer stories use Markdown with layout: post.
  No new post content was added. The existing Rosenlaui test post appears in
  the listings and has not been marked featured.

### Test results

- Jekyll build passed using installed gems and a temporary copy of the Gemfile.
  The existing RubyGems version warning remains.
- Temporary fixture builds outside the repository verified zero-post empty
  states, featured plus two recent selection, recent-only selection, date
  ordering, and exclusion of unpublished and future-dated posts.
- Travel output matched the prior category layout apart from whitespace.
- Homepage, Journal, Travel, and the existing article returned successfully,
  as did all local links from those pages.
- WebKit checks on those four pages at 320, 390, and 1280 pixels confirmed no
  horizontal overflow and links fitting within the viewport.
- Opened Safari preview at http://127.0.0.1:4182/.

### Next step

Review the Journal and homepage summaries, then approve a commit separately.

## 2026-11-25 — Complete category listings for Exchange and Notes & Thoughts

### Decisions and implementation

- CMS integration, authentication, deployment checks, and analytics preparation
  are paused. Earlier entries describe historical work, not active next steps.
- Exchange now uses the existing category layout with category: exchange;
  Notes & Thoughts uses the same layout with category: thoughts. Existing URLs
  and navigation labels remain unchanged. No layouts, styling, or posts added.
- Both pages reuse entry-summary.html through the category layout. Journal
  remains the newest-first collection of published posts; a post is stored once
  and appears in Journal and its matching category without a new article URL.
- Retained the existing Markdown placeholder bodies to preserve paused CMS
  edits. The category layout does not render these bodies; it displays matching
  entries or “Nothing here yet.” CMS configuration/docs remain untouched and
  will need review for these listing pages if that project resumes.

### Verification

- Jekyll build passed using installed dependencies and a temporary Gemfile;
  the pre-existing RubyGems warning remains. No dependency files changed.
- Generated homepage, Travel, Journal, and existing Rosenlaui article are
  byte-identical to the previous safety build. The existing article remains at
  /travel/2026/10/03/test/. Both empty categories show the shared empty state.
- Temporary fixture builds outside the repository verified exchange/thoughts
  category filtering, inclusion in Journal, newest-first order, and exclusion
  of unpublished posts. No fixture content was added to the project.
- Browser checks covered Journal, Travel, Exchange, and Notes & Thoughts at
  mobile and desktop widths (320/390/1280); no horizontal overflow or navigation
  links extending outside the viewport was found. Inspected the settled mobile
  Journal screenshot. This is browser testing, not a new real-iPhone test.
- Existing local preview remains available at http://127.0.0.1:4182/.

### Next step and Git record

Review the four listings in Safari with real content when available. All earlier
uncommitted work is preserved. This increment changes only exchange.md,
notes-thoughts.md, and this appended entry. No commit, push, merge, or deployment.
Possible future commit message: “Enable Exchange and Notes & Thoughts category listings”.
Paused work must not be included in a commit without separate approval.

## 2026-11-25 — Keep Notes & Thoughts active; pause Journal promotion

### Decision and implementation

- Keep About · Travel · Exchange · Notes & Thoughts as the main navigation.
  Notes & Thoughts remains the active thoughts category for personal notes,
  everyday moments, photos, and reflections, whether short or long. Entries
  continue to use the existing Markdown posts and article layout.
- Removed only the homepage's View Journal link. Retained the featured/recent
  selection and summaries in Recent writings. No replacement link or styling.
- Preserved journal.html and /journal/ unchanged for possible future use.
  It remains directly accessible, but is not promoted in homepage or navigation.
- No posts, article URLs, artwork, typography, colors, CSS, or category pages
  changed. CMS and Analytics remain paused, with their files untouched.

### Verification

- Jekyll build passed with installed gems; the existing RubyGems warning remains.
- All local page links in generated HTML resolve. Journal, Travel, Exchange,
  Notes & Thoughts, and the existing article outputs match the prior build.
- Browser preview confirms the four navigation links in the correct order,
  the loaded homepage artwork and existing post summary, and no Journal link.
- Checked homepage at 320px and 1280px and Notes & Thoughts at 320px: no
  horizontal overflow. Mobile navigation wraps within the viewport as before.
- Only index.html and this appended DEVLOG entry changed in this increment;
  all earlier pending changes are preserved. No commit, push, merge or deployment.

### Next step

Review http://127.0.0.1:4182/ and /notes-thoughts/ in Safari. Continue content and
visual refinements separately. Proposed future commit message, subject to review:
“Pause homepage Journal promotion and retain Notes & Thoughts”.

## 2026-11-26 — Save reviewed visitor-facing website progress locally

- May approved one local website-only commit: homepage featured/recent previews,
  reusable entry summaries, Journal infrastructure retained without promotion,
  and Exchange/Notes & Thoughts category listings.
- Selectively stage category front matter and website DEVLOG sections only.
  CMS/Analytics preparation and private unpublished writing stay uncommitted.
- Reviewed the complete staged diff and verified that private draft text is
  absent from the staged snapshot. Its Jekyll build passed, and all generated
  HTML matches the reviewed normal preview. Earlier URL, category, empty-state
  and responsive checks passed. The existing RubyGems warning remains.
- No push, merge, or deployment is authorized. Deployment settings remain a
  separate unresolved check before any future push.
