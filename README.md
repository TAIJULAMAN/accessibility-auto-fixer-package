<div align="center">

<a id="overview"></a>

# Accessibility Auto-Fixer — Automated AST A11y Scanner & Fixer

**A high-performance CLI, programmatic scanner, and React runtime toolkit that detects 14+ accessibility issues across HTML, JSX, and TSX codebases and automatically fixes common WCAG violations using Babel AST transformations.**

<br />

<a id="tech-stack"></a>

<!-- Tech Stack Badges (for-the-badge style) -->

[![npm version](https://img.shields.io/npm/v/accessibility-auto-fixer?style=for-the-badge&logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/accessibility-auto-fixer)
[![TypeScript](https://img.shields.io/badge/TypeScript%205-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Babel AST](https://img.shields.io/badge/Babel%20AST-F9DC3E?style=for-the-badge&logo=babel&logoColor=black)](https://babeljs.io/)
[![React](https://img.shields.io/badge/React%20%3E%3D16.8-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)](https://jestjs.io/)
[![Node.js](https://img.shields.io/badge/Node.js%20%3E%3D14-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](#license)

<br />

<a id="cta-links"></a>

<!-- Package & CTA Links -->
<p align="center">
  <a href="https://www.npmjs.com/package/accessibility-auto-fixer"><b>NPM Package</b></a> &nbsp;•&nbsp;
  <a href="./USAGE_GUIDE.md"><b>Complete Usage Guide</b></a> &nbsp;•&nbsp;
  <a href="#architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#core-features"><b>Core Features</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/accessibility-auto-fixer-package/issues"><b>Report Bug</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/accessibility-auto-fixer-package/issues"><b>Request Feature</b></a>
</p>

</div>

---

## Table of Contents

- [ Title & Value Proposition](#overview)
- [ Tech Stack Badges](#tech-stack)
- [ Package & CTA Links](#cta-links)
- [ Quick Start & CLI Usage](#quick-start)
- [ Core Features & Modules](#core-features)
  - [ AST-Based Auto-Fix Engine](#ast-autofix)
  - [ Parallel Processing & Smart File Cache](#performance-caching)
  - [ Multi-Format Scanning & Reporting](#scanning-reporting)
  - [ React Hooks & Accessible Components](#react-integration)
- [ React & TypeScript Integration](#react-usage)
- [ Configuration & Report Examples](#configuration)
- [ Engineering Highlights & Architecture](#architecture)
  - [ System Architecture Overview](#system-architecture)
  - [ Detected Issues & Auto-Fix Matrix](#issues-matrix)
- [ Project Directory Structure](#project-structure)
- [ Developer Info & Socials](#developer-info)
- [ License](#license)

---

<a id="quick-start"></a>

## Quick Start & CLI Usage

### Installation

```bash
npm install -g accessibility-auto-fixer
# or install locally in your project
npm install --save-dev accessibility-auto-fixer
```

### CLI Commands

```bash
# Scan HTML, JSX, and TSX files for accessibility issues
a11y-fix "**/*.html" "**/*.jsx" "**/*.tsx"

# Automatically fix detected issues in place
a11y-fix "**/*.html" "**/*.jsx" --fix

# Generate a visual HTML report
a11y-fix "**/*.html" --report --output a11y-report.html
```

#### CLI Options

```bash
a11y-fix <patterns...> [options]
```

| Option | Description |
| :--- | :--- |
| `-f, --fix` | Automatically fix issues where possible |
| `-r, --report` | Generate a report file |
| `-o, --output <path>` | Output path for report (default: `a11y-report.html`) |
| `-c, --config <path>` | Path to custom config file |
| `--json` | Output report as JSON |
| `--ignore <patterns...>` | Glob patterns to ignore |

### NPM Scripts Integration

```json
{
  "scripts": {
    "a11y:check": "a11y-fix \"src/**/*.{html,jsx,tsx}\"",
    "a11y:fix": "a11y-fix \"src/**/*.{html,jsx,tsx}\" --fix",
    "a11y:report": "a11y-fix \"src/**/*.{html,jsx,tsx}\" --report"
  }
}
```

### Programmatic API

```typescript
import { AccessibilityAutoFixer } from "accessibility-auto-fixer";

const scanner = new AccessibilityAutoFixer({
  fix: true,
  report: true,
  reportPath: "a11y-report.html",
  ignore: ["**/node_modules/**"],
});

const results = await scanner.scanFiles(["**/*.html", "**/*.jsx"]);

results.forEach((result) => {
  console.log(`File: ${result.file}`);
  console.log(`Issues: ${result.total}`);
  console.log(`Fixed: ${result.fixed}`);
});
```

---

<a id="core-features"></a>

## Core Features & Modules

Accessibility Auto-Fixer brings build-time scanning, AST transformations, and runtime React inspection together in one cohesive package.

<a id="ast-autofix"></a>

### **AST-Based Auto-Fix Engine**

- **Reliable JSX/TSX Transformations (`astTransformer.ts`)**: Uses Babel (`@babel/parser`, `@babel/traverse`, `@babel/generator`) to safely inject missing attributes without breaking formatting or syntax.
- **Expanded Auto-Fixes**: Automatically adds missing `alt=""` on decorative images, `type="button"` on buttons, `lang="en"` on HTML roots, and configurable ARIA/form labels.

<a id="performance-caching"></a>

### **Parallel Processing & Smart File Cache**

- **3-5x Faster Scans**: Executes file scanning concurrently via `p-limit` with configurable `maxConcurrency`.
- **95%+ Faster Re-Runs (`FileCache`)**: Caches file scan outcomes by content hash in `.a11y-cache` and invalidates automatically when files change.

<a id="scanning-reporting"></a>

### **Multi-Format Scanning & Reporting**

- **Dedicated Scanners**: Combines `HTMLScanner` (powered by `jsdom`) and `JSXScanner` (AST-driven) to detect 14+ accessibility violations.
- **Color-Coded Console & HTML/JSON Reports (`reportGenerator.ts`)**: Produces rich HTML dashboards with summary counts, line/column locations, code snippets, and auto-fix hints.

<a id="react-integration"></a>

### **React Hooks & Accessible Components**

- **Runtime Checking**: Debounced React hooks (`useAccessibility`, `useAccessibilityRef`) and wrappers (`AccessibilityChecker`, `AccessibilityProvider`) catch missing attributes live in development.
- **Enforced Primitives**: Drop-in `AccessibleButton` and `AccessibleImage` components enforce required accessibility props at the TypeScript level.

---

<a id="react-usage"></a>

## React & TypeScript Integration

> **See [USAGE_GUIDE.md](./USAGE_GUIDE.md) for complete documentation, configuration recipes, and troubleshooting.**

### React Hooks

#### `useAccessibility` & `useAccessibilityRef`

```tsx
import { useAccessibility, useAccessibilityRef } from "accessibility-auto-fixer/react";
import { useRef } from "react";

function MyComponent() {
  const ref = useRef<HTMLDivElement>(null);
  const { issues } = useAccessibility(ref, {
    enabled: true,
    checkOnMount: true,
    onIssueFound: (found) => console.log("Found issues:", found),
  });

  return (
    <div ref={ref}>
      <img src="/logo.png" /> {/* Missing alt text detected at runtime */}
      {issues.length > 0 && <div>Found {issues.length} accessibility issues</div>}
    </div>
  );
}

function DevOnlyComponent() {
  const { ref } = useAccessibilityRef<HTMLDivElement>({
    enabled: process.env.NODE_ENV === "development",
  });

  return <div ref={ref}>Content</div>;
}
```

### React Components & Context

```tsx
import {
  AccessibilityChecker,
  AccessibilityProvider,
  AccessibleButton,
  AccessibleImage,
  useAccessibilityContext,
} from "accessibility-auto-fixer/react";

function App() {
  return (
    <AccessibilityProvider>
      <AccessibilityChecker enabled={true} showIssues={true}>
        <AccessibleButton ariaLabel="Close dialog" onClick={() => {}} type="button">
          Close
        </AccessibleButton>
        <AccessibleImage src="/logo.png" alt="Company logo" width={200} height={100} />
        <AccessibleImage src="/pattern.png" alt="" decorative={true} />
      </AccessibilityChecker>
    </AccessibilityProvider>
  );
}
```

---

<a id="configuration"></a>

## Configuration & Report Examples

### Configuration File (`.a11yrc.json`)

```json
{
  "fix": true,
  "report": true,
  "reportPath": "a11y-report.html",
  "ignore": ["**/node_modules/**", "**/dist/**", "**/build/**"],
  "performance": {
    "cache": true,
    "parallel": true,
    "maxConcurrency": 10
  },
  "autoFix": {
    "generateAriaLabels": true,
    "wrapInputsWithLabels": true
  },
  "rules": {
    "missing-alt-text": { "enabled": true, "severity": "error" },
    "missing-aria-label": { "enabled": true, "severity": "warning" }
  }
}
```

### Console Report Preview

```plaintext
🔍 Accessibility Scan Report
============================================================

📄 src/components/Button.tsx
   Total Issues: 2 | Fixed: 1

   ❌ ERROR [missing-button-type] Line 15:10
      Button missing type attribute
      💡 Auto-fix available: Add type="button" to button

   ⚠️ WARNING [missing-aria-label] Line 23:5
      Interactive element missing aria-label or accessible text
```

---

<a id="architecture"></a>

## Engineering Highlights & Architecture

<a id="system-architecture"></a>

### System Architecture Overview

Accessibility Auto-Fixer separates file discovery and caching from AST/DOM scanning, fix generation, and multi-format reporting.

```
+-----------------------------------------------------------------------------------+
|                        CLI & Programmatic Entry Points                            |
|   cli.ts (a11y-fix) | AccessibilityAutoFixer | .a11yrc.json Configuration         |
+-----------------------------------------------------------------------------------+
                                          │
                                          ▼ (p-limit Parallelism + FileCache)
+-----------------------------------------------------------------------------------+
|                        Dual-Engine Scanner Layer                                  |
|   HTMLScanner (jsdom)                  │   JSXScanner (@babel/parser & traverse)  |
+-----------------------------------------------------------------------------------+
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    ▼ (AutoFixer & ASTTransformer)              ▼ (ReportGenerator)
+---------------------------------------------+   +---------------------------------+
|         Babel AST & HTML Code Fixer         |   |    Console, JSON & HTML Report  |
|   Injects alt, type, lang, ARIA & labels    |   |    Severity Breakdown & Snippets|
+---------------------------------------------+   +---------------------------------+
```

<a id="issues-matrix"></a>

### Detected Issues & Auto-Fix Matrix

| Issue Type | Severity | Auto-Fixable | Description |
| :--- | :---: | :---: | :--- |
| `missing-alt-text` | Error | ✅ Yes | Images missing `alt` attribute |
| `missing-aria-label` | Warning | ✅ Yes* | Interactive elements missing `aria-label` |
| `missing-form-label` | Error | ✅ Yes* | Form inputs missing associated labels |
| `missing-button-type` | Warning | ✅ Yes | Buttons missing `type` attribute |
| `missing-lang-attribute` | Error | ✅ Yes | `<html>` element missing `lang` attribute |
| `duplicate-id` | Error | ❌ No | Duplicate `id` attributes found |
| `missing-heading-hierarchy` | Warning | ❌ No | Incorrect heading hierarchy |
| `missing-landmark` | Info | ❌ No | Missing ARIA landmarks |
| `invalid-role` | Error | ❌ No | Invalid ARIA role values |
| `invalid-aria-attribute` | Error | ❌ No | Invalid ARIA attributes |

_\* Configurable via `autoFix.generateAriaLabels` and `autoFix.wrapInputsWithLabels`._

---

<a id="project-structure"></a>

## Project Directory Structure

```plaintext
accessibility-auto-fixer-package/
├── examples/                           # Sample HTML, JSX, and TSX demo files
├── src/                                # Core TypeScript source
│   ├── fixer/                          # Auto-fix logic & Babel AST transformer
│   │   ├── astTransformer.ts           # JSX/TSX AST modification engine
│   │   └── autoFixer.ts                # Fix generator and HTML/JSX orchestrator
│   ├── react/                          # Runtime React integration (`accessibility-auto-fixer/react`)
│   │   ├── components/                 # AccessibilityChecker, Provider, AccessibleButton, AccessibleImage
│   │   ├── hooks/                      # useAccessibility & useAccessibilityRef hooks
│   │   └── index.ts                    # React submodule exports
│   ├── report/                         # Report formatting & output
│   │   └── reportGenerator.ts          # HTML, JSON, and console report builder
│   ├── scanner/                        # File scanning engines
│   │   ├── htmlScanner.ts              # JSDOM-based HTML accessibility scanner
│   │   └── jsxScanner.ts               # Babel AST-based JSX/TSX scanner
│   ├── utils/                          # File discovery & caching utilities
│   │   ├── cache.ts                    # Content-hash FileCache implementation
│   │   └── fileReader.ts               # Glob matching and async file I/O
│   ├── cli.ts                          # CLI binary entry point (`a11y-fix`)
│   ├── index.ts                        # Programmatic `AccessibilityAutoFixer` API
│   └── types.ts                        # Shared TypeScript interfaces and types
├── .a11yrc.json.example                # Example configuration template
├── LICENSE                             # MIT License
├── package.json                        # Package manifest, exports & scripts
├── README.md                           # Comprehensive documentation
├── tsconfig.json                       # TypeScript compiler configuration
└── USAGE_GUIDE.md                      # Detailed guide and troubleshooting docs
```

---

<a id="developer-info"></a>

## Developer Info & Socials

Accessibility Auto-Fixer is created and maintained by:

- **Md Shah Aman Patwary** — _Creator & Lead Software Engineer_
  - 🌐 GitHub: [@TAIJULAMAN](https://github.com/TAIJULAMAN)
  - 💼 LinkedIn: [shahamanpatwary](https://www.linkedin.com/in/shahamanpatwary/)
  - 📧 Email: [mdshahamanpatwary@gmail.com](mailto:mdshahamanpatwary@gmail.com)

---

<a id="license"></a>

## License

This project is licensed under the [MIT License](./LICENSE).

<div align="center">
  <b>Made with ❤️ for a more accessible, WCAG-compliant web</b>
</div>
