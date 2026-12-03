# Project Context — VyaparVaani with Gemini Live

**Hackathon:** Hack2skill "Build with Google Gemini" (PS 02: Voice-Driven Agentic Workflow Automation)  
**Repository:** https://github.com/NandaniRamoliya/vyaparvani-with-gemini  
**Team:** Nandani Ramoliya (Surat, Gujarat)

---

## 1. Overview

**VyaparVaani** is a voice-driven agentic khata (shop credit / *udhar*) and collection assistant for Indian kirana, cloth, hardware, and wholesale shops.

- **Native Audio-to-Audio (Gemini Live API):** Uses `google-genai` (`gemini-3.8-live`) over an authenticated FastAPI WebSocket (`/ws/live`) paired with browser `AudioWorklet` (16 kHz PCM capture, 24 kHz PCM gapless playback, instant barge-in interruption).
- **10 Backend Tools & Safety Guardrails:** `find_customer`, `propose_udhar`, `propose_payment`, `settle_balance`, `confirm_transaction`, `undo_last`, `list_dues`, `list_customers`, `get_today_summary`, and `send_reminder`.
- **Human-in-the-Loop & Exceptions:** Ambiguous regional names, low-confidence noisy input, duplicate entries within a short window, and large udhar (≥ ₹5,000) are held in `pending_approvals`; confirmed large udhar triggers tamper-evident SHA-256 **Customer Voice Proof**.
- **Collection Rails:** 1-tap WhatsApp reminders (`wa.me`) carrying a private customer khata link (`#/k/<token>`) with a **Pay by UPI** (`upi://pay`) button.
- **Zero-Key Fallback:** The underlying deterministic rule-based Indic parser + Web Speech API remains built in as **Classic Fallback** mode when offline or without `GEMINI_API_KEY`.

## 2. Attribution & Scope

This repository combines VyaparVaani's multi-shop SQLite-per-shop ledger, UPI/WhatsApp collection, and voice-signature infrastructure with a newly built **Gemini Live API** native audio agentic layer (`live_gemini.py`, `live_tools.py`, `live_metrics.py`, `routers/live.py`, `useGeminiLive.ts`, `pcm-processor.js`, `WorkflowPanel.tsx`, telemetry, and Live test suite).

## 3. Verification & Docs

- **Automated tests:** `cd backend && python -m pytest -q` (169 tests passing).
- **Guides:** [README](../README.md) · [Architecture](ARCHITECTURE.md) · [API](API.md) · [Demo Script](../DEMO_SCRIPT.md) · [Submission Kit](../submission/HACK2SKILL_IDEA_SUBMISSION.md) · [Pitch Deck](../submission/VyaparVaani_GeminiLive_Deck.pdf)
