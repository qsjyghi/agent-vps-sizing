# AI Agent VPS: How Much RAM, What It Really Costs Per Month, and Which SixtyNet Plan Fits (Full Plan Table + Unattended-Run Checklist)

Running Claude Code, Codex CLI or Hermes Agent on a server needs no GPU and roughly 4GB of RAM for a single session, and it splits your spending into two bills that never touch each other: the machine and the model. SixtyNet's published VPS plans start at $200 a year, and the cheapest one that clears the 4GB line is $400 a year. Whether that is a fair price depends on a question most plan grids dodge, which is whether you actually need a residential IP or just a Linux box that stays awake while your laptop is shut.

Here is the short version, then the details that decide it.

> **Quick picks, verified prices, billed annually**
>
> - **One agent doing real builds, no inbound traffic:** LAX-MICRO, 4 cores / 4GB / 80GB NVMe / 10TB, $400/yr against a $480 list price.
> - **Two or three agents in parallel, or a small team sharing a box:** LAX-MEDIUM, 8 cores / 8GB / 160GB NVMe / 20TB, $800/yr against $960.
> - **Agents that browse the web and get blocked from datacenter IPs:** Residential-STARTER, 2 cores / 2GB / 40GB, $260/yr against $300, and expect to outgrow it.
>
> 👉 [See current SixtyNet VPS plans and pricing](https://sixtynet.net/aff.php?aff=39)

## The full SixtyNet plan lineup

SixtyNet sells three families: a residential-IP line, a DDoS-protected Los Angeles line, and a premium China Unicom line. All of it sits in Los Angeles. Prices below are the annual totals shown on the plan grid, with the struck-through list price in brackets.

| Plan | Specs | Price (annual) | Best for | Order |
| --- | --- | --- | --- | --- |
| Residential-STARTER | 2 cores · 2GB RAM · 40GB NVMe · 5TB traffic · residential IP | $260/yr (list $300) | Outbound-only agent work that needs a home-style IP | [Order Residential-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-STARTER | 2 cores · 2GB · 40GB NVMe · 5TB · DDoS protection | $200/yr (list $240) | A scheduler, gateway or one small repo — under the 4GB floor | [Order LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 cores · 4GB · 80GB NVMe · 10TB · DDoS protection | $400/yr (list $480) | One agent doing real builds and tests; ports 80/443 open | [Order LAX-MICRO](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 cores · 8GB · 160GB NVMe · 20TB · DDoS protection | $800/yr (list $960) | Two or three parallel agents, or a shared team server | [Order LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | China Unicom AS9929 · free BGP session · 100Mbps port · 3x burst · 95th-percentile billing | $2,500/yr (list $3,000) | China-facing traffic where routing quality is the product | [Order China Unicom-Premium](https://sixtynet.net/aff.php?aff=39) |

The grid also lists four larger residential configurations (4, 8 and 16 cores, from 4GB/80GB/10TB up to 16GB/320GB/40TB) and two RAID-10 storage boxes at roughly 500GB and 1TB, none of which carry a public price alongside the five plans above. Get a quote for those instead of extrapolating from the starter tier.

## The residential IP cuts both ways

A residential IP means traffic leaving your server looks like it came from somebody's home connection. For an agent that browses, that changes what it can reach: price checks, search results, geo-localised pages and a long tail of sites that quietly block datacenter ranges all behave differently when the request arrives from a residential address.

The trade-off is written in a notice on the plan page. Residential products do not open ports 80 and 443, for IP risk-control reasons. Read that against how you plan to use the agent:

- **Outbound work is fine.** Claude Code's Remote Control only makes outbound connections, so driving a session from your phone still works with every inbound port shut. SSH in from a terminal app on the same basis.
- **Inbound work is not.** No public web dashboard, and no webhooks from Slack, WhatsApp or GitHub arriving at that machine. If your agent's job is "receive a GitHub event, then act", the residential line cannot do it.
- **A second residential line is hardened further.** The AS9929 China-optimised residential configurations reject all external probes and scans, so nothing is reachable until you whitelist an address or port-forward. On that line, refunds are issued as account credit only, not back to your card.

If you need a public-facing endpoint, the LAX plans are the ones with 80 and 443 open, and they add DDoS protection on top.

## Why you are not paying for a GPU

The model does not run on your server. Claude Code and Codex send prompts to Anthropic's and OpenAI's models, you sign in with your own subscription or API key, and the provider bills that usage. The VPS runs the CLI, the git checkouts, the dependency installs, the builds, the test suites and the dev server, and keeps them running after you close the lid.

That is why every dollar should go to CPU, RAM and fast disk rather than to a GPU. Compilers, language servers, headless browsers for end-to-end tests and Docker all want those three things. A GPU only earns its place if you plan to serve a local model from the same box, which is a different project with a different budget.

The model bill is separate and it is the one that can surprise you. A heavy day of agent work can cost more in tokens than the server costs in a month, so sizing the machine generously to "be safe" buys you nothing on the model side. Pick the smallest plan that clears your memory floor and let the token bill float.

## 4GB or 8GB? Size by agent count instead of by spec sheet

Hosts that sell AI-agent plans tend to size them the same way. CometVPS states on its plan page that 4GB is the minimum Anthropic and OpenAI list for Claude Code and Codex, and that 8GB is OpenAI's recommendation for Codex. Treat those as vendor-reported figures rather than a spec you can look up in an official doc, but the practical shape holds: 4GB gets one session going, 8GB gives that session room to breathe.

What actually pushes you up a tier is parallelism. Each agent running in its own git worktree competes for the same CPU and RAM, and so do the language server, the test suite and any Docker build happening at the same time.

- **One agent, small to medium repo:** 4GB. LAX-MICRO at $400/yr is the SixtyNet plan that lands here.
- **Two or three agents plus tooling:** 8GB. LAX-MEDIUM at $800/yr.
- **A team sharing one box, or four-plus agents:** 16GB and up, which on this grid means moving to the larger residential configurations or the enterprise China line.
- **A scheduler, gateway or cron box:** 2GB is genuinely enough, and LAX-STARTER at $200/yr is the cheapest thing SixtyNet sells. Do not put a build-heavy agent on it. Package installs and test runs will swap.

👉 [Compare the 4GB and 8GB SixtyNet configurations side by side](https://sixtynet.net/aff.php?aff=39)

## What a month actually costs, server plus model

Divide the annual totals and the server side is easy to hold in your head. LAX-STARTER is $16.67 a month, Residential-STARTER $21.67, LAX-MICRO $33.33, LAX-MEDIUM $66.67, and the China Unicom line $208.33. Add your model spend on top, either a flat subscription or metered API usage on your own key.

Three pricing habits are worth applying before you compare any two hosts, because plan grids are built to make the headline number look small.

**Renewal versus first term.** Bluehost advertises its 2GB agent plan at $4.49/mo on a 24-month term and states plainly that it renews at $5.69/mo. That is a 27% step up in year three, and it is only visible because the page says so. SixtyNet shows a discounted annual figure against a struck-through list price, so the number you see is already the promotional one. Ask what it renews at.

**Currency and term.** Contabo's AI-agent grid quotes euro prices for the first 24 months, with a contract period that renews for the same length as the first term. Comparing that number to a US dollar monthly rate without converting and without accounting for the term is arithmetic that flatters nobody.

**What the fee excludes.** On IONOS, the monthly plan covers infrastructure only and external models such as GPT-4 or Claude are billed separately through your own API keys. The same split applies everywhere, SixtyNet included. The server fee is not an AI fee.

## Where SixtyNet sits against monthly-billed hosts

SixtyNet is priced per unit of RAM well above the budget agent hosts, and it is worth knowing that before you order rather than after.

| Host | 4GB tier | 8GB tier | Billing model |
| --- | --- | --- | --- |
| SixtyNet | LAX-MICRO, $400/yr (about $33/mo) | LAX-MEDIUM, $800/yr (about $67/mo) | Annual totals, discounted against list |
| CometVPS | 2 vCPU / 4GB, $14/mo | 4 cores / 8GB, $32/mo | Monthly, 6 US locations |
| LightNode | 2 vCPU / 4GB, $14.70/mo | 4 vCPU / 8GB, $27.70/mo | Monthly or hourly, 40+ locations |
| IONOS | 2 vCores / 4GB tier exists | 4 vCores / 8GB tier exists | Monthly; "from $2/mo" is not tied to a named plan |
| Contabo | — | 4 vCPU / 8GB and up | Euro pricing for the first 24 months, minimum term applies |

The gap is real. What closes it, if anything does, is what SixtyNet bundles: traffic allowances from 5TB to 40TB, DDoS protection on the LAX line, a residential egress IP on the residential line, and China Unicom AS9929 routing on the premium line. If you are running one agent that talks to the Anthropic API and nothing else, none of those four things is doing any work for you, and a $14 monthly plan will host that agent perfectly well.

If your agent drives a browser across sites that block datacenter ranges, or you need a China-friendly path, the premium is buying something the cheap hosts cannot sell you at any price.

## Six things to do before an agent runs unattended

An agent running without permission prompts on the laptop that holds your SSH keys and your client files is a bad arrangement. Move it to a server and the worst case becomes one machine you can reinstall. That only holds if you set it up this way:

1. **Run the agent as a non-root user.** A bad command then cannot rewrite the whole system.
2. **Use SSH keys, not passwords.** Turn password login off once your key works.
3. **Give the server its own credentials.** A deploy key or a fine-grained token scoped to the repos the agent needs, never your personal SSH key.
4. **Keep production secrets off the box.** Anything the agent can read, it can leak. Live database passwords and customer data belong somewhere else.
5. **Close every port you do not need.** On the residential plans 80 and 443 are already shut; on the LAX plans they are open, so decide deliberately what listens there. On the hardened AS9929 residential line, whitelist your own address first or you will lock yourself out.
6. **Have a way back.** Nothing on SixtyNet's plan grid mentions backups or snapshots, and no backup add-on is listed. Keep the code in git, keep the agent config in a dotfiles repo, and treat a rebuild as your recovery plan.

## Questions that come up before ordering

**Can I run Claude Code on a 2GB plan?** It will install and start. The trouble arrives when the agent compiles, runs a test suite or pulls a Docker image. As a cron box or a dispatcher that hands work to something else, 2GB is fine. As a build machine it is not.

**Do I need a residential IP for an AI agent?** Not for API calls to Anthropic or OpenAI, which arrive from a datacenter either way and are not screened on that basis. It matters when the agent browses: scraping-adjacent tasks, search and price checks, anything where a datacenter ASN gets blocked or served a different page.

**Will a web UI work on the residential plans?** Not on 80/443. Reach it over an SSH tunnel or an overlay network instead. Inbound webhooks still will not arrive, so a Slack- or GitHub-triggered agent belongs on the LAX line.

**Is there a refund window?** The published terms are narrow. Refunds on the AS9929 residential line are issued as site credit only. One third-party overview of SixtyNet puts the general money-back window at three days, well short of the 30 days most hosts advertise, so read the checkout page before you pay.

**Annual only?** The grid quotes annual totals. The China Unicom line mentions quarterly billing alongside the annual discount. Confirm the term at checkout.

## Which plan to buy

One agent, no inbound traffic, build-heavy work: **LAX-MICRO at $400/yr**, because it is the cheapest SixtyNet plan that clears the 4GB floor with public ports open. Two or three agents or a shared team box: **LAX-MEDIUM at $800/yr**. A scheduler, gateway or anything that just needs to stay awake: **LAX-STARTER at $200/yr**, and accept that it will not build. Agents that live on the open web and need a residential egress address: **Residential-STARTER at $260/yr**, knowing that you are buying the IP and not the specs, and that 2GB will feel tight the first time a test suite runs.

Before you pay, confirm three things on the order page: the renewal price after the discounted first term, whether any backup or snapshot option exists for your plan, and the exact refund window and its form. Those three answers change the real cost more than a core count does.

👉 [Start with the SixtyNet plan that matches your agent count](https://sixtynet.net/aff.php?aff=39)
