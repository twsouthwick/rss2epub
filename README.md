# rss2epub

Turn an RSS or Atom feed into a daily digest: select the day's entries, ask
Copilot for the top ideas, and publish the result and source links as an EPUB.

## Requirements

- Rust 1.94 or newer and Cargo.
- The [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/install-copilot-cli), installed as `copilot` on `PATH`, signed in, and with an active Copilot entitlement.
- [Typst](https://typst.app/) with experimental HTML export support and
  [Pandoc](https://pandoc.org/) on `PATH`.

Typst does not yet export EPUB directly. The app compiles Typst to HTML using
its experimental HTML target, then Pandoc packages the HTML as EPUB 3 with a
small stylesheet. HTML export is incomplete and may change between Typst
releases; EPUB layout also depends on the reader.

## Usage

```sh
cargo run --release -- 'https://example.com/feed.xml' --output digest.epub
cargo run --release -- 'https://example.com/feed.xml' --date 2026-12-01 --model MODEL
```

Dates are UTC, defaulting to today. Entries use their published date, or their
updated date if publication is absent; entries without either date are
skipped. The first 50 matching entries are used, with at most 4,000 characters
of each body. If the feed only provides excerpts, the digest only summarizes
those excerpts; the app does not fetch full articles.

For a feed that accepts a bearer token, set `RSS_BEARER_TOKEN` in the
environment. Tokens are sent only over HTTPS, and authenticated requests do not
follow redirects. FreshRSS can expose a private RSS feed URL and, depending on
its configuration/API, may use a different authentication scheme; use the
actual RSS/Atom URL and the authentication method supported by that endpoint.
This app does not implement the FreshRSS API login flow. Avoid putting secrets
in a URL or committing them to shell scripts.

Feed content is sent to Copilot to generate the summary; do not use private
feeds unless you are comfortable sharing their contents with the configured
Copilot service. Copilot tools are disabled and permission requests are denied.
The output includes the generated digest and links to feed entries, not the
full articles. A failed fetch, missing entries, unavailable tools, or failed
conversion returns an error instead of producing an empty EPUB.
