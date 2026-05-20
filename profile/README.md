# Ambisphere

**Ambient runtime and entity framework for agentic, local-first, and operational software.**

Modern systems are increasingly agentic, asynchronous, and operationally complex. Dashboards, notifications, log streams, and chat windows do not scale gracefully as software becomes more autonomous, persistent, and context-aware. Ambisphere explores a different interaction layer: persistent, lightweight entities that make state legible without demanding attention.

The project is at concept stage. The primary output today is specs, research notes, and proposals — code follows once a spec has cleared review.

## Principles

- **Renderer-agnostic.** Sprites, vector, 3D, native widgets — all pluggable.
- **Persona-agnostic.** Mascots and assistants are one optional projection, not a built-in concept.
- **Domain-agnostic.** Storytelling, CI/CD, observability, accessibility, education — all first-class.
- **Local-first and daemon-oriented.** Cloud dependence is opt-in and explicit.
- **No transport, AI, or framework lock-in.** Every substrate is decoupled.
- **Specs before code.** Architectural choices land as specs first.
- **Glanceable over interruptive.** Entities exist to make state legible, not to demand attention.

## Projects

### [`runtime`](https://github.com/ambisphere/runtime)

The core ambient runtime — persistent entity state, semantic event ingestion, state reduction, attention routing, renderer abstraction. Concept/RFP stage; specs and research notes live alongside the runtime as it takes shape.

→ [Vision](https://github.com/ambisphere/runtime/blob/main/specs/VISION.md) · [RFP](https://github.com/ambisphere/runtime/blob/main/RFP.md) · [SRS](https://github.com/ambisphere/runtime/blob/main/specs/SRS.md)

<!-- More projects will pin here as they are cut: renderer SDKs, framework bindings, reference entities, hatch-style authoring skills. -->

## What this org is not building

A rendering standard. A transport protocol. A mandatory AI stack. A personality system. A centralized cloud platform. A companion product. A VTuber framework. A game engine. A chatbot platform.

## Contributing

Propose, review, and refine in the relevant repo's specs and issues. The runtime's [Request for Proposals](https://github.com/ambisphere/runtime/blob/main/RFP.md) lists the open areas of exploration; new contributors usually start there.
