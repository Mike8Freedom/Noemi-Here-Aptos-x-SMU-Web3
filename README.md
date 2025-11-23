
✅ README.md 


Noemi Here — AI Self-Resilience Assistant for Founders & Builders

A lightweight, voice-first AI system that delivers daily micro-practices, resilience protocols, emotional check-ins, and burnout-prevention support.

🚀 Live Demo

Main site: https://noemihere.com

Deep Dive (ACT/CBT micro-session): https://noemihere.com/dd

Reboot Protocol (guided meditation): https://noemihere.com/r

AI-agent runs directly via the 11Labs Conversational Widget (voice-first, no login required).

🧩 Short Summary

Noemi Here is an AI-powered self-resilience assistant that helps founders, developers, creators, and startup teams maintain emotional clarity, reduce burnout, and build daily self-regulation habits through guided conversations and micro-practices.

🔥 Problem

Entrepreneurs and early-stage founders face chronic stress, emotional volatility, loneliness, decision fatigue, and burnout.
Mental-health apps suffer from low retention.
Therapy is expensive, slow, and often inaccessible.

Founders need fast, actionable, stigma-free mental-performance support — not clinical therapy.

💡 Solution — Noemi Here

A lightweight, fully web-based AI assistant that delivers:

1. Daily System Check

A 10-minute conversational practice to reset emotional clarity, organize thoughts, and improve awareness.
Live demo: https://noemihere.com

2. Reboot Protocol (Guided Meditation)

Professional audio, AI voice-over, grounding + breathing synchronization + a reflective micro-loop.
Demo: https://noemihere.com/r

3. Deep Dive — Anti-Burnout Micro-Session (ACT/CBT-inspired)

A structured 10–15 min AI-guided process for surfacing stressors and restoring clarity.
Demo: https://noemihere.com/dd

4. Feedback Loop

At the end of every session:

30-second emotional state evaluation

optional donation (“pay-what-you-want”)

suggested next practice

Zero-Friction Access

Runs directly on any device via 11Labs ConvAI widget.
No login, no onboarding friction, no downloads.

🧠 Core Mechanics (AI Session Logic)
Deep Dive — AI-Guided Micro-Session

Structured flow:

Grounding

Emotional & cognitive scan

AI detects conversational markers (stress patterns, avoidance, overwhelm, frustration)

Hypothesis generation (AI suggests what the user might be struggling with)

User chooses what resonates

Assistant runs a micro-protocol based on validated ACT/CBT structures

Strict no-harm rules:

no blame, no pathologizing

no clinical claims

always gentle, structured guidance

Documentation (internal logic)

These documents are referenced but not publicly shared in the repo.
They exist to demonstrate architecture & research logic.

Marker detection sheet (private)

Deep Dive protocol script (private)
(ACT/CBT-inspired session flow used by the assistant)

(In README we reference them, but do not expose private links for safety.)

🎧 Reboot Protocol — Guided Meditation

professional audio production

AI-generated voice

grounding + breath synchronization

nervous-system downregulation

instant desktop/mobile playback

optional donation & rating

🔮 Aptos Web3 Integration (Future Roadmap)

Noemi Here is designed to integrate with Aptos to enable:

1. Resilience Soulbound Token (SBT)

- A non-transferable token that represents:

- progress in daily self-resilience practices

- completion of protocols

- consistency scores

Use cases:

- access to exclusive programs

- team challenges & internal wellness competitions

- community matching (find peers with similar progress levels)

2. Pay-What-You-Feel Micro-Payments (Aptos token / USDC)

- Users complete a session → evaluate the impact → contribute what they feel is fair.

This model:

- reduces friction

- avoids stigma

- aligns cost with personal benefit

- makes mental-performance tools accessible

3. Optional Wallet-Based Identity

Aptos wallet = decentralized login option (no email needed).
Allows:

- private identity

- portable progress

- unlocking resilience levels

🏗 System Architecture
Frontend

1.Tilda website builder

2.Custom HTML/JS for embedded widgets, session routing, audio players

3.AI Layer

4.11Labs ConvAI

5.agent logic

6.voice pipeline

7.real-time conversation

8.Structured prompt-engineering via internal documents

9.Custom Media Layer

10.Dropbox (audio hosting)

11.Vimeo (video loops)

12.(Optional) Web3 Layer

13.Aptos wallet (identity)

14.Soulbound token issuance

15.Thirdweb Payments (future USDC micro-transactions)

🧪 Prototype Source Code
ConvAI Widget Embed
<elevenlabs-convai agent-id="agent_5101k93atcmqfjm8h2p3y5qs83r0"></elevenlabs-convai>
<script src="https://unpkg.com/@elevenlabs/convai-widget-embed" async type="text/javascript"></script>



📁 Repository Structure
/frontend
   index.html
   deep_dive.html
   reboot.html
   audio_player.js

/ai-agent
   convai-widget-snippet.txt
   logic-overview.md

/web3
   roadmap.md
   soulbound-concept.md

/media
   demo-links.md

📍 Installation & Usage

No setup required — open the demo links.

https://noemihere.com/dd
https://noemihere.com/r

For local testing:

Clone repo

Open index.html in browser

Ensure internet connection (ConvAI loads via CDN)

🗺 Roadmap

Aptos Soulbound Token prototype

Aptos micro-payment integration

Multi-day streak protocol.


Community challenges

Resilience levels for team dashboards

Long-form educational content + YouTube integration
