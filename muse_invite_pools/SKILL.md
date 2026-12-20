# Muse 邀请码互助池投递

## 先确认码和次数

- Ask the user for the 6 character invite code and the remaining uses shown in the app when either is missing.

- State the honest limit before submitting. Pools only list the code, a new user redeeming it within 48 hours of joining is what earns both sides 1 billion tokens, and no pool guarantees redemptions.

- Never buy paid boosts, register fake accounts, or redeem codes for the user. Paid boost services use farmed accounts and put the user's account at risk.

## 投递顺序

- Submit through the aggregator first with `browser.browse`. It covers about 19 pools in one run, some automatic and some needing a captcha pass on the original site.

- Submit to the extra boards next in one browser task, five sites per task. Skip any site that demands an account login, a password, an email, or a paid placement, and report it as not submitted with the reason.

- Treat GitHub issue boards separately. Posting there needs the user's own GitHub account signed in through the browser, because the GitHub connector cannot write to repositories the user did not select. Offer the secure sign-in card and stop if the user cannot sign in.

- Search the web for new pools when the user asks for more. Prefer boards with a no-login submission form and recent posting activity.

## 汇报和复投

- Report counts only, such as 13 of 19 pools accepted, plus which ones failed and why in one line each. Do not paste every pool name unless the user asks.

- Tell the user to watch the token balance. A rise of 1 billion means one redemption landed, and that is the only proof a pool works.

- Re-submit after a few days when listings expire or rotate out, and update the remaining uses the user reports. Do not resubmit daily, it adds nothing while listings are live.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Pool aggregator](https://muse-pool-hub.muse-pool-web.workers.dev) for one-click submission to about 19 pools. Carry the code into the browser task and verify each site result it reports.

- [Muse Invite Codes board](https://muse-invite-codes.netlify.app/) for an anonymous submission form that lists after review. Carry the code and remaining uses.

- [Taiwan pool](https://muse-invite-pool.musetw.workers.dev) and [inodo pool](https://ai.inodo.cc/muse-invite-pool/) for no-login submission forms verified on 2026-12-20.

- [Swiftfrost board](https://muse-invite-board.swiftfrost2405.workers.dev/), [PeachCode](https://code.helpeach.workers.dev/), [KeyPool](https://alexlabs.dev/), [s0u7a board](https://s0u7a.net/en/tools/muse-board) and [MuseRefer](https://muserefer.com) for extra no-login boards. Carry the code and remaining uses, and decline any paid placement.

- GitHub issue boards such as every-wind/muse-invite-pool, robfold/muse-pool, TerraFirmaHQ/muse-referral-pool and CryptoJoker2st/muse-invite-pool for one issue per code. These need the user's own GitHub sign-in in the browser.

## Alternatives for better results

- Suggest sharing the code with real friends and groups alongside pools. A friend redeeming is certain, a pool listing is a lottery among thousands of codes.

- Write a short share message for the user to paste when they want to post it themselves.
