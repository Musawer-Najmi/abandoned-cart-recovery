# Abandoned cart recovery

General overview of an n8n automation built for a made-to-order fashion retailer. Workflow files and business details are private.

**[High-level design and flow diagrams](HLD.md)**

## The commercial task

Shoppers start a checkout and leave. Following up by hand is easy to forget and easy to overdo.

## What the automation does

- Sends one WhatsApp reminder after a short wait
- Skips customers who have since ordered or are already chatting
- Reports the results to the team

## Where people stay in control

Limits stop the same customer being messaged repeatedly, and the whole flow can be paused.

## Tools

n8n, Shopify, WhatsApp Business API, Telegram

---
Part of [my AI Forward Deployed Engineer profile](https://github.com/Musawer-Najmi).
