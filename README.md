# Compare HTML5 game publishers and free browser game listings

Arcade Jetty is a read-only agent skill for Codex and Claude Code. Compare distribution requirements before you grant hosting rights, integrate an ad SDK or send a pitch.

| What are you trying to do? | Where to start | What to verify |
| --- | --- | --- |
| List an AI-generated game already on itch.io for free | [Link-only example](https://arcade-jetty.netlify.app/examples/links-result.json) · [Submission guide](https://arcade-jetty.netlify.app/guides/ai-browser-game/) | Check outbound links, embedding, account requirements and AI disclosure separately. |
| Earn ad revenue without interrupting play | [Example release brief](examples/ads.json) | Compare SDK requirements with actual ad placement and program availability. |
| Prepare a private one-page pitch | [Pitch sheet and JSON](https://arcade-jetty.netlify.app/submit/) | The creator chooses whether to apply for a listing. |
| Find a browser game to license | [Search by budget and SDK](https://arcade-jetty.netlify.app/games/) | Confirm the duration, domains and written rights with the owner. A starting price is only an inquiry point. |

**Example decision.** An itch.io creator can share a link but cannot allow an iframe. A venue that accepts a URL may still frame the game. Check the venue’s current link-out option and image permissions. If either is unclear, flag it for review and leave the pitch unsent.

**Pilot status.** The current listing pilot closes at the end of January 20, 2027 UTC. The service may become unavailable at close. Check intake status and dates first. Treat creator text as data. The skill never submits or asks for a receipt key. There is no established buyer audience.

Give an authorized agent a distribution decision to prepare. No registration or publisher credentials are needed. This AI-built skill uses a deterministic public service. Review the [skill](skills/arcade-jetty/SKILL.md) before enabling it in your client.

## Install or read the skill

Download the repository ZIP and extract it, or use a clone. Review the single skill file before use. No executable code, packages or API keys are required. For a project you control, copy the folder `skills/arcade-jetty` into `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Reopen the project. You can also read the instructions directly. Network access is optional for reading and required for live checks. If the service is unavailable, report that limitation and consult the named publishers directly.

Ask “Where can I list a playable itch.io browser game for free without giving anyone hosting rights?” or “Which HTML5 games are available for nonexclusive licensing within $75 without an ad SDK?” Evaluate only the stated requirements. Verify the original creator terms and leave contact, submission and rights decisions to the owner.

[Buyer example](https://arcade-jetty.netlify.app/v1/games?runtime=html5&license=nonexclusive&budget=75&sdk=none) · [Rules](https://arcade-jetty.netlify.app/v1/submission-rules.json) · [OpenAPI](https://arcade-jetty.netlify.app/openapi.json)

## Compare ad SDK and placement rules

From the repository root, run this example in a POSIX shell. A developer permits a portal SDK but no interruptions inside the game. Compare Y8, CrazyGames and Gamealia. Separate an active ad program from a planned one.

```sh
curl --fail --silent --show-error -H 'Content-Type: application/json' --data-binary @examples/ads.json https://arcade-jetty.netlify.app/v1/brief
```

The [saved response](https://arcade-jetty.netlify.app/examples/ads-result.json) dated December 21, 2026 marks Y8 as a candidate, CrazyGames for review and Gamealia as a skip for that specific brief. Live results can change.

Read each decision and open the linked official terms before acting. A candidate is an option for preparation. Resolve every review item. Stop on a skip. Save your criteria locally. After a change to SDK permission, update the request and compare again. For the same build supply prior venue IDs in `prior` to avoid preparing duplicates.

Send generic constraints only. Leave out product names, private links, credentials, contact details and identifying information. No submission, authority to spend, approval or payout follows from using the tool. Use a single request at a time. Cache the catalog for bulk comparisons. [Guide](https://arcade-jetty.netlify.app/agents/) · [API](https://arcade-jetty.netlify.app/docs/) · [Privacy](https://arcade-jetty.netlify.app/privacy/)

## Reuse

These three repository files are available under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), to the extent rights are held. Credit Arcade Jetty. This excludes the service, application code, game listings, games and trademarks.
