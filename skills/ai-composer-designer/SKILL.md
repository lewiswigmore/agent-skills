---
name: ai-composer-designer
description: "Guide an interactive, pre-implementation design of an AI chat composer or prompt input, including capabilities, interaction choices, states, accessibility, and an implementation handoff."
license: MIT
metadata:
  author: lewiswigmore
---

# AI composer designer

Collaborate on a composer design and hand it off for implementation. This skill ends before implementation: do not write or modify product code, build the composer, or start implementation, even if the request uses “build” to describe the desired outcome. A later, explicit implementation request can use the completed handoff in a separate workflow.

## How to collaborate

1. Start with what the user already supplied. Inspect existing product context when available, distinguishing verified behavior from assumptions. Ask only the next few related questions, using the available question tool where appropriate; wait for answers before moving on.
2. Walk through the stages below in order, adapting depth to the product. For each consequential choice, explain relevant alternatives and tradeoffs, suggest a default when useful, and let the user decide. Mark recommendations as proposals, not decisions. Skip inapplicable branches and revisit earlier decisions when new constraints affect them.
3. Keep a running decision record: confirmed choices and their rationale, rejected or deferred options, assumptions, dependencies, and unresolved questions. Reflect updates back at natural checkpoints without repeatedly presenting the entire record. Never silently turn an unanswered question into a confirmed choice.
4. If a capability or backend behavior is unknown, record it as unverified and ask who or what can establish it. Do not promise or design an enabled control for unsupported functionality. A declined question remains unresolved unless the user explicitly accepts a proposed default.
5. Finish with the handoff in the final stage. If the user pauses or cannot decide, provide the partial record and identify the blockers rather than filling gaps with invented decisions.

## 1. Product and constraints

Establish the product and audience, primary jobs, platforms and input methods, existing conversation experience, design system or branding, and any privacy, legal, security, or operational constraints. Identify the intended first release and what success means. For an existing product, distinguish what is already implemented from what is desired.

Map actual or planned support for text, attachments and file types, tools or web access, model selection, speech, commands, references, streaming, cancellation, and follow-up messages. Record ownership and verification needed for unknown capabilities. Discuss where required notices or stakeholder requests belong without assuming they must occupy composer space; preserve mandatory requirements.

**Checkpoint:** The product context, scope, known capabilities, and outstanding dependencies are recorded before choosing controls.

## 2. Core layout and hierarchy

Choose the primary action and copy appropriate to the task, such as Send, Submit, Create, or Talk. Compare text, icon, and combined buttons; an icon-only action needs an accessible name. Pick concise placeholder or helper text, while providing a persistent accessible label independent of the placeholder.

Discuss a restrained input and clear primary action as a starting point. Decide which secondary controls must be visible, which can use progressive disclosure such as a `+` menu, and which belong elsewhere. Consider discoverability, frequency of use, touch and keyboard access, and required notices before hiding anything. A model selector may be inline or grouped; if supported, decide how to show the current selection and meaningful model differences such as speed or cost without implying unverified capabilities.

Choose typography, responsive width, surface contrast, border, shadow, corners, and control alignment in the context of the design system. A system font, subtle elevation, a mobile input of at least 16 CSS pixels to avoid common iOS focus zoom, and a wide-screen maximum around 720–800 CSS pixels are starting points, not fixed requirements. Consider the actual viewport, text scaling, and platform rather than applying a fixed size blindly.

**Checkpoint:** The user has selected the main action, visual hierarchy, placement of supported controls, and responsive surface direction, or their unresolved choices are recorded.

## 3. Input and optional capabilities

Work through relevant branches in small batches:

- **Text:** Choose placeholder and spellcheck behavior, multiline growth and a maximum height or line count, internal scrolling, and whether the composer grows upward. Compare Enter to send with an explicit shortcut or button-only submission; define Shift+Enter, mobile newline/action keys, keyboard layouts, and IME composition so confirming composed text cannot accidentally send.
- **Attachments:** If supported, choose entry points, allowed types and limits, where previews appear, and accessible removal. Specify selection, validation, uploading, ready, failure, retry, and removal or cancellation states; describe what happens if removal during upload is not supported. Decide whether submission waits for uploads and how partial failures are surfaced. Keep touch removal available without hover.
- **Speech:** If supported, distinguish dictation into the draft from a full voice conversation. Choose entry point, permission and listening feedback, how to stop or cancel, transcript editing, and failure recovery. A shared voice/send slot is optional; define its accessible name and behavior for empty text, attachments, and each voice state if selected.
- **Large paste:** Decide whether to leave text inline, offer conversion, or automatically convert it to a compact chip; discuss threshold and discoverability. For any conversion, define an editable preview, reversible restoration, exact text preservation including whitespace and line endings, and how the original text reaches the backend. Do not silently truncate or change its meaning. One possible user preference is automatic, reversible conversion with editable preview and guaranteed exact preservation; confirm it for the current project rather than treating it as universal.
- **Drop, commands, and references:** If supported, decide whether file drop is limited to the input or covers the viewport, and how to communicate the target and avoid interfering with the rest of the page. For `/` commands and `@` references, define eligible items, filtering, keyboard and pointer selection, dismissal, insertion, and what happens for ordinary typed characters or unavailable items. Avoid intrusive suggestions.

**Checkpoint:** Each in-scope input has an agreed entry point, states, recovery, and supported semantics; other branches are explicitly deferred or out of scope.

## 4. Submission and conversation lifecycle

Define what constitutes a valid draft, including text-only, attachment-only, and whitespace cases; show why an action is unavailable. Agree on when submission is accepted, how to prevent duplicate sends, and what happens to draft text, attachments, and focus while awaiting acknowledgement. Preserve user content on validation, upload, network, or server failure and provide an actionable retry path. Account for uncertain delivery: retry only with actual backend deduplication/idempotency support or a way to reconcile whether the message was accepted, rather than assuming a timeout means it was not sent.

If generation is supported, decide the controls and accessible feedback for pending, streaming, complete, failed, and cancelled responses. Show Stop only if the backend supports cancellation; define what acknowledgement, partial output, and cancellation failure mean. Decide whether users can edit a separate next draft during generation, and whether sending it is blocked, queued, or supported concurrently. Do not describe a local draft as queued unless the backend actually accepts a queue. Preserve the next draft across completion, errors, and cancellation.

For a centered empty state and bottom-docked conversation, decide whether a transition is useful, when it occurs, and how to avoid layout jumps, lost focus, hidden controls, and motion problems. Otherwise choose a stable position. Consider a concise welcome or prompt starters only if they help the product's users.

**Checkpoint:** All supported submission and generation paths have explicit UI and backend semantics, including recovery and preservation of unsent content.

## 5. Accessibility and responsive review

Review the chosen design across narrow and wide viewports, mobile keyboards, zoom and text scaling, touch, keyboard-only use, screen readers, and reduced motion. Specify visible focus, logical focus order and restoration, meaningful labels, adequate contrast and touch targets, and non-hover access to controls. Define announcement timing for upload, errors, listening, and response states without announcing every streaming token. For menus, specify focus, navigation, selection, dismissal, and return to the triggering control.

Review edge cases for long text, long filenames, multiple attachments, unsupported or denied permissions, interrupted uploads, slow networks, and viewport changes. Resolve conflicts with prior choices or record what needs validation on real devices and assistive technology.

**Checkpoint:** Every selected feature has a responsive and accessible interaction, with unverified behavior and testing needs recorded.

## 6. Decision record and implementation handoff

Present a coherent handoff, tailored to the chosen scope:

1. **Context and scope:** user goals, platforms, first-release boundaries, and verified capabilities.
2. **Decisions:** layout, copy, controls, interaction choices, rationale, and alternatives deferred or rejected. Separate confirmed decisions from proposals and assumptions.
3. **Behavior and states:** input, attachments, optional voice and menus, submission, generation, error recovery, focus, responsive behavior, and accessibility as applicable. Include backend contracts and dependencies, including what happens to drafts and uploads across failures.
4. **Acceptance criteria:** observable outcomes for the selected features, keyboard and touch interactions, accessibility, preservation of content, and failure paths; identify device or assistive-technology checks where needed.
5. **Open questions and implementation sequence:** unresolved decisions, owners or verification steps where known, risks, and a sensible order for a future implementation session.

Ask the user to confirm or correct the handoff using the available question tool. Preserve unresolved items if confirmation is unavailable, then stop; implementation requires a separate explicit request.
