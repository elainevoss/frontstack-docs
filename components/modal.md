# Modal

Overlay + panel. Esc and overlay click close.

## Props

| prop    | type      | default |
|---------|-----------|---------|
| open    | boolean   | false   |
| onClose | () => void | —      |
| title   | string    | ""      |

## Example

```jsx
const [open, setOpen] = React.useState(false);

<Button onClick={() => setOpen(true)}>Open</Button>
<Modal open={open} onClose={() => setOpen(false)}
       title="Confirm">
  <p>Are you sure?</p>
</Modal>
```

## Notes

* 2016: rendered inline (no portal in React 15)
* 2017+: portal to document.body
* focus is trapped on open
