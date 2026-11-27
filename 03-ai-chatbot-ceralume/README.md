# Project 03: AI Chatbot for a Small Business (CeraLume)

A no-code customer-support chatbot for **CeraLume**, a fictional skincare brand, built on **Voiceflow** with **Gemini 3 Flash**. It answers only from its own knowledge base, understands English and Roman Urdu, and hands off to a support email when it doesn't know.

## What the bot does

- Answers questions about four products (gel cleanser, niacinamide serum, ceramide gel-moisturizer, tinted mineral sunscreen): usage, skin types, prices, delivery and returns
- Never makes up prices, discounts or guarantees
- Gives no medical, legal or financial advice (refers to a dermatologist and the support email)
- Does not claim to track orders, since it has no access to them

## Files

| File | Description |
|---|---|
| [demo-recording.mp4](demo-recording.mp4) | Screen recording of the bot (about 2 min) |
| [flow-diagram.png](flow-diagram.png) | Conversation flow |
| [knowledge-base.pdf](knowledge-base.pdf) | Question and answer content the bot uses |
| [testing-logs.pdf](testing-logs.pdf) | Full chat logs from 5 testers |
| [failure-analysis.pdf](failure-analysis.pdf) | 8 problems found, the fix for each, and re-test results |
| [evidence/before-after.pdf](evidence/before-after.pdf) | Before and after screenshots of the fixes |
| [handover.pdf](handover.pdf) | How the bot is built and how to update it without code |



## Testing and results

- Tested with **5 testers** (anonymized in the logs)
- Testing exposed **8 problems**, mostly gaps in the knowledge base (missing usage steps, missing ingredient information) plus one guardrail issue where the bot restated a shipping policy inconsistently
- All 8 fixes were published as version v1.01 and re-tested: **7 fully fixed, 1 partly fixed** (reply length for general questions)
- What worked well: medical questions were always refused correctly, Roman Urdu was understood every time, and prices and the return policy were always correct
  https://github.com/user-attachments/assets/1ea9459f-4285-4508-999f-deaf143eba0a


## Limitations

- Re-test was a single chat of six messages because of the free plan's credit limit; a second round with new testers would be needed
- Ingredients: only key ingredients are listed, not full ingredient lists
- Reply length for broad questions could still be shorter
- The free plan's credit does not renew, so a paid plan would be needed for real customer use

## Live bot

Available on request.

## Author

Zara Naseer · The Sky Gen AI Internship Program · November 2026
