# DLU Lab — Portal-Based UX Review and Development Plan

**Status:** Implemented; automated regression and visual QA passed  
**Review focus:** Workspace discoverability, competing navigation, and simultaneous surfaces  
**Baseline:** DLU Lab 2.0.0

## 1. User problem

The current interface presents several ways to enter the same workspaces at once:

- the persistent LAB navigation buttons;
- the main workspace tab strip;
- contextual navigation and breadcrumbs inside individual labs.

On wide screens, the main splitter also shows Hardware beside a second selected workspace. This makes the selected task compete with an unrelated surface and weakens the idea that each lab is a distinct place.

The Instructor workspace is a further discoverability gap: it exists as a feature tab and in the academic model, but is not part of the primary LAB navigation or the Learning Home shortcuts.

Stage 15 replaces the original quick-action Learning Home with the academic course-path view. This is the intended student progression portal, not a second set of general workspace shortcuts; preserve that distinction rather than adding duplicate links to every lab there.

## 2. Baseline inspection and tests

Reviewed `stage8_ui.py`, `stage9_ui.py`, `ui.py`, `student_home.py`, and the Stage 9/17/19 UI tests.

Baseline command:

```text
QT_QPA_PLATFORM=offscreen python -m pytest -q \
  tests/test_stage9_navigation.py \
  tests/test_stage16_instructor_classroom.py \
  tests/test_stage17_accessibility.py \
  tests/test_stage19_academic_ux.py \
  tests/test_stage20_release.py
```

Result: **27 passed**.

After implementing the portal navigation and exclusive workspace layout, the complete suite reported **150 passed, 1 skipped**. The same complete suite passed again after the responsive overflow and focus-style refinements. The focused portal suite also reported **28 passed, 1 skipped**. Python compilation and `git diff --check` passed.

## 3. UX direction

Use the persistent LAB navigation as the one primary portal switcher. Exactly one primary surface is shown at a time:

- **Learning Home:** orientation and continue-learning actions;
- **Hardware:** hardware hierarchy, inspector, and related actions;
- **OMT / MML, Calls, Commands, Communications, Scenarios, Instructor:** the selected feature workspace.

The existing feature stack and public navigation methods remain available so established workflows and tests can continue to address workspaces by name. Its outer tab strip becomes hidden; the visible LAB navigation is the consistent route between portals. Feature-internal tabs remain unchanged.

The Learning Home remains the course-path portal. Its phase actions continue to take learners to the first relevant existing lab. Instructor becomes discoverable in the persistent portal navigation without being inserted into the student course phases.

## 4. Implementation plan

### A. Single-source portal navigation

- Route every top-level portal button through `navigate_student_area`.
- Keep active navigation state synchronized when a workspace is selected programmatically or from Learning Home.
- Add Instructor to the portal registry.
- Give each portal button an accessible name and explanatory tooltip.

### B. One primary workspace visible

- Hide only the main workspace tab strip; do not remove its pages or nested feature navigation.
- Replace width-dependent side-by-side presentation with exclusive splitter selection: Hardware uses the hardware pane; each other portal uses its feature page; Learning Home uses its home page.
- Show Physical / Logical view controls only while Hardware is the active portal.
- Keep resizing and narrow-screen behavior stable without losing the selected portal.
- Allow long Instructor and OMT guide content to scroll instead of compressing controls into overlapping rows.

### C. User-experience regression coverage

- Assert the main tab strip is not presented as a competing second navigation system.
- Assert each portal shows only its matching primary surface at both compact and wide window sizes.
- Exercise navigation from persistent portal buttons and Home shortcuts, including Instructor and return Home.
- Confirm nested feature workspaces remain intact and keyboard-accessible.

## 5. Acceptance criteria

- At every tested resolution, users see one primary workspace, not Hardware plus a second unrelated lab.
- There is one persistent primary route to each workspace.
- Instructor is discoverable through the primary navigation.
- Learning Home phase actions and primary navigation select the same workspace and keep active state synchronized.
- No feature behavior, nested tabs, academic scenarios, or instructor answer visibility is lost.
- Navigation and accessibility regressions pass alongside the existing focused suite.

## 6. Follow-up usability checks

Screenshot review at 1280×720 exposed compressed Instructor controls, an OMT guide extending beyond its panel, and Hardware inspector content overlapping its action. The final implementation gives Instructor, OMT, and the Hardware inspector vertical scrolling, wraps the OMT guide status, and shows Physical / Logical controls only in Hardware. It also fixed the accessibility focus-style injection: focus rules are now attached to the top-level window instead of being appended to every child widget's local stylesheet, which removed Qt's stylesheet-parse warnings.

Final validation:

- Full regression suite after all changes: **150 passed, 1 skipped**.
- Focused portal, navigation, instructor, OMT, and accessibility suite after scroll refinements: **28 passed, 1 skipped**.
- Focus and workspace-resolution checks after the focus-style correction: **2 passed**.
- `compileall` and `git diff --check`: passed.
- Final screenshots of Home, Hardware, OMT / MML, and Instructor at 1280×720 were visually reviewed from `/tmp/dlu-portal-qa-final/`; no overlapping controls or horizontal panel scrolling remained. Screenshot capture emitted **0** Qt stylesheet-parse warnings.

As a follow-up usability study, conduct a short task-based review with a learner and an instructor:

1. Find Hardware and inspect a module.
2. Open OMT / MML, run a status command, and identify its result.
3. Find Instructor, run a scenario while answers remain hidden, then reveal them.
4. Return Home and continue into a different lab.

Record whether each person can identify the current workspace, locate the next action, and return to another portal without relying on the hidden tab strip.

## 7. Scope boundary

This change reorganizes navigation and workspace visibility only. It does not alter telecom semantics, database state, command behavior, scenario logic, visual theme tokens, or the feature-internal information architecture.
