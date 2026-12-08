# Dia architecture case study

An architecture write-up of **Dia**, a private voice assistant across laptop, Android and iPhone, built by [Devendra Pandya](https://www.linkedin.com/in/devendra-pandya) in Nov–Dec 2026.

**Read it here: https://devendrapandya.github.io/dia-architecture/**

It covers:

- the system: three clients, one encrypted server, two models and a sandboxed coding-job container
- model routing between an open model on zero-retention hosts and Claude, including the rule that moves topics to Claude when the open model falls short
- the voice pipeline: on-device wake word, local Whisper, CAM++ voiceprints and trust tiers
- the security model: field-level AES-256-GCM, an HMAC audit chain, prompt-injection handling and approval cards
- the self-deploy pipeline with automatic rollback

The source code of Dia itself is private; this repository holds only the case study page.
