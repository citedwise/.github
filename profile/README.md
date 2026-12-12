# CitedWise

**Will ChatGPT, Claude, Perplexity and Google AI Overviews cite your website?** CitedWise audits a page the way AI crawlers read it (raw HTML, no JavaScript) and tells you exactly what to fix, with the code to paste.

- **31 checks in 8 categories:** AI crawler access, discoverability, rendering without JavaScript, content structure, structured data, metadata, trust signals, and domain and TLS health.
- **Copy-paste fixes:** every failing check comes with code filled in from your page: robots.txt rules, an llms.txt draft, schema.org JSON-LD, head tags, server redirects.
- **AI visibility:** ask the answer engines the questions your customers ask, and see whether they mention and cite you.

Try it free at **[citedwise.com](https://citedwise.com)**: no sign-up needed for a single audit.

## Use it in CI

Fail the build when a deploy makes a page harder for AI search to read and cite.

```yaml
name: AI readiness
on: [push]
jobs:
  citedwise:
    runs-on: ubuntu-latest
    steps:
      - uses: citedwise/action@v1
        with:
          url: https://example.com/
          fail-under: 80
          api-key: ${{ secrets.CITEDWISE_API_KEY }}
```

Get a free API key by [signing in](https://citedwise.com/login) (50 audits a month). More in the [CI guide](https://citedwise.com/ci).

## Repositories and tools

| | |
|---|---|
| [`citedwise/action`](https://github.com/citedwise/action) | The GitHub Action ([Marketplace](https://github.com/marketplace/actions/citedwise-ai-readiness-check)) |
| [`citedwise` on npm](https://www.npmjs.com/package/citedwise) | The CLI: `npx citedwise https://example.com --fail-under 80` |
| [REST API and MCP server](https://citedwise.com/docs) | Audit pages and read reports from your own tools or an AI assistant |

## Learn more

- [How we score](https://citedwise.com/how-we-score): every check, its weight, and what earns and loses points
- [AI crawler list](https://citedwise.com/ai-crawlers): who crawls for which assistant, and how to allow them
- [llms.txt generator](https://citedwise.com/llms-txt)
- [Sample report](https://citedwise.com/sample-report)

Questions or feedback: [citedwise.com/about#contact](https://citedwise.com/about#contact).
