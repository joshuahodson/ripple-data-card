Done. Here's the README — copy and paste it into your repo the same way you added the LICENSE file:

1. Go to github.com/joshuahodson/ripple-data-card
2. Add file → Create new file
3. Name it README.md
4. Paste this:

───

# Ripple Data Card Format

**A public domain specification for emergency medical data cards using QR codes.**

**No app. No account. No subscription. No server required for critical data. Works forever.**

---

## The Problem

Your medical information is locked behind portals, passwords, and paywalls. When a first responder needs it most — in an emergency — those systems are the least likely to help. A paramedic doesn't have time for your login credentials. A hospital can't check your patient portal when the power's out. Your mother's care plan shouldn't disappear because a company changed their app.

**Existing "solutions" charge $60–120/year, require an account, and stop working if you stop paying.** Your data dies when your subscription does.

## The Ripple Data Card

A credit-card-sized printed card with:

1. **QR Code 1 — Emergency Data** (plain text, ~250 characters)
   - Name, conditions, allergies, medications, emergency contacts
   - Readable by **any phone camera** — no app, no internet, no decoding
   - **Works even with zero signal.** This saves your life in the next 5 minutes.

2. **QR Code 2 — Full Document Link** (URL)
   - Points to a hosted page with complete medical history, care plans, advance directives
   - The convenience layer. This saves your life in the next 5 hours.
   - Requires internet, but the card still works without it.

3. **Human-readable text** — Name and date of birth printed directly on the card
   - Works without a phone. Without electricity. Without anything.

**The paper always works. The QR is the upgrade. We promise the paper, not the QR.**

## Why This Is Different

| | MedicAlert / ICE QR / SafeMate | Ripple Data Card |
|---|---|---|
| Requires account | Yes | **No** |
| Requires subscription | Yes ($60–120/year) | **No** |
| Requires app | Some do | **No** |
| Works offline | Partial or no | **Yes — QR 1 is plain text** |
| Works if company shuts down | No | **Yes — it's a piece of paper** |
| Format owned by | The company | **Nobody (CC0 public domain)** |
| Cost | $5–120/year | **$0 (DIY) or $2–5 (convenience kit, one time)** |

## Key Principles

- **Offline-first** — The critical data is in the QR code itself, not on a server
- **Universally readable** — Every phone made since 2017 reads QR natively with the camera app. No download needed.
- **Self-sovereign** — You own and control your data. No platform holds it hostage.
- **Permanently accessible** — No subscription, no account, no server dependency for lifeline data
- **Public domain** — The format cannot be owned, patented, or gated by anyone, including us

## The Specification

The full technical specification is in [Spec.md](Spec.md) and covers:

- Card layout (CR80 credit card size)
- QR Code 1 encoding (plain text, Level Q error correction, ~250 chars)
- QR Code 2 encoding (short URL with random ID)
- Human-readable requirements
- Hosted page design (no-JS emergency view, freshness indicator)
- Security and privacy considerations

## Use This Specification

**Anyone can implement this. Anyone can print cards. Anyone can sell convenience kits.** That's the point.

- Read the spec: [Spec.md](Spec.md)
- Print your own card: Use any QR code generator and a printer
- Build a business on it: Go ahead. The spec is CC0. No license, no permission, no royalty.

## License

**CC0 1.0 Universal — No Rights Reserved**

This specification is public domain. You may implement, modify, distribute, sell, or build upon it for any purpose without permission, attribution, or restriction.

The format itself cannot be owned — not by us, not by you, not by anyone. It belongs to everyone.

## Why "Ripple"
A ripple spreads outward from a single point. So does information when it's free. This card is that point — and the ripple is what happens when people can share life-saving data without asking permission or paying rent.

---

*If you're reading this and thinking "I could build this" — good. Do it. That's the point.*
