# Getting started

FrontStack is a React component library with a token
based theme. This page: install, import, first
component.

## Install

```
npm i frontstack
```

Peer: react >= 16.4 (v2+).

## First component

```jsx
import { Button } from "frontstack";

export function Demo() {
  return (
    <Button variant="primary" size="md"
            onClick={() => console.log("hi")}>
      Save
    </Button>
  );
}
```

## Theme

Tokens are exposed as CSS custom properties
(`--fs-color-brand-500`, ...). Override them on any
container to retheme a subtree.
