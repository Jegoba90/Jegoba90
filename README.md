<img src="assets/banner.svg" alt="Jesús Antonio González, Founder & Builder" width="100%">

# I build software you can check, not just trust.

AI agents act and AI models write, and both can be wrong without anyone noticing.
My AI products leave a record that anyone can check for themselves, without asking me.

```console
$ ganimedes verify
audit log OK: 2 entries, chain intact and signatures valid

# someone edits one logged call to cover their tracks: "hello" → "oops"

$ ganimedes verify
audit log TAMPERED: entry 2: content was modified (hash mismatch: stored 13f1ca9f8be6…, recomputed bbfd6ef358d3…)
```

<sub>That's [Ganimedes](https://github.com/Jegoba90/Ganimedes-Project), a security gateway for AI agents on MCP, written in Go with no third-party dependencies; `verify` runs offline, with no server. [CryptoCapi](https://cryptocapi.com) works the same way: every PRO insight carries a seal you can recompute, and each day's receipts are anchored in Bitcoin ([how to check it](https://cryptocapi.com/recetas/historial-anclado), in Spanish). So does [Anti-Hallucination](https://github.com/Jegoba90/anti-hallucination): every report carries a receipt anyone can replay.</sub>

## Products

From online businesses to market analytics and AI tools, I turn real problems into products people can use.

| Product | What it does | Built with |
|:--|:--|:--|
| **[Ganimedes](https://github.com/Jegoba90/Ganimedes-Project)**<br>![release](https://img.shields.io/github/v/release/Jegoba90/Ganimedes-Project?style=flat-square&label=release) | Security gateway for AI agents on MCP. Each action is allowed, blocked or held for human approval before it reaches your systems, and every call is signed into a tamper-evident log. Go standard library only. | `Go` `MCP` |
| **[CryptoCapi](https://cryptocapi.com)**<br>![site](https://img.shields.io/website?url=https%3A%2F%2Fcryptocapi.com&style=flat-square&label=site&up_message=live&down_message=down) | Crypto market analysis where deterministic math overrules the AI. Every PRO insight carries a SHA-256 seal anyone can check. | `TypeScript` `Python` `PostgreSQL` `Cloud Run` |
| **[CryptoCapi MCP](https://github.com/Jegoba90/cryptocapi-mcp)**<br>![npm](https://img.shields.io/npm/v/@cryptocapi/mcp?style=flat-square&label=npm) | Verifiable crypto market analysis as native tools for any MCP agent. Four engines, demo key included, no signup. | `TypeScript` `MCP SDK` |
| **[Anti-Hallucination](https://github.com/Jegoba90/anti-hallucination)**<br>![pypi](https://img.shields.io/pypi/v/antihallucination?style=flat-square&label=pypi) | Open-source layer that keeps AI-written reports true to your data. The AI writes the words, Python writes every figure, and each sentence is checked before it goes out, with a receipt anyone can replay. Use it as a library, or run it as a service (REST and MCP over HTTP, Docker). | `Python` `MCP SDK` `Docker` |
| **Proteo** | Ecommerce platform for small businesses in Argentina. Every client gets its own store and domain, plus a back office to run the whole business without a developer. First client: a sunglasses store. | `TypeScript` `Astro` `PostgreSQL` `Railway` |
| **[El Cafetal Foods](https://www.elcafetalfoods.workers.dev/)**<br>![site](https://img.shields.io/website?url=https%3A%2F%2Fwww.elcafetalfoods.workers.dev&style=flat-square&label=site&up_message=live&down_message=down) | An online store with no cart and no checkout. Every order closes on WhatsApp. | `TypeScript` `Astro` `Cloudflare Workers` |
| **[Pasá la Posta](https://pasalapostarun.com/)**<br>![site](https://img.shields.io/website?url=https%3A%2F%2Fpasalapostarun.com&style=flat-square&label=site&up_message=live&down_message=down) | Race-kit pickup and delivery for runners in Buenos Aires. They skip the Expo line and the kit arrives at their door. | `TypeScript` `Astro` `Cloudflare Pages` `Apps Script` |

<sub>Every status above is checked live, not typed by hand.</sub>

## Contact

**Email** [jegoba90@gmail.com](mailto:jegoba90@gmail.com) · **LinkedIn** [linkedin.com/in/jegoba90](https://www.linkedin.com/in/jegoba90/)
