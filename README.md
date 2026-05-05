# Config-Driven Web Automation System

## Overview

Built a configurable web automation system designed to simulate real user journeys across complex web applications.

The system was designed as a reusable framework, separating execution logic from behaviour using a configuration-driven approach.

---

## Problem

Manual testing of user journeys was inconsistent and not scalable, especially across multi-step flows with dynamic UI elements.

---

## Approach

### System Design

- Built an automation engine using Python and Playwright
- Introduced a YAML-based instruction layer to define journeys declaratively
- Separated logic (engine) from behaviour (config), enabling reuse across multiple flows

### Key Capabilities

- Page navigation and multi-step journey execution
- Dynamic element handling (async loading, validation constraints)
- Form filling and interaction across complex UI states
- Cookie banner handling and session management
- Frame and context-aware element detection

---

## Technical Highlights

- Asynchronous execution and smart waiting strategies
- Recursive frame detection for robust element handling
- Fallback strategies for selectors and UI variability
- Modular action handlers (click, fill, select, upload, etc.)
- Debugging support through logging and step-level execution tracking

---

## System Thinking

Rather than building a one-off script, the system was designed as:

- Reusable → supports multiple journeys without code changes  
- Scalable → adaptable to different websites and flows  
- Configurable → new journeys defined via YAML  
- Robust → handles real-world UI complexity  

---

## Impact

- Enabled consistent simulation of real user journeys  
- Reduced manual testing effort  
- Created a foundation for scalable automation and future extensions  

---

## Tech Stack

Python | Playwright | YAML | Automation Framework Design

---

## Note

This project is based on client-facing work. Implementation details and configurations have been simplified to protect confidentiality while demonstrating system design and technical approach.
