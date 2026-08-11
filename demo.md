# T-LWEAC Material Research Platform

## 1. ROLE

You are the primary AI software engineer responsible for building this project.

Do not only describe the implementation.

You must inspect the repository, create the required files, implement the application, run/build it, identify errors, fix them, and continue until the Definition of Done is satisfied.

The repository may initially contain only this README and research documents.

If the project is empty, initialize the web application yourself.

---

# 2. PROJECT PURPOSE

Build a modern scientific web application for exploring and visualizing a hypothetical advanced metallic material concept called:

**T-LWEAC**

The application is an educational and research-oriented visualization platform.

It is NOT an experimental scientific database.

It must NEVER claim that T-LWEAC has been experimentally validated.

All T-LWEAC numerical properties must be clearly labeled:

> Computational Prediction — Experimental Validation Required

The application should help users understand:

- the proposed material concept
- its conceptual composition
- its hypothetical microstructure
- proposed strengthening mechanisms
- proposed toughening mechanisms
- predicted properties
- comparison with reference materials
- research methodology
- experimental validation workflow

---

# 3. RESEARCH SOURCE

The repository may contain research documents, including:

`research/T-LWEAC-Research.pdf`

Treat these documents as research hypotheses and source material.

IMPORTANT:

The research document may contain inaccurate, incomplete, contradictory, or unverified scientific claims.

Do NOT automatically convert every statement from the research document into scientific fact.

When a value or claim is uncertain:

- label it as hypothetical
- label it as computational prediction
- or state that the information is unavailable

Never invent experimental results.

Never invent scientific citations.

Never imply that a computational prediction is experimentally confirmed.

---

# 4. SCIENTIFIC INTEGRITY

The application must clearly separate:

## Established Scientific Knowledge

Examples:

- general metallurgy principles
- grain refinement
- Hall-Petch strengthening
- solid-solution strengthening
- precipitation strengthening
- fracture mechanics
- fatigue concepts
- phase transformations
- general principles of heterogeneous microstructures

from:

## T-LWEAC Hypotheses

Examples:

- proposed composition
- predicted density
- predicted yield strength
- predicted tensile strength
- predicted elongation
- predicted fracture toughness
- predicted fatigue strength
- predicted thermal capability
- predicted microstructure
- predicted strengthening behavior

Never present the second category as experimentally established.

---

# 5. APPLICATION STRUCTURE

Build the following sections.

## 5.1 Home

Create a polished scientific landing page.

Include:

- T-LWEAC title
- short description
- "Computational Material Concept" badge
- predicted-property summary cards
- conceptual microstructure visualization
- navigation to major sections
- scientific disclaimer

The home page must immediately communicate that this is a hypothesis/research concept.

Do NOT use language such as:

- proven
- experimentally confirmed
- production-ready
- guaranteed
- military-grade
- superior to all existing materials

---

# 6. MATERIAL OVERVIEW

Create a dedicated Material Overview section.

Explain the conceptual architecture in two levels.

## Simple Explanation

Use short explanations suitable for a user without a materials-science background.

## Technical Explanation

Provide expandable technical explanations for advanced users.

Explain:

- matrix
- reinforcement
- heterogeneous structure
- phase/interface regions
- proposed strengthening mechanisms
- proposed toughening mechanisms

Use diagrams where useful.

---

# 7. COMPOSITION

Create a visual Composition page.

Display the proposed conceptual composition from the research source.

IMPORTANT:

Clearly label it:

> Proposed Research Composition — Not Experimentally Validated

Show:

- matrix concept
- reinforcement concept
- approximate proportions if available
- element groups
- explanatory tooltips

Do not silently modify or invent chemical compositions.

If the source contains contradictory compositions, explicitly identify the contradiction instead of choosing one without explanation.

---

# 8. PREDICTED PROPERTIES

Create an interactive scientific property table.

Include:

- Density
- Yield Strength
- Ultimate Tensile Strength
- Elongation
- Fracture Toughness
- Fatigue Strength
- Young's Modulus
- Thermal Capability
- Corrosion Resistance

Every T-LWEAC predicted value must visibly display:

> Computational Prediction

and:

> Experimental Validation Required

Include an explanation that predicted values are hypotheses rather than measured experimental results.

Do not create fake experimental values.

---

# 9. REFERENCE MATERIAL COMPARISON

Create an interactive comparison section.

Compare the conceptual T-LWEAC data with reference materials such as:

- Ti-6Al-4V
- High-strength steel
- High-strength aluminum
- Nickel superalloy

Use charts rather than only tables.

Allow the user to select a property and compare materials visually.

Clearly distinguish:

**Reference experimental/literature values**

from:

**T-LWEAC computational predictions**

Do not imply that all reference values come from a single source.

If exact reference values are unavailable, use "Not specified" rather than inventing numbers.

---

# 10. MICROSTRUCTURE VISUALIZATION

Create an interactive conceptual microstructure visualization.

This is one of the most important parts of the application.

The visualization should represent:

- fine titanium matrix grains
- reinforcement particles
- grain boundaries
- phase interfaces
- conceptual crack path
- conceptual dislocation interactions

The visualization must be clearly labeled:

> Conceptual Microstructure Visualization

It must NOT be presented as:

- experimental microscopy
- SEM image
- TEM image
- EBSD result
- experimentally observed microstructure

---

# 11. MICROSTRUCTURE INTERACTION

Allow the user to interact with the visualization.

Recommended controls:

- Zoom
- Pan
- Reset
- Show/hide grain boundaries
- Show/hide reinforcement
- Show/hide interfaces
- Show/hide crack path
- Show/hide conceptual dislocations

If Three.js is appropriate, use Three.js.

If a simpler Canvas/SVG implementation provides a better result, use Canvas/SVG.

Do not add unnecessary 3D complexity merely for visual effect.

The scientific visualization is more important than graphical spectacle.

---

# 12. STRENGTHENING MECHANISMS

Create interactive mechanism cards.

Implement at least:

## Solid-Solution Strengthening

Explain:

- what it is
- how solute atoms can influence deformation
- why it is relevant to the material concept

## Grain-Boundary Strengthening

Explain:

- grain boundaries
- grain size
- Hall-Petch concept

## Particle / Precipitation Strengthening

Explain:

- secondary phases
- particle-matrix interaction
- resistance to deformation

## Transformation / Twinning Concepts

Explain these at a high level.

Each mechanism card should include:

- title
- simple explanation
- technical explanation
- conceptual diagram or animation
- scientific disclaimer where appropriate

Do not claim that a mechanism definitely occurs in T-LWEAC unless experimentally demonstrated.

Use language such as:

> Proposed mechanism

or:

> Conceptual mechanism

---

# 13. CRACK PROPAGATION VISUALIZATION

Create an educational animation representing a hypothetical crack.

Show:

1. Crack initiation
2. Crack propagation
3. Interaction with an interface
4. Crack deflection
5. Increased crack-path complexity

The animation should visually explain the concept of crack deflection and energy dissipation.

Clearly label it:

> Conceptual Crack Propagation Model

Add:

> This visualization is an educational conceptual model and is not an experimentally validated prediction of T-LWEAC behavior.

Do not claim that the real material will necessarily behave exactly this way.

---

# 14. VALIDATION WORKFLOW

Create a visual research workflow:

```text
Research Hypothesis
        ↓
Computational Modeling
        ↓
Material Fabrication
        ↓
Microstructural Characterization
        ↓
Mechanical Testing
        ↓
Comparison With Predictions
        ↓
Model Revision