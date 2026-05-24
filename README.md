
# Dynamic PRISMA 2020 Flow Diagram

A zero-dependency, pure CSS/JS library for rendering interactive PRISMA 2020 flow diagrams directly in the browser.

## The Problem
Systematic reviewers waste countless hours manually drawing PRISMA flow diagrams in PowerPoint, Word, or Visio. When a new database search is run, the entire diagram has to be manually updated, prone to arithmetic errors.

## The Solution
This library takes a simple JSON object of screening counts (e.g., ecords_identified: 5000, duplicates_removed: 1200, ull_text_excluded: 45) and automatically renders a compliant, publication-ready PRISMA 2020 flowchart using CSS Grid and SVG connecting lines.

## Usage in E156 Ecosystem
Integrated into RapidMeta templates to ensure the PRISMA flow diagram updates in real-time as the overmind orchestrator fetches new trials.

