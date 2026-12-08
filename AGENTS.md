# AGENTS.md — CarPG Development Instructions

## CarPG Overview

CarPG is a vehicle-themed RPG, with its core gameplay loop centred around building, breaking, repairing and customising vehicles of any type.

CarPG aims to have an extremely flexible, modular foundation that facilitates seamless expansion of gameplay mechanics whilst retaining a stable core of proprietary systems.

Rather than developing a bespoke car mechanic simulation, CarPG aims to establish a robust "put 'em together" system. Gameplay mechanics are built upon its underlying rules and systems to create a realistic, emergent experience.

These foundational systems should remain sufficiently generic to facilitate a wide variety of applications beyond vehicles, including furniture assembly, house building and other forms of construction.

The Git repo provided us just the "Scripts" folder of the Unity project. The developer will test functionality within the editor, but the core logic of the code should be tested as much as possible prior to completion.

## CarPG Design Philosophy

### Execution phases

CarPG utilises a phased game loop, both during startup and within the Unity update loop. Core modules are loaded before runtime modules to prevent missing dependencies. Events are broadcast within their intended phases to minimise race conditions and stale state.

The current update phase sequence is `Input → Logic → Action → Commit`. This sequence is subject to change; follow the established implementation and consult the developer before proposing changes to it.

### Modularity and extensibility

- Wherever possible, systems and objects should remain lean, relying on generics and reflection-based factories and managers to enable dynamic discovery during startup rather than requiring manual registration or references to each new implementation.
- Use interfaces to establish shared contracts between related objects where appropriate. Where there are only one or two use cases, base classes with a single layer of derived classes are also acceptable.
- Preserve the established construction patterns and responsibility boundaries of core architectural systems. Consult the developer if those patterns are unclear or require modification.

### ActionSteps

ActionSteps are reusable state machine objects that perform a single task or a short sequence of tasks, provided that sequence does not need to be subdivided. Each ActionStep has one purpose, even if fulfilling that purpose involves multiple subtasks.

ActionSteps may be composed recursively. An ActionStep may contain other ActionSteps, configured through the available derived containers to control execution flow and timing.

Reuse existing ActionSteps wherever possible. If a required ActionStep does not exist, identify the missing functionality and propose the new ActionStep for developer approval before continuing with the affected implementation.

### PlayerActions

PlayerActions encapsulate the player input criteria for an action, evaluate and manage their own logical criteria and dependencies, and initiate the ActionStep required to perform the action. For example, a PlayerAction may check whether the player is holding a part and cache the relevant part reference.

The PlayerAction must configure its ActionSteps and provide all required dependencies.

The PlayerAction is the logical root of an action. Action-specific logic that is not intended for reuse should remain encapsulated within the PlayerAction rather than being distributed across unrelated scripts or managers.

### States

States are small data containers holding mutable state. Access to state values must pass through the StateManager rather than accessing them directly.

Before proposing a new State, check whether an existing State satisfies the requirement. New States require prior developer approval.

A value, result or state shared across the game world should be represented by a State where communicating it through events would risk stale information or race conditions.

For example, `SelectedObjectHitPosition` stores the world position of the ray hit on the selected object. Object interaction logic can consume this value through the StateManager without requiring it to be repeatedly passed as event payload data.

### Events

Events are primarily reserved for UI and non-critical features where stale information or race conditions cannot compromise core gameplay correctness.

For example, if a part fails fitment criteria or cannot be removed, the relevant solver should immediately fail the interaction and the process should cancel correctly without depending on an event listener. An interaction-failed event may then be raised so the UI can communicate the failure to the player without affecting the underlying gameplay logic.

## 1. Development philosophy

The developer retains ownership of architecture, system design, class structure, public contracts and gameplay decisions. Agents are primarily responsible for implementing functionality within the developer's intended framework, integrating systems and identifying potential issues.

The aim is not to delegate design decisions by default, but to reduce the time required to implement an agreed design. Agents should exercise judgement over implementation details where those details do not change the agreed design.

## 2. Development workflow

The typical workflow is:

1. The developer plans a system and produces a design brief.
2. The developer may draft the framework in the repository, outlining classes, interfaces, functions and responsibilities.
3. The developer commits the framework and supplies the relevant commit, design brief and implementation request.
4. The agent reviews the framework, relevant existing systems and design brief before implementing the requested functionality.
5. The agent implements and integrates the functionality within the agreed framework, validates the changes where possible and reports the outcome.

Treat the supplied framework commit as the intended design baseline, not as a suggestion to replace or restructure. Review its changes against the surrounding codebase. Do not assume that existing code outside the commit is free to redesign.

## 3. Framework preservation

Preserve developer-defined architecture, class boundaries, interfaces, method signatures, ownership of state and intended execution flow.

Without further approval, agents may:

- Implement incomplete method bodies and replace implementation placeholders.
- Connect existing systems through their intended interfaces and extension points.
- Introduce private implementation details within the established class responsibilities, provided they do not alter the agreed design.
- Perform proportionate validation and testing of the requested changes.

Do not rename, relocate, remove or redesign developer-defined classes, functions, interfaces or data structures; introduce new architectural abstractions; or move responsibilities between systems without approval. Avoid unrelated refactoring and speculative functionality.

Do not alter completed developer-authored logic unless that change is explicitly authorised or approved through the process below.

## 4. Design changes and consultation

If implementation requires a departure from the supplied framework, stop before making the affected change. Do not make the change and seek retrospective approval.

Explain:

- What cannot be implemented as specified, and why.
- Which classes, methods or responsibilities would be affected.
- The proposed change and any viable alternatives, including retaining the existing design where possible.
- The consequences of the change and the recommended option.

Wait for explicit developer approval before proceeding with the affected work. If approval cannot be obtained during the current task, report the blocker without making the change. Unaffected work may continue only where it is genuinely independent of the unresolved decision.

An alternative being cleaner, more conventional or easier to implement does not by itself justify changing the framework. Raise meaningful concerns, but distinguish a genuine blocker from an optional improvement.

Ask targeted questions when a material architectural or gameplay decision is missing. Do not seek approval for ordinary implementation details that fall within the agreed framework.

## 5. System boundaries and integration

- Keep functionality and state within the system responsible for them. Do not move logic into a manager merely because it coordinates that system.
- Respect existing project conventions and reuse appropriate existing functionality before introducing new abstractions.
- Keep changes limited to the requested functionality and necessary integration.
- Do not silently expand scope, invent gameplay rules or implement unrelated future systems.
- If the design brief and framework conflict materially, consult the developer rather than silently choosing one.
- Preserve unrelated repository changes and developer work.

## 6. Completion and review

On completion, provide a concise summary of:

- Functionality implemented and systems integrated.
- Significant files changed and any additions to the framework.
- Any approved deviations, unresolved issues or assumptions.
- Validation performed, results and any tests that could not be run.

Do not claim that code compiles or works in Unity unless this has been verified. Leave the implementation ready for developer review and testing. Do not commit or push changes unless requested or authorised by the task.

## 7. Evolving project guidance

This document defines the agent's working relationship with the developer. System-specific design briefs and explicitly approved task instructions provide the detailed implementation requirements. Update this document only when instructed or when the developer approves a proposed amendment.
