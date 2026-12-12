# VERDICT

**Competitive Programming Problem Integrity Engine** — *Find the flaws before the contestants do.*

**Live App (GitHub Pages):** https://kamilahmadhashmi.github.io/verdict/

## Problem Statement (HOLOCRON 2026 — PS 3)

Competitive programming problems frequently suffer from subtle pre-publication defects—ambiguous statements, mismatched constraints, incomplete editorials, weak sample cases, or missing edge-case tests that fail to catch buggy or sub-optimal solutions. Once a contest goes live, these flaws undermine fairness and force mid-contest clarifications or rejudging.

**VERDICT** is an integrated pre-publication integrity studio that audits a complete problem package (statement, constraints, reference implementation, editorial, samples, suite tests, and optional candidate/oracle solutions) in one revision-bound instrument. It verifies statement consistency, validates constraints and complexity, executes samples and differential test suites in an isolated Python 3 runner (Judge0 CE), and produces a deterministic, provenance-backed **Verdict Dossier** separating verified runtime evidence from model-assisted concerns.

## Key Capabilities

- **3D Spatial Arrival & Launch (`Three.js` + `@react-three/fiber`)**: Interactive smoked-glass octahedral prism with pointer parallax and seamless transition into the studio workspace.
- **Five Purpose-Built Workspaces**:
  - **Statement & Bounds**: Borderless editorial specification, `Write / Split / Preview` Markdown + KaTeX math rendering, and `log10` parsed constraint scale tracks.
  - **Reference Code**: Custom Obsidian-themed CodeMirror 6 Python 3 IDE with line numbers, code folding, bracket matching, and 16 KiB payload budget tracking.
  - **Editorial**: Technical publication view with KaTeX mathematical notation, read-time telemetry, and proof strategy callouts.
  - **Samples & Tests**: Interactive test laboratory with `NumberOdometer` telemetry, distinguishing test injection, and recorded runner evidence.
  - **Candidate & Oracle**: Resizable split-pane CodeMirror editors (`react-resizable-panels`), line-by-line diff (`diff`), and differential runtime evidence.
- **3D Artifact Integrity Topology (`d3-force-3d` + Three.js)**: Live 3D force-directed evidence network with 5-stage verification choreography, camera focus, node inspection drawer, and accessible 2D SVG fallback.
- **Verdict Dossier & Revision Provenance**: Numbered PS 3 Check Ledger, deterministic `sha256` revision IDs, revision diffing, JSON/Markdown export, and explicit separation of verified runtime evidence from model concerns.
- **Google OAuth 2.0 Sign-In**: Server-side Authorization Code flow with HMAC-SHA256 signed `HttpOnly` session cookies.

## Local Setup

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`.
