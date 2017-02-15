# Button

The workhorse action element.

## Props

| prop      | type                          | default   |
|-----------|-------------------------------|-----------|
| variant   | `primary`\|`secondary`\|`danger` | `primary` |
| size      | `sm`\|`md`\|`lg`             | `md`      |
| disabled  | boolean                       | false     |
| type      | `button`\|`submit`\|`reset`   | `button`  |
| onClick   | (e) => void                   | —         |

## Examples

```jsx
<Button variant="danger" size="sm">Delete</Button>
<Button variant="secondary" type="submit">
  Save changes
</Button>
```

## Theming

Buttons read `--fs-color-brand-500/600` and
`--fs-radius-md`. Override on a wrapper to
retheme:

```css
.brand { --fs-color-brand-500: #7a3fd4; }
```
