---
title: Forma
description: A browser-based room and store planner for designing spaces in 2D and exploring them in 3D.
year: 2026
role: Product design and development
stack:
  - React
  - TypeScript
  - Three.js
  - IndexedDB
link: https://mihneacatana.github.io/3D-Apartment-Viewer/
repo: https://github.com/MihneaCatana/3D-Apartment-Viewer
image: /images/projects/forma.svg
order: 0
featured: true
---

Forma helps people plan an apartment or a shop and see how their choices fit together. It combines a dimensioned 2D editor with an interactive 3D view, so a layout can move from a floor plan to a space you can explore.

## From plan to room

Start with a template or draw a plan from scratch. Rooms, walls, doors and windows can be adjusted to match the space; furniture and fixtures can then be placed from a catalogue and customised with different sizes, colours and finishes. The editor includes measurements, snapping and placement checks to help keep the layout workable.

The 3D view is generated from the plan. It offers an overview and a walk-through, giving furniture retailers and their customers another way to discuss a layout before making decisions. The models and finishes are illustrative rather than exact manufacturer replicas.

## Built for the browser

Forma uses React and TypeScript for the editor, SVG for the 2D plan and Three.js for the 3D scene. Projects are saved locally in the browser with IndexedDB, without an account or backend. Plans can also be exported as editable JSON, images, a printable view and item lists.

[Try Forma](https://mihneacatana.github.io/3D-Apartment-Viewer/)
