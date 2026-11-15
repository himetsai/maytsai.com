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
