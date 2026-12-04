# React block for CODING_STANDARDS.md

Copy the block below into the project's `CODING_STANDARDS.md`, at the repo root, and adapt the paths. It holds only the rules that need judgement; ESLint enforces the mechanical ones ([eslint.md](eslint.md)), so the reviewer skips those.

```markdown
## React components

Components are a passive view. Lint enforces the mechanical part in `src/features/**/*.tsx`:
no raw HTML tags outside `*Layout.tsx`, no UI-kit imports, no effects, no requests,
no nested ternaries, no visibility props. The rules below need a reviewer.

- **View model.** The feature's state, actions, effects, requests and data mapping
  live in a `use<Feature>ViewModel` hook in a `.ts` file. Domain rules are plain
  functions outside React. A component may keep local UI state that no other code
  reads (an open flag, an input draft).
- **One responsibility per module.** A module that mixes state, requests, effects,
  normalization, domain logic and utilities is split: API client, mapper, domain
  function, view model, view.
- **Screen-role names.** A component's name says its role on the screen
  (`TaskStatusSelect`, `ClearFiltersButton`). Generic names (`Item`, `Wrapper`,
  `Container`, `Component2`) are violations.
- **Entry point.** Each feature exports one entry component from its `index.ts`.
  Its JSX reads top to bottom as an outline of the screen.
- **Layout apart from UI.** Page grid, spacing between blocks and widths live in
  `*Layout` components. A reusable component has no outer margin, position or
  fixed width.
- **Slots over prop drilling.** A prop or callback forwarded through two or more
  components that do not use it becomes `children`, a named slot prop (`actions`,
  `emptyState`) or a render prop.
- **Show and LoaderGate children.** When the content reads the checked value, it is
  passed as a function (`{(user) => ...}`), so it runs only after the check.
```
