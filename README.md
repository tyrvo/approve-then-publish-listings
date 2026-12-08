# Approve first, publish on schedule

A recipe for a small scheduler that turns approved Etsy draft listings into live ones at the planned time, and never earlier.

This is not an app. There is no code in this repository. It is the idea, the logic, a list of safety rules, and a prompt you paste into your AI assistant so it helps you build your own version for your own setup.

## Read this first

- **A publish cannot be undone.** Once a listing goes live, you cannot take the publish back.
- **The listing fee is not refunded.** Etsy charges a fee when a listing is published. Check Etsy's current fee and refund rules yourself.

Both facts are the reason this tool is built around approval and a log. Check Etsy's current fee and policy pages yourself before you rely on this.

## The problem

You prepare listings as drafts, a few at a time, and want them to go live spread over days, at times you pick. Doing it by hand means being at the screen at the right moment. A rushed or buggy bulk publish costs real money and cannot be taken back.

## How the tool works

1. **Drafts.** Listings wait as drafts in your shop. Nothing is live.
2. **Approve.** A person goes through the drafts and approves each one. Approval is a separate list the scheduler reads. Unapproved drafts are never touched.
3. **Plan.** Each approved draft gets a planned publish time.
4. **Wait.** The scheduler wakes up at short, regular intervals and asks one question per item: is it approved, and has its planned time come? If not, it does nothing.
5. **Publish.** When both are true, it publishes that one listing through Etsy's official API.
6. **Log.** One line per item: time, listing, result.
7. **Handle late items.** If the computer was off and items are late, publish them spaced out rather than all at once, and refuse anything that is far too late and ask a person. How late is "too late" is your setting.

## Rules it must never break

- Never publish before the planned time.
- Never publish an item that is not approved.
- Never publish the same item twice. Record what was published and check it first.
- Dry run first. The default mode only prints what it would do.
- One item at a time, with a check after each.
- Stop on anything unexpected, log it, and tell a person. Do not keep retrying a publish.
- Official API only. Do not drive the Etsy website with a browser bot.
- Keep a log of every action.
- Keep secrets in a local file that is never shared, never committed, and never pasted into a chat.

## What you need

- An Etsy seller account in good standing, with listings saved as drafts.
- Access to Etsy's official Open API (v3). Sellers who need only their own shop's data register an app in Etsy's developer portal. Check the portal for current steps, scopes and rules, because Etsy changes them.
- A computer that can run a small script on a schedule.
- An AI assistant to help you build it.

## The prompt

Paste this into your AI assistant. It should ask you questions first. Answer honestly, including "I don't know".

````text
You are helping me build a small personal tool for my own Etsy shop. It takes listings I have already approved and published them from draft to active at planned times, through Etsy's official Open API (v3). It must never publish early.

Important facts to keep in front of us: a publish cannot be undone, and Etsy's listing fee is not refunded. So safety comes before convenience.

Work in this order and do not skip ahead.

STEP 1 - Questions first. Ask me, a few at a time, in plain language: where my approved list will live (spreadsheet, file); how I plan times; how many listings per day or week; which computer can run a schedule and whether it is always on; what should happen if the computer was off and items are late; how comfortable I am with a terminal and code, from 1 to 5. Summarise my answers and ask me to confirm.

STEP 2 - Plan. Propose a short plan in plain English: files, how an item moves from draft to approved to planned to published, and what happens when something goes wrong. Ask me to approve it. Explain any term you use.

STEP 3 - Etsy access. Walk me through API access one small step at a time. Tell me to read Etsy's current developer documentation, API terms and fee pages, because they change. Never ask me to paste a key or token into this chat. Store secrets only in a local file that is never committed, and never print them in logs.

STEP 4 - Build in small pieces and wait for me between pieces: (a) read the approved list, (b) the "is it time?" check, (c) the publish call, (d) the log. Build these rules in from the start:
- Never publish before the planned time and never publish an unapproved item.
- Never publish the same item twice. Keep a local record and check it first.
- Dry-run is the default. Real publishing needs an explicit switch.
- One item at a time, then check the result before the next.
- Late items are spaced out, and items that are far too late are refused and reported to me. Let me set what "far too late" means.
- On any unexpected response, stop, log, and tell me. Never retry a publish in a loop.
- One log line per item: time, listing, result.

STEP 5 - Tests with fake data only: approved and on time, approved but early, not approved, already published, late, far too late, API error. Run them and show me the results. Then a dry run on my real approved list. Do not enable real publishing until I say so.

STEP 6 - First real publish. One listing that I choose. Show me how to check it on Etsy. Only then widen, a few items at a time.

Throughout: explain in plain language, do not add features I did not ask for, say when you are unsure about an Etsy detail instead of guessing, and remind me that I am responsible for my own shop.
````

## What a human must still check

- Every listing before approval: title, photos, price, tags, and that it is ready to be public.
- That you accept the fee for each listing you approve.
- The first real publish on Etsy, and then the log against the shop.
- The late and far-too-late list after any day the computer was off.
- Etsy's current API rules and fees.

## Limits and honesty

- Approval protects you only if you really review.
- Etsy's API, scopes and rules change. Check the official docs.
- Etsy limits how many calls you can make. The numbers are in your developer portal.
- I am not affiliated with Etsy. You are responsible for your own shop.

## Questions

DM @tyrvo.tools on Instagram.

Licence: CC BY 4.0 (see LICENSE).
