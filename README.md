<div align="center">

```
   ██╗      █████╗ ███╗   ██╗██████╗ ███████╗
   ██║     ██╔══██╗████╗  ██║██╔══██╗██╔════╝
   ██║     ███████║██╔██╗ ██║██║  ██║███████╗
   ██║     ██╔══██║██║╚██╗██║██║  ██║╚════██║
   ███████╗██║  ██║██║ ╚████║██████╔╝███████║
   ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝╚═════╝ ╚══════╝
```

# Web3 Marketing Sites Collection

#### Production landings for Web3 products. Conversion, brand, and motion.

[![Status](https://img.shields.io/badge/status-shipped-b9ff66?style=for-the-badge&labelColor=060607)](#)
[![Role](https://img.shields.io/badge/role-Frontend%20Engineer-b9ff66?style=for-the-badge&labelColor=060607)](#)
[![Stack](https://img.shields.io/badge/stack-Next.js%20·%20Nuxt%20·%20Tailwind-ededed?style=for-the-badge&labelColor=060607)](#)
[![Code](https://img.shields.io/badge/code-private-1f1f24?style=for-the-badge&labelColor=060607)](#)

</div>

---

> **TL;DR** — A collection of production marketing surfaces for Web3
> products. Brand, conversion, motion — done as production frontend, not
> static comps.

---

## Overview

Marketing surfaces for the products and ecosystems I've shipped. Built
with the same engineering discipline as the products themselves — design
tokens, motion, accessibility, performance.

> This repository documents the work. Each site's implementation is private.

---

## My Role

> **Frontend Engineer.** Architecture, motion, brand fidelity.

- Frontend architecture
- Design system + tokens
- Motion design (Framer Motion)
- Performance budget enforcement

---

## Sites in the Collection

| Site | What it is |
|---|---|
| **Launchpad Landing v3** | Latest brand surface for the [launchpad](https://github.com/eldardzh/multichain-launchpad) |
| **Launchpad Landing v2** | Prior generation |
| **Launchpad Landing v1** | Original launch surface |
| **Product Landing** | High-conversion product landing |
| **Pre-launch Splash** | Pre-launch teaser with waitlist capture |
| **Wagmi-based dApp Frontend** | Wallet-connected dApp on wagmi + viem |

---

## Capabilities

- **Design tokens + theme** as first-class artifacts
- **Motion design** with Framer Motion / GSAP where it matters
- **Performance budget** — Lighthouse 95+ baseline
- **Accessible by default** — keyboard, focus, contrast, motion-reduce

---

## Architectural Decisions & Tradeoffs

### 1. Tokens before screens

Design tokens (color, type, spacing, motion) are defined and locked
**before** any screen is built. Result: visual consistency is a property
of the system, not a check.

### 2. Motion serves meaning

Motion communicates causality and hierarchy. It is not decoration. Pages
without motion intent get static.

### 3. Performance budget enforced, not aspired to

Lighthouse 95+ on production. If a feature can't fit, the feature is
reshaped — not the budget.

---

## Engineering Invariants

- **Never** ship without `prefers-reduced-motion` support
- **Never** ship below the perf budget without a documented exception
- **Never** ship a brand surface that conflicts with the locked design tokens

---

## Related Public Documents

- [`multichain-launchpad`](https://github.com/eldardzh/multichain-launchpad) — the product the launchpad landings front

---

<div align="center">

#### **Contact**
[**eldardzh.com**](https://eldardzh.com) · [**@EldarDissmay**](https://x.com/EldarDissmay) · **dissmay21@gmail.com**

<sub>© 2026 · Eldar D.</sub>

</div>
