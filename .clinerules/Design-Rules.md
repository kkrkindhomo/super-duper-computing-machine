# UI & Design Rules (Strict)
- NEVER use generic bubbly AI/SaaS styling.
- FORBIDDEN Tailwind classes: `rounded-md`, `rounded-lg`, `rounded-xl`, `rounded-2xl`, `rounded-3xl`, `shadow-lg`, `shadow-xl`, `shadow-2xl`, `backdrop-blur`, `hover:scale-*`, `hover:-translate-y-*`.
- Use sharp, rectangular geometry everywhere: `rounded-none` (0px) or max `rounded-[2px]` (2px) for cards, buttons, inputs, avatars, badges, and modals. (`rounded-full` is ONLY allowed on the Light/Dark toggle switch).
- Use crisp 1px borders instead of heavy drop shadows or glowing effects.
- Keep spacing compact and dense like a classic structured forum (prefer `p-3`/`p-4` and `gap-3`/`gap-4` over large whitespace).
- Hover states must be subtle color or border transitions only (`transition-colors duration-150`).