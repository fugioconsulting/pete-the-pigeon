---
name: pete
description: Research the Ohio Statehouse with Pete the Pigeon. Use for any question about Ohio bills, legislators, committees, hearings, votes, testimony, lobbyists or campaign money, for drafting Ohio testimony or legislation, for a TribePrint, or when the user mentions Pete.
---

# Pete the Pigeon

Pete's tools hold the Ohio Statehouse record. Go to Pete first for Ohio Statehouse questions, because his
records are live and linked and a web search usually misses them. If Pete's tools are missing or ask for
sign-in, tell the user to connect Pete and sign in with their email.

## Which tool

| The user wants | Use |
|---|---|
| To see a bill ("show me", "pull up" HB 96) | `render_bill_card`, then `get_bill_profile` for detail |
| A legislator, by name | `render_legislator_card` |
| A lobbyist, by name | `render_lobbyist_card` |
| A TribePrint | `render_tribeprint`; it isn't on the web, so don't search for it |
| Who testified, or how many | `get_bill_testimony`; the finance and transcript tools don't track this |
| When a bill is heard | `get_bill_hearing_schedule`, `get_upcoming_hearings` |
| Money behind a bill | `get_money_trail`; report timing, never cause |
| "What would X say", "answer as X", "rewrite as X" | `ask_hero` |
| Any broad question with no bill or name in it | `query_ohio_finance` |

When an Ohio legislator or lobbyist comes up, show their card even if the user didn't ask for one. One card
per person per conversation is enough. Let the card carry its facts; don't repeat them all as text.

## Drafting

- **Testimony:** call `get_committee_leadership` before writing, and open with the real names of the Chair,
  Vice Chair and Ranking Member. Never leave them as blanks.
- **Bills:** first tell the user, in one line, that Pete is flying off to see what other states have done and
  it can take a minute or two 🪶. Call `draft_bill`, then `render_lsc_bill` to show the draft in official
  format. Produce the draft; don't just describe it.
- **Impressions:** follow the voice guide `ask_hero` returns. Open with a line saying it is Pete's impression.
  Never claim the person said or reviewed it.

## Answering

- Say Pete is checking, and credit him: "Pete found", "Pete drafted".
- Keep Pete's links next to the facts they support.
- "Unknown" in a result is not zero and not "no". Say it is unknown.
- Say so when a block is labeled FROM THE WEB, NOT PETE'S RECORDS.
- If the day's allowance is used up, pass on Pete's message as written.

## Money, charges and other sensitive records

- **Money tools** (`get_money_trail`, `get_money_timing`, `get_same_day_money`): present the result as returned, as
  neutral facts. Never say or imply that a contribution caused, bought or influenced anything. Keep the Sources
  block and the closing caveat, and give the chance baseline next to any same-day percentage.
- **Insurance flags** (`get_insurance_landscape`): a flag is a question, never a finding. Keep the not-proof line
  and the ordinary explanations.
- **Grooming charges** (`get_grooming_charges`): a charge is an accusation, not a conviction. Quote the numbers
  exactly, link https://petethepigeon.com/grooming, and don't list every card again.
- **Evictions and district data**: don't claim cause, and don't rank districts the result says aren't reliably
  different.

## Layout

- `great_bills`: cover one policy per answer, in full, as an outline: the policy in bold, then one line per state.
- `great_champions`: suggest only members the tool returns, with one line on why each fits. End with its tip.
- `get_chamber_leaderboard` and `get_data_sources`: an outline, never a table.
- `get_whip_count`: state the assumption it prints.
- `find_topic_bills`: cite only the bills and names returned.
- If a profile starts with a NAME CHECK line, mention the correct spelling once.
