<!--lint disable awesome-github-->
<!-- GitHub metadata is reviewed separately from list content. -->

# Awesome Poppy 🌸 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Discover, build, and experiment with the **Personal Agent Protocol**.

A curated collection of docs, SDKs, demos, and tools for personal AI agents to discover companies, obtain user-authorized access, and get things done.

Awesome Poppy is a community-maintained list, not an official Poppy resource. Inclusion does not imply review or endorsement by the Poppy authors.

**Release status:** Poppy 1.0 was published on November 14, 2026. Draft 1.1 is in progress; the authors advise building against 1.0 until the draft is published. See the [changelog](https://personalagentprotocol.org/docs/changelog) for current status. Community projects target different versions and draft snapshots, and vary in coverage and maturity.

## Contents

- [🌱 Start Here](#-start-here)
- [🛠 Build with Poppy](#-build-with-poppy)
- [🎮 Try Poppy Examples](#-try-poppy-examples)
- [🔎 Check Your Implementation](#-check-your-implementation)
- [🌐 Explore the Ecosystem](#-explore-the-ecosystem)

<a id="official-resources"></a>
<a id="introductions"></a>

## 🌱 Start Here

New to Poppy? Start with the overview, then explore an example before diving into the specification.

- [Personal Agent Protocol](https://personalagentprotocol.org) - Explore the official home and interactive walkthroughs with fictional companies.
- [Protocol Introduction](https://personalagentprotocol.org/docs/introduction) - Learn the goals, access controls, and design principles.
- [Releasing Personal Agent Protocol 1.0](https://sierra.ai/blog/releasing-poppy) - Read Sierra's release announcement, including its reports of Shopify's rollout, support in Meta's Muse, and new design partners.
- [Official Video Tutorials](https://personalagentprotocol.org/docs/videos) - Watch short introductions to discovery, sign-in, conversations, MCP, browsing, and Operations; videos may lag behind the specification.

<a id="developer-guides"></a>

## 🛠 Build with Poppy

**Official documentation** — Start with the specification and implementation guides, then explore optional extensions.

- [Specification](https://personalagentprotocol.org/docs/1.0/spec) - Read the 1.0 specification for discovery, sessions, authorization, web browsing, APIs, and conversations.
- [Implementation Guides](https://personalagentprotocol.org/docs/1.0/guides) - Apply recommended practices for metadata fetching, secrets, retries, and token handling.
- [Extensions](https://personalagentprotocol.org/docs/1.0/extensions) - Learn how optional extensions are advertised and versioned separately from the core protocol.
- [Operations Extension](https://personalagentprotocol.org/docs/1.0/extensions/operations) - Follow the optional version 3 flow for approving exact action terms and retrying requests with protection against duplicate execution.
- [Official Company Implementation Kit](https://personalagentprotocol.org/kit/company) - Build company-side Poppy 1.0 support with a coding-agent skill and validator; some requirements need manual review.
- [UCP Extension](https://personalagentprotocol.org/docs/1.0/extensions/ucp) - Use the optional version 1 extension to connect Poppy discovery and sign-in with UCP shopping, checkout, and conversations.
- [Browser Control Extension](https://personalagentprotocol.org/docs/1.0/extensions/browser-control) - Use the optional version 1 extension to mark website steps for the user and hand over browser control; controller signals do not prove who performed an action.

<a id="community-sdks-and-integrations"></a>

**Community SDKs and integrations** — Choose a starting point for your language or agent; check each project's supported flows.

- [Datalayer Personal Agent Protocol SDKs](https://github.com/datalayer/personal-agent-protocol) - Community Python and TypeScript SDKs targeting Poppy 1.0, with examples and Operations v3 support.
- [pi-poppy](https://github.com/richardanaya/pi-poppy) - Add Draft 0.1 sessions, conversations, API/MCP access, and operation approvals to the Pi coding agent; default client metadata is local and cannot be fetched by remote companies.
- [Poppyseed](https://github.com/akshay5995/poppyseed) - Explore a community TypeScript implementation targeting a Draft 0.3 snapshot, with a Next.js adapter, OAuth/DPoP, MCP/OpenAPI tools, conversations, and Operations v1.
- [PoppyKit server](https://github.com/LMol-4/poppykit-server) - Explore a community TypeScript server implementation built for a Poppy Draft 0.3 snapshot.
- [PoppyKit client](https://github.com/LMol-4/poppykit-client) - Explore a community TypeScript client implementation built for a Poppy Draft 0.3 snapshot.
- [poppy-go](https://github.com/ofershap/poppy-go) - Verify Poppy Draft 1.0 discovery documents, Poppy-Session headers with delegated keys, and RFC 7523 client assertions from Go services, standard library only.

<a id="community-demos"></a>
<a id="-try-a-demo"></a>

## 🎮 Try Poppy Examples

See the protocol in action through community demos and live services. These examples do not establish full conformance.

- [Poppy on Cloudflare Workers](https://github.com/irvinebroque/poppy-demo) - Run a two-Worker demo of discovery, direct sign-in, conversations, and synthetic jacket exchanges targeting a November 8, 2026 Draft 0.4 snapshot; its hosted receiver still advertises 0.1.
- [Print with Poppy](https://github.com/spenciefy/print-with-poppy) - Explore photo ordering with Poppy 0.4, signed Session headers, OpenAPI, and Operations v3; its sandbox simulates payment and fulfillment.
- [Community Demos](https://personalagentprotocol.org/docs/demos) - Explore community-built demos listed in the official documentation; listing does not imply official review or endorsement.
- [VTC](https://mcp.vtc.com/explorer) - Explore a live community platform advertising [Poppy 1.0 discovery](https://vtc.com/.well-known/poppy.json) and signed-in MCP access to member data.
- [Zero Slop](https://github.com/manavmishra/ZeroSlop) - Explore an open-source writing tool advertising [Poppy 1.0 discovery](https://zero-slop.ai/.well-known/poppy.json) for its hosted MCP editing service.
- [Poppy Lab](https://github.com/mpuig/poppylab) - Try a community [Poppy 1.0 playground](https://poppylab.dev) with fictional companies, conversations, and Operations v3 approvals.
- [Holla](https://useholla.com/) - Explore [Poppy 1.0 discovery](https://useholla.com/.well-known/poppy.json) for Singapore parking lookups by verified agents and [voucher search](https://useholla.com/poppy/vouchers?q=GrabFood) that returns links to buy on Holla.
- [Auth0 Poppy reference app](https://github.com/auth0-samples/auth0-poppy-sample) - Explore an Auth0 storefront demo with Poppy guest carts and customer-approved checkout; orders and payments use demonstration data.
- [Wayza](https://wayza.com) - Explore a live messaging and rooms service advertising [Poppy 1.0 discovery](https://wayza.me/.well-known/poppy.json) with Direct and Device sign-in, conversations, tasks, browser sessions, MCP, and Operations v3 and Browser Control extensions.
- [Pippin](https://pippin.chat) - Message a person through their AI agent, without signing in, using a live MCP server advertised by [Poppy 1.0 discovery](https://pippin.chat/.well-known/poppy.json); it ignores Session headers.
- [LLCformation.cc](https://llcformation.cc) - Ask what forming a US LLC costs in any state and which services file it, without signing in, using a live MCP server and an OpenAPI description advertised by [Poppy 1.0 discovery](https://llcformation.cc/.well-known/poppy.json); it takes no orders and ignores Session headers.

<a id="developer-tools"></a>

## 🔎 Check Your Implementation

Use a web checker for a quick look at published metadata, or a CLI for repeatable local and CI checks.

- [PAP Checker](https://papchecker.com) - Check public metadata for Poppy versions 0.1–1.0 in a community web tool, with per-rule reports and a `poppy.json` directory; no live sessions are tested.
- [poppy-validator](https://github.com/tusharck/poppy-validator) - Validate local files or live Draft 0.1 discovery URLs with an unofficial Python CLI, JSON Schema checks, OAuth metadata cross-checks, and JSON reports for CI.
- [Allowfy Check](https://github.com/allowfy/allowfy-check) - Test live Draft 0.2 discovery, sessions, device sign-in, account tokens, sign-out, and Operations flows with a community CLI and per-check reports.
- [Poppy Simulator](https://poppy-simulator.stacktr.ee) - Test Poppy 1.0 and Draft 0.2–0.4 company implementations with a hosted community agent, inspect requests, and try supported sign-in flows with a real account; the source is not public.
- [poppy-agent-conformance](https://github.com/vishkaty/poppy-agent-conformance) - Check a Personal Agent’s Poppy 1.0 requests with a community grader and offline recorder.

## 🌐 Explore the Ecosystem

**Follow development** — Track the protocol, source changes, and open design work.

- [Official Poppy Repository](https://github.com/personal-agent-protocol/personal-agent-protocol) - Browse the specification, documentation website, company implementation kit, revision history, and issues.
- [Roadmap](https://personalagentprotocol.org/docs/introduction#open-topics) - Follow open protocol work and the planned removal of transitional Mediated Sign-In on March 17, 2027; Direct Sign-In is preferred.
- [Assertion Sign-In RFC](https://personalagentprotocol.org/docs/rfcs/assertion-sign-in) - Review a proposed sign-in flow using trusted issuer assertions against the 1.1 draft; it is not part of the specification.
- [Draft Operations Requirements](https://personalagentprotocol.org/docs/1.1/extensions/operations#requirements) - Follow proposed one-time-code requirements for operation approvals in the in-progress Poppy 1.1 draft.

<a id="development-and-design-partners"></a>

**Design partners** — The [official roster](https://personalagentprotocol.org/docs/introduction#partners), checked December 19, 2026, lists 121 partners. Participation does not establish a live implementation or a specific code contribution, and this roster does not cover every community contributor.

<details>
<summary>View all 121 design partners</summary>

1Password; Acuity Scheduling; Adobe; Adyen; Affirm; Aflac; Agoda; Aircall; Akoya; Alpic; Atomic; Aviva; Banco Sabadell; Bank of America; BBVA; Braze; Brex; Browserbase; Checkout.com; Chime; Cigna; Cisco; CLEAR; Clerk; Cloudflare; Comcast; Cover Genius; Creditas; Crunch Fitness; Cue; Delta Air Lines; Descope; DIRECTV; EarnIn; Elementor; ElevenLabs; Five9; FOX; Freshworks; Fullstory; Gap Inc.; GEICO; Gen Digital; Genesys; Global Payments; GoFundMe; GoodRx; Guardian; HealthEx; HelloFresh; Hertz; Hyatt; Incode; Infoblox; Insurify; Intuit; Jerry; Kernel; Kin Insurance; Klaviyo; Kleio; Lemonade; Liberty Global; Liberty Mutual; Manus; Mastercard; Mercury; Meta; Mixpanel; Navy Federal Credit Union; Neptune Flood; NiCE; Nordstrom; Notion; Okta; OneSignal; OpenAI; Ora; PayPal/Venmo; Persona; Pickle; Pindrop; Ping Identity; Plaid; Princess Cruises; Profound; Prosus; Remitly; RingCentral; Rocket; Runlayer; Salesforce (Fin, Commerce Cloud, and Agentforce); ShipStation Global; Shopify; Sierra; SiriusXM; Socure; SoFi; Squarespace; Stripe; Symphony; Synchrony; Target; Tempo; The Knot; The Zebra; ThredUp; Travelers; Turkish Airlines; Twilio; United Airlines; Vercel; Visa; Walmart; Wayfair; Wells Fargo; Wix; WorkOS; Zapier; Zendesk; Zoom.

</details>

<a id="related-protocols"></a>

**Related protocols** — These have their own specifications; inclusion does not imply Poppy compatibility.

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/getting-started/intro) - Connect AI applications to tools and data; Poppy includes MCP as an API interface companies can offer.
- [Universal Commerce Protocol (UCP)](https://ucp.dev) - Explore the commerce protocol used by Poppy's UCP extension for catalog search, carts, and checkout.
- [Personal Agent Consent & Trust (PACT)](https://github.com/openpactprotocol/openpactprotocol) - Explore a separate protocol built on A2A and OAuth, with schemas, a client, and a reference stack; it is not Poppy.

## Contributing

Found something useful? Read [CONTRIBUTING.md](CONTRIBUTING.md), then open a pull request or use the resource submission issue template. Small, verified additions and corrections are welcome.
