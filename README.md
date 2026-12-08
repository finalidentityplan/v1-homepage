# Final Identity Plan v1 — Homepage

Website: [finalidentityplan.org](https://finalidentityplan.org)

Repository: https://github.com/finalidentityplan/v1-homepage

The public homepage of the Final Identity Plan: a single static page, no build
step, no JavaScript, no external assets. It introduces the project, states the
security assumption in one sentence, and links the web demo plus the
specification and implementation repositories.

The first item in the link row is a primary button, "打开网页演示 / Open the web
demo", pointing at https://demo.finalidentityplan.org/.

## Content

| file | meaning |
|---|---|
| `index.html` | the whole site (inline CSS, inline SVG favicon) |
| `LICENSE` | CC0 1.0 — the page waives all copyright |

## Deployment

Hosted on Cloudflare Pages.

- Framework preset: **None**
- Build command: *(empty)*
- Build output directory: `/`
- Custom domain: `finalidentityplan.org`

The page has no build step, so any static host works. `index.html` is the
entry point and must stay at the repository root.

## Related repositories

| repository | content |
|---|---|
| [v1-core-spec](https://github.com/finalidentityplan/v1-core-spec) | core specification, API manual, normative test vector |
| [v1-core-reference-implementation](https://github.com/finalidentityplan/v1-core-reference-implementation) | C11 reference implementation |
| [v1-shell-cert-spec](https://github.com/finalidentityplan/v1-shell-cert-spec) | certificate transport encoding (Base32, Data Matrix) |
| [v1-shell-icons-spec](https://github.com/finalidentityplan/v1-shell-icons-spec) | H icon mapping and assets |
| [v1-shell-paper-generator](https://github.com/finalidentityplan/v1-shell-paper-generator) | certificate to A4 PNG (Rust, native + wasm) |
| [v1-demo](https://github.com/finalidentityplan/v1-demo) | browser demo (core wasm + paper wasm) |

## License

The page is released under CC0 1.0. See [LICENSE](LICENSE).
