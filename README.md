# SawerShield — Private Creator Tips on AnomaPay

**BNB Chain Privacy Hackathon · AnomaPay Track ("Onchain Privacy Made Easy")**

🌐 Live demo: https://iisdolken.github.io/sawershield/ · 🎬 Pitch video: see X post

"Sawer" is the Indonesian word for tipping a performer. Millions of Southeast Asian
creators receive live-stream tips — but a normal wallet tip exposes the fan's balance,
history and counterparties to anyone with a block explorer, forever.

SawerShield turns AnomaPay shielded transfers into a one-link tipping experience:

- **Tip link generator** — creator name, suggested amount, network → shareable link,
  with a plain-language privacy preview (what's hidden, who sees what).
- **Public vs shielded comparison** — the exact data leak of a public tip, side by side
  with what a shielded tip reveals (nothing but a valid ZK proof).
- **Private bill-splitting** — one atomic shielded transaction, many receivers,
  via the SDK's multi-receiver `addReceiver` flow.
- **Guided Mint → Transfer → Burn simulator** — the AnomaPay lifecycle in three steps.
- **Confidentiality design table** — what stays private, who can see it, how anyone
  can verify the rules (ZK proofs checked by the Protocol Adapter contract).

## Status / honesty note

This repository is an interactive demo + integration plan. The page simulates the flow;
no real funds move. Production wiring uses `@anomaorg/anoma-app-sdk`
(TransferBuilder / ParametersDraftResolver / PayloadBuilder / TransferBackendClient)
on BNB Smart Chain with USDT — see the integration section in `index.html`.

## Run

Open `index.html` in any browser. No build step, no dependencies.

## Roadmap

1. ✅ Interactive demo (this repo)
2. SDK wiring on BNB Smart Chain (USDT shielded tips end-to-end)
3. Stream overlay alerts — name + message, never amount or wallet
4. Recurring supporter subscriptions via shielded transfers
5. Creator payout batches (multi-receiver) for communities/DAOs

## Why confidentiality is the product

If tips were public: fans get profiled and targeted, creator income becomes public
knowledge, and tipping stops feeling like cash. Shielded transfers keep the social
warmth of sawer with the privacy of handing someone banknotes.
