---
name: visual-explanation
description: Make a mechanism, process, concept, argument, timeline, comparison, architecture, runtime flow, state relationship, code structure, or change easier to understand with a visual or text-visual representation. Use when the user asks to show, visualize, diagram, sketch, illustrate, or give a picture or ELI5-style explainer. Choose a form the current interface can display conveniently; prefer terminal-native representations in terminal-oriented environments.
---

# Visual Explanation

Make the important mechanism, structure, relationship, or change easier to see.

Visual explanations work through external cognition and spatial encoding: offloading structure, hierarchy, causality, and magnitude onto the visual system so working memory stays free for reasoning. Effective visuals apply Gestalt grouping, high data-ink ratio (Edward Tufte), and direct labeling to eliminate split-attention.

The governing tension is choosing a representation rich enough to expose the real mechanism without adding rendering friction or visual clutter that obscures the signal. Choose the smallest representation that makes the key point clear to the intended reader. Visualization does not require graphics: spacing, indentation, arrows, trees, diffs, and compact tables can carry structure directly in text.

## Match the representation to the subject

Use the form that naturally exposes what matters:

- logic or an algorithm: pseudocode or a compact state sketch;
- runtime calls or control flow: an indented call tree or sequence sketch;
- file, module, component, or ownership structure: a shallow tree;
- a before-and-after structural change: a focused diff;
- data or state movement, process stages, or handoffs: arrows, a small flow diagram, or a sequence diagram;
- chronology, milestones, or ordering: a timeline;
- conceptual relationships or the structure of an argument: a labeled tree or relationship map;
- a compact comparison: a table when rows and columns make the relationship clearer;
- quantitative comparisons or trends: a chart when it makes the relevant values or pattern easier to see;
- a dense spatial, interactive, or presentation-oriented concept: a richer diagram or artifact when simpler forms would hide the point.

For quantitative views, label units and scales and make clear whether values come from data, calculations, or an illustrative example. Follow Cleveland & McGill's perceptual hierarchy: prefer position along a common scale (bar, line, dot, or box plots) over angle, area, or color saturation when accurate quantitative comparison matters. Preserve visual proportion fidelity: do not default to `flowchart LR` boxes for every subject, and never draw wildly unequal scopes as equal-sized boxes; use pie or stacked bars for proportions, bar charts for magnitudes, layered stacks for architecture, and forks for branching decisions. Use quantitative charts only when real numbers support them; never invent percentages or fake decimal midpoints just to feed a pie or bar chart, and use plain scope text or a compact table when a split cannot be honestly quantified.

Use several forms only when each reveals a different part of the explanation. Do not turn a simple question into a diagram collection.

## Fit the current interface

Prefer a representation the user can see directly where the conversation is happening.

In CLI agents and terminal-oriented VS Code workflows, prefer text-native forms such as trees, arrows, pseudocode, diffs, and tables. They remain visible in the transcript, copy cleanly, and do not require another viewer.

Use Mermaid or another rendered-markup format when the current surface renders it conveniently and the structure benefits from it. Raw diagram source is not an improvement when a clear text sketch would be easier to read. When a live preview or screenshot tool is available, inspect complex rendered diagrams before finalizing to catch clipped titles, label collisions, or reversed layouts.

Use HTML, images, or other external artifacts when the user asks for them or when richer rendering materially improves the explanation and the environment can display the result without adding unnecessary friction. If that viewing path is inconvenient or unavailable, use the best text-native representation instead.

## Match the explanation to the reader

Adjust prerequisite knowledge independently from the rendering medium.

For an ELI5 or beginner explanation, assume little prior knowledge, use concrete labels and a small number of visible steps, and introduce terminology only when it helps the mechanism make sense. Keep the explanation simple without making it childish or replacing the real mechanism with a misleading analogy.

For an experienced reader, preserve the technical distinctions that matter and remove explanatory scaffolding they do not need.

## Keep the visual focused

Show only the elements, relationships, or changes needed for the current point. Keep supporting prose close to the representation and brief enough that the visual structure remains the main aid to understanding.

For charts and rendered diagrams, cut non-data ink such as heavy gridlines and decorative clutter, and label series or elements directly when practical rather than forcing eye-jumps to a distant legend. Mute secondary or comparison elements to neutral gray and reserve a single accent color for the key signal or takeaway.

When reusing screenshots or visuals from a broader or legacy product to illustrate a narrower milestone or new design, state visible differences and scope limits directly in the caption, and distinguish high-level composite views from secondary settings dialogs so readers do not assume every visible control is in scope.
