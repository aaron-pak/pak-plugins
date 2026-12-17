---
name: show-me
description: Explain the current topic visually. Use when the user says "show me".
disable-model-invocation: true
---

# Show Me

Explain the current topic visually. Skip the preamble, keep prose brief, and include only the details needed to answer the user's current question without overwhelming them.

Pick the smallest visual that makes the point clear, such as a diagram, tree, diff, or pseudocode, and place each visual next to the brief text it supports.

For a UI layout, visual comparison, or concept too dense for text or Mermaid, build a focused HTML visual with real labels and data, matching the product's look when applicable. Render it inline if your harness supports HTML rendering, or write a single HTML file and open it for the user.
