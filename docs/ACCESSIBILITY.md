# Accessibility

Rozumari (ローズマリー) is an IoT medication box and medication-management system designed to support older adults, patients, and caregivers. Accessibility is part of the product's usability and safety work: people should be able to understand medication schedules, device states, and dispensing alerts without relying on a single interaction method or sense.

This document describes accessibility expectations for the web application, mobile application, embedded firmware, device interactions, notifications, and project documentation. It is a development guideline, not a claim that every interface currently conforms to every requirement.

## Scope

Apply these guidelines to:

- The web application in `apps/web`
- The mobile application in `apps/mobile`
- Shared interface components in `packages/ui`
- Firmware and on-device interactions, including the LCD, buttons, buzzer, sensors, and physical compartments
- Notification content and other user-facing messages
- Project documentation, diagrams, screenshots, and demonstration media

## Core principles

- **Perceivable:** Present important information in more than one way where practical. Do not communicate medication or device status through color or sound alone.
- **Operable:** Make digital controls usable with supported input methods, including keyboard and assistive technology. Avoid interactions that require precise movement.
- **Understandable:** Use familiar, consistent language for medication, compartments, schedules, and device states. Explain errors and the next useful action.
- **Robust:** Use platform semantics and accessibility APIs so assistive technologies can identify controls, names, roles, values, and state.

## Interface requirements

### Structure, navigation, and focus

- Use semantic HTML for page landmarks, headings, lists, tables, forms, and dialogs.
- Give every interactive control a descriptive accessible name and the correct role and state.
- Maintain a logical reading order and keyboard navigation order.
- Ensure web functionality does not depend on hover, drag-and-drop, or precise pointer movement.
- Keep keyboard focus visible. When a dialog, menu, or popover opens, move focus appropriately; when it closes, return focus to a predictable control.
- Avoid positive `tabindex` values and do not remove focus outlines without an equivalent visible indicator.
- Do not use an icon by itself when its meaning or action would be unclear to a screen-reader user.

### Forms and medication information

- Provide persistent visible labels; placeholder text must not be the only label.
- Associate instructions, validation errors, and status messages with the relevant form controls.
- Announce important dynamic updates through appropriate live regions without creating excessive announcements.
- Identify the medication, compartment, quantity, schedule, date, and time clearly wherever they affect an action.
- Use plain, consistent language. Avoid relying on abbreviations or color-coded labels without an explanation.
- Preserve entered values when validation fails.
- Ask for confirmation before destructive or consequential actions, and describe what will happen before the user confirms.

### Visual presentation

- Maintain sufficient contrast for text, controls, icons, borders, and status indicators.
- Support text resizing and browser zoom without clipping content or losing functionality.
- Allow layouts to reflow on narrow screens and when system text size is increased.
- Use readable text sizes, adequate spacing, and touch targets suitable for users with limited dexterity.
- Do not use flashing content or unnecessary motion. Respect the operating system's reduced-motion preference and provide a low-motion experience.
- Do not convey success, warning, error, or dispensing status by color alone; pair color with text, shape, or a meaningful icon.

### Device controls and physical interaction

- Make buttons and physical controls distinguishable by position, shape, label, or other consistent cues where feasible.
- Avoid requiring users to press and hold, perform rapid sequences, or use fine motor movements unless essential to safe operation.
- Provide clear feedback when a physical input is accepted, rejected, or unavailable.
- Ensure compartment labels and instructions are understandable and remain associated with the correct compartment.
- Consider reach, viewing angle, lighting, and the possibility that a user may have reduced vision, hearing, or dexterity.
- Do not imply that a compartment sensor or dispensing event confirms that a person has swallowed the medication.

### Audio and device alerts

- Never use sound as the only way to communicate a reminder, warning, or error.
- Pair audible reminders with visible information on the device or in the application where supported.
- Make buzzer patterns distinguishable and document their meaning. Avoid patterns that are unnecessarily long, startling, or difficult to stop.
- Keep LCD messages concise, high-contrast, and readable at the expected viewing distance.
- Where the platform supports it, provide configurable alert volume, notification behavior, or haptic alternatives.
- Ensure critical information remains available after an alert ends, rather than disappearing before the user can read it.

### Notifications and messages

- Use concise, specific notification titles and messages.
- State the relevant medication, compartment, scheduled time, device, and required action when applicable and safe to disclose.
- Distinguish a reminder from a confirmed device event, a dispensing failure, or a synchronization problem.
- Provide a text equivalent for information conveyed through an image, icon, or sound.
- Avoid wording that suggests medication was taken when the system only observed a dispensing or collection-related event.
- Do not expose sensitive medication details on a lock screen unless the user-facing product provides an appropriate privacy setting.

## Implementation checklist

Before merging a change that affects a user-facing interface or device interaction:

- [ ] Check semantic structure, accessible names, roles, values, and states.
- [ ] Test web flows using only a keyboard and verify visible focus.
- [ ] Test text resizing and browser zoom, including at 200%.
- [ ] Test with screen readers available on supported platforms.
- [ ] Verify that errors and dynamic status updates are associated with the relevant controls and announced appropriately.
- [ ] Verify that status is not communicated by color or sound alone.
- [ ] Check dialog, menu, and popover focus management.
- [ ] Check reduced-motion behavior and avoid unnecessary animation.
- [ ] Verify that device alerts have a visible equivalent and remain understandable after the sound ends.
- [ ] Review LCD text, physical controls, compartment cues, and buzzer patterns in realistic lighting and noise conditions.
- [ ] Check documentation images, diagrams, and videos for useful text alternatives, captions, or transcripts.

## Testing guidance

### Web

Use browser accessibility tools for automated checks, then manually test with a keyboard and screen reader. Automated tools can identify some structural and naming problems, but they do not establish that a workflow is understandable or usable.

Prioritize these flows:

1. Sign-in and account recovery
2. Creating and editing medication schedules
3. Configuring devices and compartments
4. Reviewing dispensing status and schedule progress
5. Reading notifications and notification history
6. Handling confirmation, validation, and error dialogs

### Mobile

Test with VoiceOver and TalkBack on supported devices. Verify screen-reader reading order, control labels, dynamic text sizing, touch target size, focus behavior, and the accessibility of notification content and actions.

### Firmware and hardware

Perform hands-on checks for:

- LCD readability in low light and direct sunlight
- Text size, contrast, and viewing angle
- Button identification and ease of operation
- Buzzer audibility and whether its patterns are distinguishable
- Clear visual and physical identification of compartments
- Feedback when dispensing, collection, or synchronization fails
- Safe and understandable behavior when a reminder is missed

Test with people who represent the intended range of users where practical. A desk-based review cannot fully assess physical accessibility.

## Content and media

- Use descriptive link text rather than phrases such as “click here.”
- Provide concise alternative text for informative images; use empty alternative text for purely decorative images.
- Add captions and transcripts to instructional or demonstration videos when speech or meaningful audio is present.
- Do not rely on diagrams, screenshots, or color coding alone to explain setup, medication handling, or safety behavior.
- Write instructions in short, direct sentences and explain technical terms when they are necessary.
- When reporting an accessibility barrier, include the affected application or device, platform and version, assistive technology (if used), steps to reproduce, and the expected versus actual behavior. Do not include personal or sensitive medication information.

## Standards and limitations

For web content, the project uses **WCAG 2.2 Level AA** as a design and testing target. Mobile interfaces should also follow the relevant Android and iOS accessibility guidance. Embedded-device requirements need to be assessed in the context of the physical display and controls.

These targets do not mean that Rozumari is certified or fully conformant. Accessibility should be reviewed continuously as interfaces and hardware evolve. Because the system is used for medication-related tasks, safety-critical behavior must also be evaluated with intended users and caregivers. An accessible interface does not by itself guarantee correct dispensing, medication adherence, or safe clinical use.
