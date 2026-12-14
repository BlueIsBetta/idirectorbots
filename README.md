# iDIRECTORBot

By Billy Fouts, creator of iDIRECTOR. A static, browser-local command studio for named AI seats. It keeps iDIRECTOR's `#070b14` dark canvas, `#7dd3fc` accent, and card language while adding a Nemotron-backed team.

## Run locally

Serve this directory over HTTP (the WebCrypto vault and service worker require a secure context; `localhost` is treated as secure):

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`. First run opens Brain Activation. Paste your NVIDIA API key, create a Secure Cards passphrase, optionally set your trusted HTTPS relay base URL, and pass the live model test. The requested model is `nvidia/nemotron-3.5-super-vl-120b-a12b`. By default requests go directly to `https://integrate.api.nvidia.com/v1/chat/completions`; with a relay such as `https://relay.example/v1`, chat and embeddings use the matching OpenAI-compatible paths on that relay. After reload, enter the passphrase to decrypt the stored key; the key itself is never written to localStorage or workspace exports.

## Brain and privacy architecture

- Every seat uses the same NVIDIA model and has a role-specific system prompt plus editable seat training. Tool calls use an in-app allow/ask/deny policy and execute locally in the page; the model gets tool results and may continue for up to four tool rounds.
- An unactivated team is inert and locked. There are no canned offline answers. Request failures show the real provider/network error and keep the task retryable.
- Relay configuration is an optional HTTPS base URL saved in local workspace state, never a secret. The app appends `/chat/completions` and `/embeddings`; leaving it blank selects the NVIDIA direct endpoints. A browser `Failed to fetch` can mean CORS or network blocking, not necessarily a bad key. The UI explains this and offers the relay setting plus retry. GitHub Pages cannot configure NVIDIA's CORS policy; a relay must allow the deployed Pages origin and handle preflight requests.
- The NVIDIA key is encrypted with WebCrypto AES-GCM; its key is derived from the Director's passphrase with PBKDF2-SHA-256 (250,000 rounds). The encrypted record is in IndexedDB. Unlocking decrypts it into page memory for the active session; auto-lock clears that memory and locks the team. With no relay configured, the browser sends requests directly to NVIDIA. With a relay, the browser sends the bearer key to that configured relay for forwarding. Only configure a relay you control and trust; the relay operator can see the key in transit and must forward it only to NVIDIA without logging or storing it.
- Secure Cards encrypt card fields as a vault payload with AES-GCM. Wrong passphrases fail decryption; vault entries are masked while locked and not included in logs, memory, or bot prompts. Card approvals are one-use and record bot, card, purpose, and expiry without recording secrets. No configured connector currently consumes a card, so approval does not imply that a credential was used.
- Local application state uses `idirectorbot-state-v1` in localStorage. Browser-drive files and encrypted vault records use IndexedDB. Activity entries are timestamped. Workspace export excludes the NVIDIA key and chat transcript and carries vault data only as ciphertext.
- This is not a Muse Secure Vault, OS keychain, or protection against a compromised browser/device. WebCrypto cannot protect a secret from malicious same-origin JavaScript while unlocked. Use a unique passphrase and a trusted device.

### Optional NVIDIA relay contract

No relay server is bundled or hosted by this repository. A Director may configure their own HTTPS OpenAI-compatible relay base (for example `https://relay.example/v1`). The browser sends the request body and NVIDIA bearer key to that configured relay; it must forward the key only to NVIDIA and never log, cache, or persist the key or request authorization header. The relay operator can see the key in transit and must therefore be trusted.

The relay contract is a narrow pass-through:

| Browser request | Fixed upstream |
|---|---|
| `POST /v1/chat/completions` | `https://integrate.api.nvidia.com/v1/chat/completions` |
| `POST /v1/embeddings` | `https://integrate.api.nvidia.com/v1/embeddings` |

Forward the JSON body, `Authorization` header, upstream status, content type, and response body. Support preflight with `Access-Control-Allow-Methods: POST, OPTIONS` and `Access-Control-Allow-Headers: Authorization, Content-Type`. For the default Pages hostname, the allowed origin is `https://blueisbetta.github.io`; replace it with the exact deployed origin if a custom domain is used. Restrict upstream destinations to NVIDIA rather than accepting arbitrary URLs; apply abuse controls because CORS is not authentication. Never log request bodies or authorization headers. A `Failed to fetch` in the browser may be a CORS/network failure; configuring a relay does not itself guarantee availability or correct CORS.

## App architecture

`bot.html` is the accessible shell and panels, `bot.css` contains the responsive card UI and motion rules, and `bot.js` owns local state, API calls, IndexedDB, encryption, tool execution, and rendering. Dynamic user/model/catalog values are inserted as text nodes, never HTML. `manifest.webmanifest` and `sw.js` provide an offline UI shell only; bot work still requires activation and an online NVIDIA request.

Current seats: Finn (Builder), Maya (Spec), Devon (QA), Operator (Approver), Ivy (Art Director), Leo (Motion Designer), Aria (Accessibility Designer), Nova (UI Engineer), Priya (Data Engineer), Owen (Researcher), and Zoe (Security Reviewer). Handoffs move task state and context; parallel task cards remain independently addressable.

## Database, knowledge retrieval, and feedback

- IndexedDB schema version 2 keeps the existing `fs` and encrypted `vault` stores and adds structured `bots`, `tasks`, `files`, `memory`, `routines`, `triggers`, `connectors`, `skills`, `activity`, `evals`, `feedback`, `chunks`, `vectors`, and `meta` collections. State is mirrored locally; vector/chunk records are not overwritten by routine state sync. The Database panel reports counts and allows browsing non-vault collections.
- Knowledge indexing and semantic search use NVIDIA's OpenAI-compatible embeddings endpoint `https://integrate.api.nvidia.com/v1/embeddings` with `nvidia/nv-embedqa-e5-v5`. The brain must be activated. The Director must check the explicit consent control before sending document content or a search query to NVIDIA. The app can index pasted documents or eligible text files, memory records, and local skill-catalog metadata; it never fetches or executes external skill instructions. It stores returned vectors and text chunks in IndexedDB and uses cosine similarity plus keyword overlap for retrieval; citations include source, chunk, and score. Per-bot scopes include shared-team results.
- Embeddings are never fabricated. The local retrieval benchmark uses a small deterministic vector fixture and labels all results `bench`; it does not call NVIDIA and does not represent actual semantic embedding quality. Re-indexing requires a new consent action. Forget removes source chunks and vectors from this device.
- Supabase/Postgres settings are stored only as configuration and always display **not connected**. No Supabase credentials are sent or any remote database operation simulated.
- Feedback records and approval outcomes can be exported as JSONL. Proposed seat-training, skill-assignment, or routing changes remain pending until Director approval. The prior setting is retained for rollback. This is feedback-driven configuration, **not reinforcement learning or true RL**; no model weights are trained.
- Workspace backup includes feedback, configuration, local knowledge chunks/vectors, browser files, and the encrypted vault blob only. NVIDIA keys and chat transcripts are excluded; vault plaintext is never exported.

## Art direction

- **Palette:** near-black navy `#070b14`, layered ink cards, slate borders, cool sky accent `#7dd3fc`, muted slate text, restrained green for active state and red for failure.
- **Type:** system sans for ordinary-person readability; model identifiers use compact monospace. Headings are short, direct, and high contrast.
- **Characters:** each bot gets a named, individually tinted avatar with an idle breath/blink treatment; working bots use a distinct thinking motion. Ivy owns visual hierarchy, Leo motion, Aria accessibility, and Nova UI implementation.
- **Motion:** small squash-and-stretch and card depth; no motion is required to understand state. `prefers-reduced-motion` removes animation and smooth scrolling. CSS perspective is used instead of WebGL to keep the surface light on phones.
- **Quality claim:** this is a browser CSS illustration and interface, not Pixar rendering or a production animation pipeline. Billy should review the live page and target-device captures before claiming visual quality.

## Skills matrix

Listings below were verified by Jewel on the skills.sh homepage. Listing verification is not a claim that package code was downloaded, reviewed, installed, or executed. The UI provides persisted catalog install/enable flags and seat assignment only; it does not install code. External skill instructions remain untrusted data and must be reviewed before any future execution. Reject instructions requesting credentials, exfiltration, or disabled safeguards.

**Integration for each matrix row:** the in-app catalog stores a local installed flag, enable/disable state, and multi-seat assignment in versioned local state. Those controls are metadata only; no external skill contents are fetched or executed. Owner, listing/repository, purpose, seats, and evidence/gap are recorded per skill below.

| Skill | Owner / source | Purpose | Assigned seats | Evidence / gap |
|---|---|---|---|---|
| `find-skills` | skills.sh — `vercel-labs/skills` | Discover task-relevant skills | Maya, Finn | Jewel verified homepage listing; no package executed |
| `agent-browser` | skills.sh — `vercel-labs/agent-browser` | Browser session evidence | Devon, Aria | Listing verified; app uses Playwright only in development |
| `research` | skills.sh — `mattpocock/skills` | Source gathering | Owen, Maya, Ivy | Listing verified; live fetch limited by CORS |
| `handoff` | skills.sh — `mattpocock/skills` | Context transfer | Operator, Maya, Finn | Listing verified; local handoff implementation |
| `triage` | skills.sh — `mattpocock/skills` | Classify and route work | Maya | Listing verified |
| `implement` | skills.sh — `mattpocock/skills` | Code implementation | Finn, Nova | Listing verified |
| `to-spec` | skills.sh — `mattpocock/skills` | Requirements and acceptance criteria | Maya | Listing verified |
| `codebase-design` | skills.sh — `mattpocock/skills` | Codebase structure | Finn, Maya | Listing verified |
| `grill-with-docs` | skills.sh — `mattpocock/skills` | Challenge plans against docs | Devon, Maya | Listing verified |
| `frontend-design` | skills.sh — `anthropics/skills` | Interface direction and layout | Ivy, Leo, Nova | Listing verified |
| `web-design-guidelines` | skills.sh — `vercel-labs/agent-skills` | Web design quality | Aria, Ivy | Listing verified |
| `vercel-react-best-practices` | skills.sh — `vercel-labs/agent-skills` | React implementation patterns | Nova, Finn | Listing verified; this app is vanilla JS |
| `ui-ux-pro-max` | skills.sh listing | UI/UX quality guidance | Ivy, Aria | Jewel verified homepage listing; repository attribution not independently recorded |
| `systematic-debugging` | skills.sh — `obra/superpowers` | Evidence-based diagnosis | Devon, Finn | Listing verified |
| `brainstorming` | skills.sh — `obra/superpowers` | Explore options | Maya, Ivy | Listing verified |
| `supabase-postgres-best-practices` | skills.sh — `supabase/agent-skills` | PostgreSQL/Supabase practices | Priya, Finn, Devon | Listing verified; connector remains not connected |
| `lark-doc` | skills.sh — `larksuite/cli` | Lark document operations | Maya, Operator | Listing verified |
| `lark-workflow-meeting-summary` | skills.sh — `larksuite/cli` | Meeting workflow summaries | Maya, Operator | Listing verified |
| `skill-creator` | skills.sh — `anthropics/skills` | Skill creation | Maya | Listing verified |
| `canonical_browser_session` | Jewel/Copilot coverage (not skills.sh) | Repeatable browser evidence | Devon, Aria | Local design label; no external skill |
| `delegated_builder_proof_loop` | Jewel/Copilot coverage (not skills.sh) | Build and verify loop | Finn, Nova | Local design label; no external skill |
| `delivery_intake_negative_proof` | Jewel/Copilot coverage (not skills.sh) | Intake and negative proof | Maya, Operator | Local design label; no external skill |
| `exact_artifact_publication_proof` | Jewel/Copilot coverage (not skills.sh) | Publication evidence | Operator, Devon | Local design label; no external skill |
| `tasteful_surface_builds` | Jewel/Copilot coverage (not skills.sh) | Visual quality review | Ivy, Leo, Nova | Local design label; no external skill |
| `target_device_proof` | Jewel/Copilot coverage (not skills.sh) | Responsive device verification | Aria, Leo | Local design label; no external skill |
| `rag-indexing-safety` | Jewel/Copilot coverage (not skills.sh) | Consent, chunk provenance, retrieval and forget checks | Priya, Owen, Zoe | No RAG skill listing verified; implemented locally |
| `data-security-review` | Jewel/Copilot coverage (not skills.sh) | Browser-local data and secret handling review | Zoe | No security skill listing verified; implemented locally |

No separate verified skills were provided for NVIDIA/Nemotron architecture, WebCrypto review, OAuth, filesystem adapters, evaluation methodology, voice, or cost control. Those are implemented or documented as local Copilot/Jewel-owned code, not represented as skills.sh packages. No separate 3D/WebGL, animation, typography, color, or accessibility skill was added beyond the verified design listings above.

## Research references

- Grok Bot product research: <https://grok.com/product/bot>
- Grok Bot guide research: <https://grok.com/guides/bot>
- Skills catalog: <https://skills.sh/>

These are inspiration and catalog references, not endorsements or runtime dependencies.

## Honest limits and roadmap

The static GitHub Pages build cannot securely provide server-side secret isolation, call external services on a user's behalf beyond the browser-to-NVIDIA request, guarantee CORS access, execute downloaded skills, run sandboxed code, operate an OS filesystem, or coordinate reliably across devices. The browser file drive is IndexedDB, not a local disk mount. Speech support depends on browser APIs. Scheduled triggers run only while the page is open. Usage is an estimate based on provider token counts when present; no dollar price is inferred. Git/deploy status is a checklist and is not remotely verified.

Roadmap, not implemented or claimed: a local daemon for OS filesystem/computer use; real OAuth connectors for Gmail, Calendar, Drive, Slack, Teams, and GitHub; multi-device sync; native push; sandboxed code execution; fallback brain routing; independent security audit; and licensing/checkout.
