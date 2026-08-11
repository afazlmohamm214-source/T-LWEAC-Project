# T-LWEAC Material Research Platform

## Project Overview

Build a modern scientific web application for exploring and visualizing a hypothetical advanced metallic material named T-LWEAC.

The application is an educational and research-oriented visualization platform. It must NOT claim that the material has been experimentally validated.

All numerical material properties presented in the source research must be clearly labeled as:

"Computational Prediction — Experimental Validation Required"

---

## Main Goal

Create a polished web application that allows a user to:

1. Explore the proposed T-LWEAC material concept.
2. Understand its composition at a high level.
3. Explore its hypothetical microstructure.
4. Visualize proposed strengthening and toughening mechanisms.
5. Compare its predicted properties with reference materials.
6. Clearly distinguish experimental data from computational predictions.
7. Explore the research methodology and validation workflow.

---

# Application Structure

Create the following main sections:

## 1. Home

Create a modern scientific landing page.

Include:

- T-LWEAC name
- Short description
- "Computational Material Concept" badge
- Key predicted properties
- Interactive microstructure visualization
- Navigation to research sections

Do NOT describe the material as proven, production-ready, or experimentally validated.

---

## 2. Material Overview

Explain the conceptual structure of T-LWEAC in simple language.

Show:

- Matrix concept
- Reinforcement concept
- Heterogeneous microstructure
- Interface regions

Use diagrams and interactive visualizations where appropriate.

---

## 3. Composition

Display the proposed conceptual composition from the supplied research document.

Important:

The composition is a research hypothesis, not an experimentally validated formulation.

Present the information visually using:

- Composition cards
- Percentage visualization
- Element groups
- Tooltip explanations

---

## 4. Predicted Properties

Create an interactive table.

Properties include:

- Density
- Yield strength
- Ultimate tensile strength
- Elongation
- Fracture toughness
- Fatigue strength
- Young's modulus
- Thermal capability

Every predicted value must have a visible label:

"Computational Prediction"

Include a disclaimer:

"These values are hypotheses requiring experimental validation."

---

## 5. Reference Comparison

Create an interactive comparison between:

- T-LWEAC conceptual material
- Ti-6Al-4V
- High-strength steel
- High-strength aluminum
- Nickel superalloy

Use charts instead of only tables.

Allow the user to select a property and visually compare the materials.

---

## 6. Microstructure Visualization

Create an interactive 2D/3D-style visualization.

Show:

- Fine titanium matrix grains
- Reinforcement particles
- Grain boundaries
- Phase interfaces
- Crack propagation concept
- Dislocation interaction concept

The visualization is educational and conceptual.

Do not present the visualization as experimental microscopy.

Add a label:

"Conceptual Microstructure Visualization"

---

## 7. Strengthening Mechanisms

Create separate interactive cards for:

### Solid Solution Strengthening

Explain the concept simply.

### Grain Boundary Strengthening

Show how smaller grains can influence mechanical behavior.

### Precipitation / Particle Strengthening

Explain how secondary phases can influence deformation.

### Transformation / Twinning Concepts

Explain these mechanisms at a high level.

Each mechanism should have:

- Simple explanation
- Scientific explanation
- Interactive animation

---

## 8. Crack Propagation Visualization

Create an educational animation showing a hypothetical crack moving through a heterogeneous material.

The animation should demonstrate:

1. Crack initiation
2. Crack propagation
3. Interaction with an interface
4. Crack deflection
5. Increased crack-path complexity

Important:

This is a conceptual scientific visualization, not a validated prediction of real material behavior.

---

## 9. Validation Plan

Create a research workflow showing how the computational hypothesis could eventually be evaluated scientifically.

Show:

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

Mention general characterization categories such as:

- Tensile testing
- Fatigue testing
- Fracture testing
- Hardness testing
- XRD
- EBSD
- Microscopy
- Corrosion evaluation

Do not provide operational fabrication parameters.

---

# Research Integrity

This section is extremely important.

The application must clearly distinguish:

### Established Scientific Knowledge

General principles of:

- metallurgy
- grain refinement
- strengthening mechanisms
- fracture mechanics
- fatigue
- phase transformations

from:

### Hypothetical Predictions

Properties and performance predicted for T-LWEAC.

Never present predictions as experimental facts.

---

# Design Requirements

Use a professional scientific interface.

Visual style:

- Modern
- Minimal
- Technical
- Dark/light mode
- Scientific dashboard aesthetic
- Responsive design
- Smooth animations
- Clear typography

Avoid excessive futuristic effects.

The application should look like a serious research visualization platform, not a game.

---

# Technical Requirements

Build the application using a modern web stack.

Recommended:

- React
- TypeScript
- Tailwind CSS
- Recharts or another charting library
- Three.js where appropriate

Use modular components.

Keep data separate from UI components.

Create reusable components for:

- PropertyCard
- ComparisonChart
- MicrostructureViewer
- ResearchTimeline
- MechanismCard
- Disclaimer
- Navigation
- ScientificTable

---

# Data Architecture

Create a centralized data structure for material properties.

Example:

materials = [
  {
    name: "T-LWEAC",
    status: "Computational Prediction",
    density: "...",
    yieldStrength: "...",
    ultimateStrength: "...",
    elongation: "...",
    fractureToughness: "...",
    fatigueStrength: "...",
    youngsModulus: "..."
  }
]

Do not hard-code values throughout the UI.

---

# User Experience

The user should be able to understand the entire concept without having a materials-science background.

Use two explanation levels:

### Simple Explanation

Short, understandable descriptions.

### Technical Explanation

More detailed scientific information for advanced users.

Use tooltips and expandable sections rather than overwhelming the main interface.

---

# Important Constraints

1. Do not claim that T-LWEAC has been experimentally demonstrated.
2. Do not claim that predicted properties are guaranteed.
3. Clearly label computational predictions.
4. Do not invent experimental results.
5. Do not invent scientific citations.
6. If information is unavailable, explicitly state that it is unavailable.
7. Keep the project educational/research-oriented.
8. Do not provide operational instructions for manufacturing protective or military equipment.

---

# Development Workflow

Before writing large amounts of code:

1. Analyze this README.
2. Inspect all available project files.
3. Create a project architecture.
4. Identify missing information.
5. Build the application incrementally.
6. Run the application.
7. Check for errors.
8. Fix errors.
9. Test the main user flows.
10. Improve the visual design.
11. Check responsive behavior.
12. Verify that all scientific predictions are clearly labeled.

Do not stop after generating a few example components.

The goal is a complete working web application.

---

# Definition of Done

The project is considered complete only when:

- The application runs successfully.
- All major pages are implemented.
- Navigation works.
- Charts work.
- Interactive visualizations work.
- Responsive layout works.
- No obvious console errors remain.
- Predicted values are clearly labeled.
- Scientific disclaimers are visible.
- The UI looks coherent and polished.
- The application can be demonstrated without requiring the user to understand programming.

Start by analyzing the project requirements and creating the application architecture.