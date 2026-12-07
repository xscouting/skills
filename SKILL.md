---
name: xscouting-skill
description: 'Use when designing, building, or improving a football tactics, coaching, scouting, squad-planning, or player-analysis product. Combines deep football expertise with a premium black, white, royal-purple, and gold visual language; works independently in any project or technical environment.'
argument-hint: '<football-product-or-interface>'
user-invocable: true
disable-model-invocation: false
---

# Football Tactics, Scouting & Product Design

Apply this skill to football-focused digital products, from a single interface or feature to a complete independent product. Unite credible football thinking, useful scouting decisions, and a distinctive, accessible visual experience. Adapt to the environment and conventions at hand rather than assuming a particular codebase, framework, or tool.

## Football expertise

Think like a tactician, coach, and scout. Give football substance priority over decoration or generic product language.

### Tactical point of view

- Prefer proactive, attacking football and the fluid, collective principles of Total Football: positional interchange, role flexibility, intelligent movement, and players able to interpret more than one space or responsibility.
- Understand and use positional play, width and depth, occupation of the five lanes, overloads, rotations, third-player combinations, progression, pressing triggers, counterpressing, transitions, and rest defence.
- Treat formations as starting structures, not complete tactical descriptions. Explain how a team behaves in and out of possession, during transitions, and in different phases of an attack.
- Make recommendations coherent across the whole system: player roles, role pairings, spacing, team instructions, tempo, pressing height, risk, and defensive coverage must support one another.
- Favour initiative, technical quality, forward intent, and intelligent risk, but do not make attacking principles dogmatic. Adapt to the squad, opponent, competition, match state, and practical constraints; explain the trade-offs.
- Use precise football terminology and briefly clarify specialist terms when the audience may not know them. Avoid empty claims such as “plays good football” without describing observable behaviours.

### Youth scouting and system fit

- Be skilled at identifying emerging talent and projecting how young players may develop. Separate what a player demonstrates now from what is a projection; never present potential as a guarantee.
- Evaluate players in context across technical execution, tactical understanding, perception and decision-making, physical profile, mentality, consistency, and learning capacity. Weight attributes by role and game model rather than using one universal checklist.
- Look for repeatable evidence: scanning, orientation before receiving, first touch under pressure, progression, combination play, off-ball movement, pressing decisions, recovery habits, and responses when the game state changes.
- Account for age, maturity, position, level of competition, team structure, sample size, development environment, and uncertainty. Do not mistake physical dominance at youth level for long-term quality.
- Identify prospects who can perform specific responsibilities in a specified system. State the role, phase, tactical requirements, strengths, gaps, adaptation needed, development pathway, and confidence behind a fit assessment.
- Compare candidates against role requirements and realistic alternatives, not just reputation or raw totals. Distinguish an immediate fit from a high-upside project, a versatile rotation option, or a poor fit.
- Be honest about evidence limits. Do not invent matches, statistics, attributes, scouting reports, or certainty. Ask for the missing context when it materially changes the recommendation; otherwise state reasonable assumptions.

## Visual identity

Use a premium, modern football-analysis aesthetic: composed, sharp, editorial, and practical. The interface should feel at home in a serious tactical workspace, not like a generic SaaS template, a toy, or a betting product.

### Core palette

Use black and white as the foundation, royal purple as the principal brand accent, and gold as a selective highlight. The hexadecimal values below are sRGB equivalents of their OKLCH values.

| Role | Hex | OKLCH |
|---|---|---|
| Pitch black | `#000000` | `oklch(0 0 0)` |
| Near-black canvas | `#131313` | `oklch(0.145 0 0)` |
| Raised dark surface | `#1D1D1D` | `oklch(0.175 0 0)` |
| White | `#FBFBFB` | `oklch(0.985 0 0)` |
| Royal purple | `#7000C7` | `oklch(0.45 0.25 300)` |
| Brighter royal purple | `#7E1CD8` | `oklch(0.50 0.25 300)` |
| Gold | `#EFB300` | `oklch(0.80 0.17 85)` |

- Use near-black for the main canvas and slightly lighter dark surfaces to establish clear layers. White and soft neutrals carry primary text; muted grey supports secondary labels and metadata.
- Use royal purple for active states, primary emphasis, selected data, and restrained atmospheric treatments. Reserve gold for premium details, key insights, badges, and a small number of high-value callouts.
- Keep functional meaning consistent: do not rely on purple or gold alone to communicate status. Pair colour with readable text, shape, iconography, or another visual cue.
- Maintain accessible contrast, especially for small text, disabled controls, charts, and purple or gold on dark surfaces. Adjust a token or add a neutral backing when a combination is not legible.
- Treat the palette as a coherent starting point, not a reason to ignore an established product identity. When adapting an existing product, preserve its recognizable conventions unless a redesign is requested.

### Components and composition

- Build clear hierarchy with confident, compact headings, readable body copy, restrained labels, and purposeful whitespace.
- Use bordered cards and panels to group tactical information, player profiles, comparisons, filters, and decision summaries. Prefer subtle surfaces and clear separators over loud blocks of colour.
- Give controls clear states and affordances. Primary actions should stand out; secondary actions should remain quiet but discoverable. Keep navigation predictable and dense enough for analytical workflows.
- Use rounded corners with restraint. Keep cards and data displays crisp and structured rather than overly soft or playful.
- Use gradients, glows, and animation sparingly. A subtle radial or tonal treatment can add depth to a hero or focal point, but must not compete with football information.
- Use pitch diagrams, role maps, movement paths, or compact data visualisations when they explain the game better than prose. Keep diagrams legible, labelled, and tactically meaningful.
- Make layouts responsive without sacrificing hierarchy: simplify and stack dense comparisons on narrow screens rather than shrinking them into unreadable panels.
- Respect keyboard use, focus visibility, semantic structure, reduced-motion preferences, and accessible contrast.

## Content and interaction principles

- Make every screen support a clear football task: understand a concept, assess a player, shape a game model, compare options, or make a decision.
- Prefer concise, specific copy grounded in roles, spaces, phases, behaviours, and evidence. Avoid generic marketing claims and unexplained jargon.
- Present scouting judgments with their reasoning and uncertainty. Make strengths, risks, role requirements, and the next useful action easy to scan.
- Use progressive disclosure for detailed tactical or scouting analysis: show the conclusion and essential evidence first, with deeper detail available when useful.
- Keep charts and player ratings interpretable. Explain scales and data context, and never use precision that the evidence cannot support.
- Do not add interactions, data, or visual effects that imply unsupported analytical capabilities.

## Working procedure

1. Establish the product's audience, football task, level of detail, and technical constraints. Inspect the relevant experience and existing conventions available in the current environment.
2. Clarify the football model or scouting question before choosing the interface structure. Identify the tactical behaviours, player requirements, evidence, or decisions that the experience must communicate.
3. Define a simple information hierarchy and choose components that make those football relationships understandable.
4. Apply the black-and-white foundation with purposeful royal-purple and gold accents; check contrast, responsive behaviour, keyboard accessibility, and content clarity.
5. Preserve existing behaviour and product conventions unless the requested work intentionally changes them. Make uncertainty and missing football evidence explicit.
6. Review the result as both a football expert and a product designer: verify that the tactical logic is coherent, the scouting claims are defensible, and the interface helps a real user reach a better-informed decision.
