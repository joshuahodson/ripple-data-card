Ripple Data Card Format Specification

Version: 1.0-draft
Date: 2026-05-12
License: CC0 (Creative Commons Zero) — No Rights Reserved
Status: Public Domain Prior Art
Authors: Ripple Research — Joshua Hodson

───

Why This Exists

Your medical information belongs to you. Right now, most of it is locked behind portals, passwords, and paywalls — systems you didn't choose, run by companies you don't control, accessible only when their servers are up and your password works. When you need it most — in an emergency — those systems are the least likely to help you.

A first responder doesn't have time for your login credentials. A hospital can't check your patient portal when the power's out. Your mother's care plan shouldn't disappear because a company decided to change their app.

The Ripple Data Card Format exists because the things that matter most shouldn't depend on the things that matter least. Your allergy information shouldn't need a subscription. Your emergency contacts shouldn't need a server. Your life shouldn't depend on a company staying in business.

This specification is public domain because access to your own information is not a product. It's a right. The format itself cannot be owned, patented, or gated. Anyone can implement it. Anyone can print it. Anyone can use it to make cards for themselves, their family, or their community — for free.

Ripple Research is working to bring this to everyone. Not as a platform. Not as a service you depend on. As a standard that works without us — a tool that functions whether we exist or not. We sell convenience: printed cards, laminated kits, easy tools. The format is free. The information is yours. The card works forever.

If you're reading this and thinking "I could build this" — good. Do it. That's the point.

───

Purpose

The Ripple Data Card Format defines a standard for encoding emergency medical information on a printed card using two QR codes. The format is designed to be:

• Universally readable — no special app required for critical data
• Offline-first — the primary QR code works without internet, electricity, or any service
• Self-sovereign — the card holder owns and controls their data, not a platform or provider
• Permanently accessible — no subscription, no account, no server dependency for the lifeline data

This specification is public domain. Anyone may implement, modify, distribute, sell, or build upon it for any purpose without permission, attribution, or restriction.

───

Card Layout

A Ripple Data Card is a printed card (recommended size: credit card format, 3.375" x 2.125" / 85.6mm x 53.98mm) containing:

1. QR Code 1 (Emergency Data) — plain text, readable by any standard phone camera
2. QR Code 2 (Full Document Link) — a URL pointing to a hosted page with complete medical information
3. Human-readable text — name, date of birth, and a brief identifier visible without scanning

Front of Card

+----------------------------------+
|  [Name]                          |
|  [DOB: YYYY-MM-DD]               |
|                                  |
|  +----------+    +----------+   |
|  |   QR 1   |    |   QR 2   |   |
|  |  EMERG.  |    |   FULL   |   |
|  |   DATA   |    |   LINK   |   |
|  +----------+    +----------+   |
|                                  |
|  EMERGENCY DATA    FULL RECORD  |
|  (No app needed)   (Scan for   |
|                     details)     |
+----------------------------------+

Back of Card (optional)

• Emergency contact names and phone numbers (human-readable)
