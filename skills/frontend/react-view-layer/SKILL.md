---
name: react-view-layer
description: "React components as a passive view layer: view models, UI-kit wrappers, layout components, Show/LoaderGate, slots. Use when writing, editing or reviewing React components or a feature's UI, or when setting up lint or coding standards for a React project."
---

# React view layer

A React component is a **passive view**: it reads a view model and renders project components. Everything else (state that other code reads, requests, effects, data mapping, domain rules) lives outside the `.tsx` file.

## Before writing

1. Read the project's `CODING_STANDARDS.md`. Its React rules override this skill. When it has no React block, tell the user and offer [standards.md](standards.md) as the block to add.
2. Find the project's existing building blocks: `Show`, `LoaderGate`, the wrappers over the UI kit, the layout components, and an existing `use<Feature>ViewModel` hook to copy. Reuse them. When one is missing, create it once in the shared UI layer, from [components.md](components.md) for `Show` and `LoaderGate`.

Done when you can name the view model hook, the wrappers and the layout component the change uses.

## Rules

**Passive view.** The `.tsx` file renders. A `use<Feature>ViewModel` hook in a `.ts` file owns the feature's state and actions, runs its effects and requests, and maps server data to view data. Domain rules are plain functions outside React that the view model calls. Local UI state that no other code reads (a dropdown's open flag, an input's draft text) may stay in the component.

**One responsibility per module.** A module that mixes state, requests, effects, normalization, domain logic and utilities is a God Object. Give each its own home: an API client, a mapper, a domain function, the view model, the view.

**UI kit behind wrappers.** Feature code renders project components (`Button`, `TeamSelect`, `SearchInput`). Raw HTML tags, styling classes and imports from the UI kit (`@/components/ui/*` for shadcn/ui) appear only inside the wrappers of the shared UI layer and inside layout components (`*Layout.tsx`).

**Screaming names, top-down read.** Name each component after its role on the screen: `TaskStatusSelect`, `ClearFiltersButton`, `StatsLayout`. The feature has one entry point (`<Feature>Page`, exported from the feature's `index.ts`), and its JSX reads top to bottom as an outline of the screen.

**Layout apart from UI.** Layout components own the page grid: position, spacing between blocks, widths. A reusable component has no outer margin, position or fixed width; the layout that holds it places it.

**Show and LoaderGate for conditions.** Conditional rendering goes through `Show` and loading through `LoaderGate`, each one level deep, never a nested ternary. When the content reads the checked value, pass it as a function, so it runs only after the check passes:

```tsx
<Show when={vm.user}>{(user) => <UserCard name={user.name} />}</Show>
```

`<Show when={vm.user}><UserCard name={vm.user.name} /></Show>` crashes on `undefined`: React evaluates children before `Show` runs.

**Visibility at the call site.** The parent decides whether a component renders, with `Show`. A component renders whenever it is mounted; it takes no `isVisible`, `visible` or `shouldRender` prop.

**Slots against prop drilling.** Pass elements in from outside: `children` for the main content, named slot props (`actions`, `emptyState`, `error`) for the rest. Use a render prop when the slot needs data from inside the component. The entry point then shows which components render where, without a chain of forwarded props and callbacks.

## Example

```tsx
export function TasksPage() {
  const vm = useTasksViewModel();

  return (
    <TasksLayout
      stats={<TaskStats summary={vm.summary} />}
      filters={
        <TaskFilters>
          <SearchInput value={vm.query} onChange={vm.setQuery} />
          <TeamSelect value={vm.team} onChange={vm.setTeam} />
          <Show when={vm.hasFilters}>
            <ClearFiltersButton onClick={vm.clearFilters} />
          </Show>
        </TaskFilters>
      }
      content={
        <LoaderGate isLoading={vm.isLoading} fallback={<TaskListSkeleton />}>
          {() => <TaskList tasks={vm.tasks} emptyState={<NoTasksMessage />} />}
        </LoaderGate>
      }
      pagination={<Pagination page={vm.page} onChange={vm.setPage} />}
    />
  );
}
```

## Enforcement

The mechanical rules (raw tags and UI-kit imports in feature code, effects and requests in `.tsx`, nested ternaries, visibility props) belong in ESLint: [eslint.md](eslint.md) holds the config. The judgement rules belong in the project's `CODING_STANDARDS.md`, where `code-review` reads them: [standards.md](standards.md).

Done when the change passes lint, and every rule above holds for each component the change touches.
