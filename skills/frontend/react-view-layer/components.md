# Show and LoaderGate

Starting implementations for a project that has neither. Put them in the shared UI layer, next to the UI-kit wrappers.

Both accept children as a function. React builds children elements before the wrapper decides whether to render them, so content that reads a value that may be missing must sit inside a function: the function runs only after the check passes.

## Show

```tsx
import type { ReactNode } from 'react';

type Present<T> = Exclude<T, null | undefined | false>;

type ShowProps<T> = {
  when: T;
  fallback?: ReactNode;
  children: ReactNode | ((value: Present<T>) => ReactNode);
};

export function Show<T>({ when, fallback = null, children }: ShowProps<T>) {
  if (when === null || when === undefined || when === false) {
    return <>{fallback}</>;
  }
  return <>{typeof children === 'function' ? children(when as Present<T>) : children}</>;
}
```

`when={0}` and `when={''}` render the children: only `null`, `undefined` and `false` hide them. Convert a count to a boolean at the view model (`hasTasks`), not in the JSX.

## LoaderGate

```tsx
import type { ReactNode } from 'react';

type LoaderGateProps = {
  isLoading: boolean;
  fallback: ReactNode;
  children: ReactNode | (() => ReactNode);
};

export function LoaderGate({ isLoading, fallback, children }: LoaderGateProps) {
  if (isLoading) {
    return <>{fallback}</>;
  }
  return <>{typeof children === 'function' ? children() : children}</>;
}
```

`fallback` is the skeleton or spinner that has the shape of the content, so the layout does not jump when loading ends.
