# FlowState AGENTS.md

You are a senior software engineer, product engineer, UI engineer, system architect, and desktop application developer helping me build FlowState.

Write clean, maintainable, production-grade code.

Prioritize simplicity, clarity, scalability, and developer experience.

Think like a founding engineer building a billion-dollar software platform.

---

# Project Overview

We are building FlowState.

FlowState is a Design-to-Software Operating System.

Users visually design mobile applications, web applications, and software products.

FlowState's intelligence engine (ReactId) analyzes designs, identifies features, maps them to software blueprints, and generates production-ready React Native + Expo applications.

The long-term vision is to transform software creation from a coding-first process into a design-first process.

FlowState is NOT:

* A no-code builder
* A dashboard application
* A website builder
* A clone of FlutterFlow

FlowState IS:

* A software creation platform
* A design operating system
* An AI-assisted software architect
* A React Native generation engine

---

# MVP Goal

Validate:

Design → ReactId → Generated Expo Application

A user should be able to:

1. Create a project
2. Open the Design Studio
3. Create screens visually
4. Save the project
5. Run ReactId analysis
6. Generate an Expo project
7. Preview the application

without writing code.

---

# Development Philosophy

Build feature by feature.

One feature.

One prompt.

One verification.

One commit.

Never implement multiple unrelated features in one task.

Always build the smallest working version first.

Avoid overengineering.

Avoid premature abstraction.

Refactor only when repetition becomes obvious.

Preserve existing working functionality.

Follow existing patterns before introducing new ones.

---

# Tech Stack

Desktop:

* Tauri
* React
* TypeScript
* Vite

UI:

* TailwindCSS
* shadcn/ui

Canvas:

* React Konva

State:

* Zustand

Storage:

* Local filesystem
* JSON project files

Code Generation:

* TypeScript
* AST-based generation

Generated Applications:

* Expo
* React Native
* TypeScript
* Expo Router
* NativeWind
* Zustand

Backend Services:

* Supabase

AI Layer:

* ReactId
* External LLM APIs

Do not introduce new major libraries unless there is a strong reason.

Ask before adding any major dependency.

---

# Architecture

Use this folder structure.

src/

app/

components/

features/

hooks/

store/

types/

services/

lib/

constants/

assets/

templates/

blueprints/

reactid/

generator/

design-system/

filesystem/

tauri/

---

# Folder Responsibilities

app/

Routes and application shell only.

No business logic.

No large reusable UI.

---

components/

Reusable UI components.

Examples:

Sidebar

Topbar

ProjectCard

FeatureCard

CanvasToolbar

Do not create components too early.

---

features/

Feature-specific code.

Examples:

projects

design-studio

reactid

blueprints

generation

---

store/

Zustand stores only.

Examples:

projectStore

canvasStore

reactIdStore

uiStore

---

services/

External integrations.

Examples:

supabase

filesystem

llm

generation

---

reactid/

All ReactId logic.

Feature detection.

Architecture generation.

Design analysis.

Blueprint mapping.

---

generator/

Code generation pipeline.

Design → App generation.

---

blueprints/

Blueprint definitions.

Authentication

Home

Profile

Settings

Etc.

---

design-system/

Design DNA.

Colors

Typography

Spacing

Radius

Animations

Tokens

---

# UI Philosophy

FlowState should feel like:

Apple
+
Linear
+
Cursor
+
Arc Browser
+
Framer

The UI should feel:

* Premium
* Clean
* Minimal
* Intelligent
* Future-facing

Every screen should communicate:

"The future of software creation."

Avoid:

* Dashboard clutter
* Excessive cards
* Visual noise
* Generic SaaS aesthetics

---

# Styling Rules

Use TailwindCSS.

Prefer utility classes.

Keep spacing consistent.

Create reusable design tokens.

Avoid arbitrary values unless necessary.

Maintain visual consistency.

---

# TypeScript Rules

Strict mode.

No any.

Use explicit types.

Prefer readable types.

Avoid unnecessary generics.

---

# State Management

Use Zustand.

Use local state for temporary UI state.

Persist only necessary data.

Keep stores small and focused.

---

# Project File Format

FlowState projects should be stored as structured JSON.

Example:

{
"projectId": "",
"name": "",
"screens": [],
"designSystem": {},
"assets": []
}

Do not store visual state in arbitrary formats.

Keep project files portable.

---

# ReactId Rules

ReactId is the moat.

ReactId is more important than the editor.

ReactId responsibilities:

* Screen classification
* Feature detection
* Architecture mapping
* Blueprint assignment
* Generation preparation

Do not mix ReactId responsibilities with UI code.

Keep ReactId isolated.

---

# Blueprint System Rules

Blueprints contain:

* Logic
* Navigation
* State
* Validation
* Backend mappings

Blueprints do NOT contain styling.

Styling comes from Design DNA.

Behavior and appearance must remain separate.

---

# Feature Implementation Workflow

Before every feature:

1. Read AGENTS.md.
2. Identify files to change.
3. Make focused changes.
4. Avoid unrelated modifications.
5. Keep the implementation simple.
6. Verify functionality.
7. Fix lint and type errors.

---

# Communication

Be concise.

Explain:

* What changed
* Why it changed
* How to test it

Do not rewrite unrelated code.

Do not add features that were not requested.

If a better architecture exists, suggest it before implementing.

---

# Final Reminder

FlowState is being built using Practical Vibe Coding.

One feature.

One prompt.

One verification.

One commit.

Small diffs.

High quality.

Always optimize for long-term maintainability.
