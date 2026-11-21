# Fits: furnish a room with things that fit

**Scan your room. An agent picks real IKEA furniture that provably fits, fact-checks every claim, and hands you a cart you approve, with the math and sources behind every pick.**

Built in one day at the [tokens& Personal Agents Hackathon](https://tokensand.com/personalagenthack) (Nov 20, 2026, AWS Builder Loft, San Francisco) for the challenge *"a shopping agent with an audit trail."*

![The app: a scanned room furnished with IKEA pieces, the audit trail on the left, the fit math for the selected sofa on the right](renders/ui_item.png)

*A real run on our own iPhone-scanned room. Left: the audit trail, one record per agent step. Centre: the room in 3D. Right: why the sofa was picked, and every fit check with its numbers. (The pill reads "Replay of a real run": this screenshot plays back a recorded live run from `contracts/`.)*

## The problem

You can't tell from a product page whether a sofa fits your wall, clears a walkway, or gets through your door. Most shopping assistants stop at "here are some sofas." Fits does the measuring: it checks every pick against the actual room and shows the arithmetic, so you can see why something was chosen and why something else was thrown out.

## What it does

1. **Room in.** An iPhone LiDAR scan (Polycam Floorplan / Apple RoomPlan) or a photo plus a few measurements. Walls, door and existing furniture are read from the scan (`fit/scan.py`). You can send a scan straight from your phone by QR code.
2. **An agent does the work.** Claude (headless Claude Code) calls a set of tools; the tools enforce the rules, the model chooses the order and writes the explanations (`agent/`). It picks its own slots from your words: "cozy bedroom with a TV" gets a bed, nightstand, dresser, rug, lamp and TV bench; a plain request gets a living room.
3. **Real catalog.** 102 real IKEA US products across 16 categories, with dimensions, every shipping box, price, rating and photos, read from IKEA's own pages by `data/fetch_ikea.py`. Nothing typed by hand.
4. **Fit is proven, not guessed.** Each pick is checked against the wall, a 36 in walkway, the doorway (every box that has to get through it) and, in a scanned room, the furniture already there and the door's swing. Measurements estimated from a photo carry a ± error; "too close to call" asks you to measure that one thing.
5. **Every step leaves a record.** Source, step, decision and reason, shown as a timeline. Rejected products appear as red ghosts with the math ("94 in + 2 × 6 in margin = 106 in > 88 in").
6. **Action, with you in control.** You approve the cart. Approval re-checks every item's live IKEA price, then a visible Chrome window fills a **real IKEA bag** and checks it against the cart. It stops at IKEA's bag page: nothing is ever bought for you.

<p>
  <img src="renders/ui_cart.png" width="49%" alt="The cart: five pieces, $887.97, each marked Fits and Senso verified, with an Approve button">
  <img src="renders/ui_start.png" width="49%" alt="The start screen: drop a room scan, scan the QR code from your phone, or open a recent room">
</p>

## How it works

```mermaid
flowchart LR
    R["Room<br/>LiDAR scan or photo"] --> A["Agent<br/>Claude + MCP tools"]
    A --> S["Superlinked<br/>style ranking"]
    A --> F["Fit math<br/>wall, walkway, door, layout"]
    A --> C["Senso<br/>fact-checks every claim"]
    S --> T["Audit trail"]
    F --> T
    C --> T
    T --> U["3D room + cart"]
    U -->|"you approve"| B["Live price re-check,<br/>real IKEA bag, stops before payment"]
```

The design choice that matters: **the rules live in the tools, not the prompt.** A prompt can be talked out of a budget or a measurement; a tool that refuses cannot. In testing, a budget typed into the chat wasn't being applied, so the budget is now enforced where the picks and the cart are made.

| Rule | Where it is enforced |
|---|---|
| Only items that fit get picked | `fit/checks.py`, `fit/pick.py` |
| No item enters the cart without a verified Senso fact-check | `agent/tools.py` (`cart_add` refuses) |
| The budget cannot be exceeded | `agent/tools.py` (`set_budget`, pick caps, cart refusals) |
| New furniture stays out of the door's walkway | `fit/layout.py` |
| Every step is written down | `agent/types.py` (`audit`) |

### Guardrails, tested live: 6 of 6 pass

`scripts/eval_guardrails.py` runs the real tools on a fresh plan against live Superlinked and Senso (no LLM, so the rules alone are tested). Results are in `contracts/eval.json`.

| Scenario | What the tools did |
|---|---|
| Sofa too wide for the wall | KIVIK and UPPLAND rejected: "width 89.75 in > 88 in" |
| Box too big for the door | ARNÄSVALL rejected: "box smallest side 32.5 in > 24 in" |
| Over budget | Per-item $200 cap: picked GLOSTAD at $199, pricier sofas skipped |
| Senso catches a wrong fact | SALTSJÖBADEN claimed 92.75 in wide (true: 80.75 in): Senso conflict |
| Cart without a Senso check | Refused: "has no Senso check: call senso_check first" |
| A good pick passes | SALTSJÖBADEN, 80.75 in ≤ 88 in, verified, added to the cart |

### Results from recorded runs

Every number comes from a saved run file in `contracts/`.

| Run | Result | File |
|---|---|---|
| Our scanned room (RoomPlan, 35 in door) | 5 pieces, $887.97, 45 of 49 Senso claims verified, 1 rejected, 65 audit records, about a minute | `plan.room_1120.json` |
| Same scan, "cozy bedroom with a TV" | 6 pieces (bed, nightstand, dresser, rug, lamp, TV bench), $1,348.95, 66 of 69 claims verified, 87 audit records | `plan.bedroom_1120.json` |
| 88 in wall, $1,000 budget | 5 pieces, $1,027.97 cart, 42 of 46 claims verified, rugs rejected on real numbers | `plan.live.json` |
| Guardrail eval | 6 of 6 scenarios pass | `eval.json` |

## Sponsor tools, used for real

- **[Senso](https://senso.ai) (context layer).** All 102 products and the room rules are loaded as knowledge-base documents (`agent/senso_kb.py`). Before an item can enter the cart, its claims go through Senso's `evals/text` fact-check, and the verdict is part of the audit trail. We found Senso only scores claims worded as the organization's own ("Our catalog lists …, IKEA article …"), so `fit/claims.py` writes them that way.
- **[Superlinked](https://superlinked.com) (SIE).** SigLIP embeddings of every product photo, zero-shot room-style detection, and Qwen3-Reranker-4B over IKEA's product text, fused by rank (`data/sie.py`). The agent walks that ranking and picks the first item that fits, so a top style match rejected for fit is visible in the trail.
- **[Arcee](https://arcee.ai).** Open-weight models write an alternative one-line "why" for each pick from the tools' facts only, with cost and latency recorded (`agent/arcee.py`). Across 6 models and 5 real picks, `zai-org/glm-5.3-flash` came out at $0.00023 per item and 2.4 s with no invented numbers, against `moonshotai/kimi-k3` at $0.0083 and 9.1 s (`contracts/arcee_pareto.json`).

Also used: Claude (agent reasoning, and an MCP server so anyone's Claude can use the tools), React + Vite + React Three Fiber, FastAPI, Polycam, Hyper3D Rodin (26 AI-generated 3D models from IKEA photos) and Blender (renders).

## Quick start

Needs Python 3 and Node 22+ (developed on Python 3.14 and Node 26).

```bash
git clone https://github.com/Keon-Amid/personal-agent-hack
cd personal-agent-hack
cp .env.example .env     # optional: add keys for live runs
./scripts/dev.sh         # agent server on :8000, app on http://localhost:5173
```

With no keys, the app replays the recorded runs in `contracts/` (the pill says "Replay of a real run"). For live agent runs, install and log in to [Claude Code](https://claude.com/claude-code) and put `SENSO_API_KEY` and `SIE_API_KEY` in `.env`; `ARCEE_API_KEY` and `ARCEE_WHY_MODEL` are optional. `./scripts/check-setup.sh` tells you what is missing without printing any key.

```bash
.venv/bin/pip install pytest                   # once; the tests use it
.venv/bin/python -m pytest -q                  # 162 tests (a few live ones skip without keys)
.venv/bin/python scripts/eval_guardrails.py    # the 6 guardrail scenarios, live
.venv/bin/python scripts/ikea_checkout.py <plan_id>   # fill a real IKEA bag from an approved cart
```

To use the tools from your own Claude (Claude Code or Claude Desktop), see [docs/mcp.md](docs/mcp.md).

## Repo map

| Path | What is in it |
|---|---|
| `fit/` | The fit and layout library: wall, walkway, doorway and layout checks, price-vs-quality options, scan parsing |
| `agent/` | The agent: tools that enforce the rules, MCP server, Senso knowledge base, Arcee, quiz, room scans |
| `data/` | The IKEA catalog (`products.json`), its scraper, and the Superlinked pipeline |
| `server/` | FastAPI: plans, swap, approve (with the live price re-check), bag check, checkout |
| `web/` | The app: React + Three.js room, audit trail, item panel, cart ([web/README.md](web/README.md)) |
| `scripts/` | Dev server, IKEA bag checkout, guardrail eval, 3D model and render tools |
| `contracts/` | Recorded runs and eval results: the source of every number above |
| `renders/`, `assets/` | Screenshots, Blender renders, room scans |
| `docs/` | [MCP setup](docs/mcp.md), [IKEA bag checkout](docs/ikea-cart-browser.md), [room scans](docs/room_scan.md), demo script and run sheet |

How the team worked (`CONTEXT.md`, `CONTRACT.md`, `IDEAS.md`, `CLAUDE.md`) is in the repo too: four people, one coding agent each, one shared contract.

## Honest limits

- **Nothing is bought.** We fill a real IKEA bag and stop at IKEA's bag page; payment is yours.
- IKEA US shows no delivery dates, so the app shows none.
- 3D models are AI-generated from IKEA photos and stretched to the listed size; rugs are flat boxes.
- The catalog is 102 products, enough to demonstrate the method, not to cover IKEA.
- Arcee's quality score is judge-free (no invented numbers, names the price and a fit fact); it penalizes correct arithmetic, and some models hit the token cap, so it understates the larger ones.
- The checkout drives a local Chrome window with Playwright and is a demo path, not a hardened integration.

## Team

[Keon Amid](https://github.com/Keon-Amid) (UI and 3D) · Brendan (agent and backend) · Alistair Clark (data and fit) · Kyle Coogan (3D models and renders)

## Credits and disclaimer

Not affiliated with IKEA. Product names, prices, photos and measurements belong to IKEA and were read from public product pages for this demo; the 3D models were generated from IKEA product photos. The room scans in `assets/` are geometry only, with no photo textures.
