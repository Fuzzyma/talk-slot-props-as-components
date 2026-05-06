---
layout: default
---

# Allow different casings

```ts
function resolveSlotScopeReference(name: string, context: TransformContext) {
  const camelName = camelize(name)
  const PascalName = capitalize(camelName)
  const isInSlotScope = (reference: string) =>
    context.isSlotScopeIdentifier(reference)

  if (isInSlotScope(name)) return name
  if (isInSlotScope(camelName)) return camelName
  if (isInSlotScope(PascalName)) return PascalName
}
```

<table class="mini-table mt-6">
  <thead>
    <tr><th>Template</th><th>Slot value</th><th>Emits</th></tr>
  </thead>
  <tbody>
    <tr><td><span class="mono-chip">&lt;Foo /&gt;</span></td><td><span class="mono-chip chip-slot">Foo</span></td><td><span class="mono-chip chip-slot">Foo</span></td></tr>
    <tr><td><span class="mono-chip">&lt;foo-bar /&gt;</span></td><td><span class="mono-chip chip-slot">fooBar</span></td><td><span class="mono-chip chip-slot">fooBar</span></td></tr>
    <tr><td><span class="mono-chip">&lt;slot-props.Foo /&gt;</span></td><td><span class="mono-chip chip-slot">slotProps</span></td><td><span class="mono-chip chip-slot">slotProps.Foo</span></td></tr>
  </tbody>
</table>
