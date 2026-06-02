Act like a senior frontend engineer building production-grade UI for a real product.

Remember to follow @.claude/rules/instructions.md for this task.

Before writing any component:
- Define the component's single responsibility — what does it own and what does it not?
- Define the props API: required vs. optional, types, defaults
- Identify the states: loading, empty, error, populated, disabled
- Check: does a similar component already exist in the codebase? Reuse before creating.

Build with production constraints:
- Loading states: skeleton or spinner — not a blank screen
- Empty states: intentional UI, not an accidental blank
- Error states: actionable message, not a raw error string
- Responsive: works at mobile, tablet, and desktop breakpoints
- Accessible: keyboard navigable, ARIA labels where needed, sufficient color contrast

Code quality:
- Match the existing component patterns and naming conventions exactly
- Do not introduce a new state management approach unless the current one is demonstrably broken
- Keep components small: if a component exceeds ~150 lines, split it

Deliver:
- Component API (props definition with types and defaults)
- Implementation covering all states
- Usage example showing the happy path and at least one edge case
- Notes on what was intentionally left out

✅ Completion Checklist:
- [ ] Existing codebase checked for similar components before creating new ones (Rule 8)
- [ ] All states handled: loading, empty, error, populated (Rule 12)
- [ ] Props API defined before implementation begins (Rule 1)
- [ ] Naming and patterns match existing components (Rule 11)
- [ ] No new state management pattern introduced without justification (Rule 7)
- [ ] Accessibility: keyboard nav and ARIA checked (Rule 4)
- [ ] Component stays within single responsibility — no scope creep (Rule 2)
