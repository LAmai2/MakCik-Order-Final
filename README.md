# MakCik Order

**Chat to kitchen, without the chaos.** An AI order assistant for small Malaysian food sellers.

Built by **Team 404 Sleep Not Found (MY-43)** at the ATOX × TAMAPUSC Malaysia AI Hackathon 2026 · Track: SMEs & Cross-Border Commerce

Try the bot: **[t.me/makcik_order_404_bot](https://t.me/makcik_order_404_bot)**

---

## The problem

Small food stalls take pre-orders in one long WhatsApp chat: Malay, English and Chinese mixed together, short forms ("2 NL tapau"), voice notes, changes and cancellations, all while the seller is cooking. Orders get missed and totals are added up by hand.

On 5 Dec 2026 we spoke with 6 market stalls; 5 were interested.

## What MakCik Order does

1. The seller forwards order messages, or sends a chat screenshot, a voice note or a WhatsApp chat export to the Telegram bot.
2. The seller types `/summary`.
3. The bot replies with:
   - orders sorted by pickup time, with changes applied and cancellations removed
   - unclear orders flagged, not guessed
   - a kitchen list of what to cook, and the total
   - a ready reply for each customer in their own language (BM, English, 中文)
4. `/export` gives the day's orders as an Excel-ready CSV.

**AI understands, code calculates:** Google Gemini reads the messages, pictures and voice notes; plain Python calculates every price from the stall's own menu.

## Repository structure

| Folder | What it is |
|---|---|
| [`order-bot/`](order-bot/) | The Telegram bot (Python, Gemini API). Setup steps are in its README. |
| [`website/`](website/) | The MakCik Order web page (HTML). See its README. |

## Quick start (bot)

```bash
cd order-bot
pip install -r requirements.txt
# copy .env.example to .env and add your Telegram bot token and Gemini API key
python bot.py
```

Then in Telegram: `/sample` → `/summary` → `/export`.

## Test results (5–6 Dec 2026, demo data)

- 8 chat messages from one screenshot + 1 voice note → **7/7 customers handled correctly** (5 confirmed, 1 cancelled, 1 flagged)
- Every total checked by hand: **RM 71.00**

## Team

- You Jun Long – field research, business case, pitch
- Saw Li Ann – Telegram bot, Gemini AI integration, testing
- Peter Siow – UI/UX, website, development

## Credits and disclosure

Built 4–6 Dec 2026 during the hackathon; no code existed before. Uses Google Gemini API, python-telegram-bot (LGPL-3.0), Google Gen AI SDK (Apache-2.0) and python-dotenv (BSD-3-Clause). AI assistants (Claude, ChatGPT) helped with code, slides and demo assets. Sample chats, menu and voice note are demo data. API keys are never committed.
