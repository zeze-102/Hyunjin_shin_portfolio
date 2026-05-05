---
title: Will it fit, will it look right?
subtitle: A 3D simulation that lets users place LG home appliances in their own space
year: 2025
period: May 2025 – November 2025
role: UX Planning & Design
company: Right Brain
client: LGE.com (LG Electronics)
tags:
  - AI/UX
  - 3D Simulation
  - E-commerce
  - Spatial UX
order: 1
---

# Will it fit, will it look *right*?

*A 3D simulation that lets users place LG home appliances in their own space*

## Period
May 2025 – November 2025

## Role
UX Planning & Design

## Key Responsibilities
- Defined service concept and UX strategy
- Designed user flows and 3D placement interactions
- Led client communication with LGE and LG CNS

## Outcome
- Design implemented in production service
- Sparked follow-up research on generative AI uncertainty (HCI Korea 2026 Poster)

---

## Introduction

"Will this refrigerator look right in our home?"  
"Will this TV actually fit our living room?"

Customers facing a major appliance purchase hesitate between two questions — the aesthetic one (does it match?) and the dimensional one (does it fit?). Online photos and spec sheets can't answer either well, and since major appliances stay with us for ten years on average, the hesitation is rational.

LGE.com set out to address this through 3D simulation. Users photograph their space, AI converts it into a 3D environment, and LG home appliances appear as 3D objects to be rotated, moved, and arranged. I led UX planning and design end-to-end.

## Challenge

The initial design challenge was clear: help users confirm "fit" and "look" themselves before purchase, without making the simulation feel like a complicated procedure. The interface had to answer two distinct questions at once — the aesthetic and the dimensional.

## Process

### Easy and Fun — keeping the entry simple

Behind the scenes, the system handled complex 3D analysis. But the user-facing experience was reduced to two actions: **Capture. Place.** Capture conditions (visible ceiling, floor coverage, tilt range) were translated from rules-as-text into **real-time feedback inside the camera viewfinder.**

![Capture. Place.](../../images/projects/01-ai-3d-space/easyandfun.png)

### Designing the Fit interface

3D placement is visually engaging, but for appliances, "does it fit?" matters more than "does it look nice?" I designed rotation and movement interactions on 3D objects, paired with spatial cues that let users sense how much volume an appliance would actually occupy.

### A flow that invites trying again

Placement is rarely a one-shot decision. Users needed to try multiple combinations to discover what truly matched. The flow had to feel light enough to try and re-try without procedural weight.

## Outcome

The design was implemented in the live LGE.com service, addressing both the aesthetic and dimensional questions that drive purchase hesitation.

---

## What this project opened

But the project did not end neatly.

Generative AI's process of converting space to 3D involves structural uncertainty. The same photo can yield different results depending on lighting and angle, and object compositing often leaves subtle awkwardness. As a UX designer, I tried to address this by giving users multiple attempts to converge on results they wanted. But honestly — **I did not fully solve AI uncertainty within the UX flow itself.**

The question — *"what should the UX process look like when the underlying technology is fundamentally imperfect?"* — could not be answered through a single project's design decisions. So it moved into research (HCI Korea 2026 Poster).

![An AI–UX Design Process for Generative Image AI](../../images/projects/01-ai-3d-space/AI_uncertainty.png)

---

## Takeaway

User hesitation often hides two distinct kinds of questions — aesthetic and dimensional. Designing for only one leaves the work incomplete.

And **there are problems a designer can solve within a project, and problems that cannot be solved there.** Issues like AI uncertainty, embedded deeply in the structure of the technology, are not resolved through individual UX decisions. They require revisiting the design process itself — a direction now leading me toward PhD work.
