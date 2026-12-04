# ESLint config for the view layer

Flat config that enforces the mechanical rules of the skill in feature view files. Adapt the three globs at the top to the project's layout. Each message names the reason and the fix, because the agent reads it at the moment of the violation.

Tested with ESLint 9.27 and `eslint-plugin-react` 7.37.5; the rule options also match ESLint 10.3.

```js
import react from 'eslint-plugin-react';

const FEATURE_VIEWS = ['src/features/**/*.tsx'];
const FEATURE_LAYOUTS = ['src/features/**/*Layout.tsx'];
const UI_KIT = ['@/components/ui', '@/components/ui/*'];

const RAW_TAGS = [
  'div', 'span', 'p', 'a', 'img', 'button', 'input', 'select', 'textarea', 'label', 'form',
  'ul', 'ol', 'li', 'table', 'h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'section', 'header', 'footer',
];

const viewOnly =
  'the .tsx file only renders: move it into the feature view model (use<Feature>ViewModel.ts)';

export default [
  {
    files: FEATURE_VIEWS,
    ignores: FEATURE_LAYOUTS,
    plugins: { react },
    rules: {
      'react/forbid-elements': ['error', {
        forbid: RAW_TAGS.map((element) => ({
          element,
          message: 'feature code renders project components: use a wrapper or layout component from the shared UI layer, or add one there',
        })),
      }],
    },
  },
  {
    files: FEATURE_VIEWS,
    rules: {
      'no-restricted-imports': ['error', {
        paths: [
          { name: 'react', importNames: ['useEffect', 'useLayoutEffect'], message: `effects belong outside the view: ${viewOnly}` },
          { name: 'axios', message: `requests belong in the API client, called from the view model: ${viewOnly}` },
        ],
        patterns: [
          { group: UI_KIT, message: 'import the UI kit only inside the wrappers of the shared UI layer, and render the wrapper here' },
        ],
      }],
      'no-restricted-syntax': ['error',
        {
          selector: "CallExpression[callee.name='fetch']",
          message: `requests belong in the API client, called from the view model: ${viewOnly}`,
        },
        {
          selector: "CallExpression[callee.object.name='React'][callee.property.name=/^use(Layout)?Effect$/]",
          message: `effects belong outside the view: ${viewOnly}`,
        },
        {
          selector: 'JSXOpeningElement[name.name=/^[A-Z]/] > JSXAttribute[name.name=/^(isVisible|visible|isShown|shouldShow|shouldRender)$/]',
          message: 'the parent decides visibility: wrap the component in <Show when={...}> and remove the prop',
        },
      ],
      'no-nested-ternary': 'error',
    },
  },
];
```

## Merging into an existing config

In flat config a later block that sets the same rule for the same file replaces its options; it does not merge them. When the project already sets `no-restricted-imports` or `no-restricted-syntax` for these files, add the entries above to the existing lists instead of adding a second block.

## What stays outside lint

God Objects, screen-role names, layout separation, outer margins on reusable components and slots against prop drilling need judgement. They go into the project's `CODING_STANDARDS.md` from [standards.md](standards.md), where `code-review` applies them.

## Existing violations

Turn the rules on as errors at once, and put existing violations into the ESLint bulk suppressions file (`eslint --suppress-all`, which writes `eslint-suppressions.json`). New code lands clean; old code is fixed through `debt` tickets.
