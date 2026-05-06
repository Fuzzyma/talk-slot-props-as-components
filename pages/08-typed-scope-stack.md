---
layout: default
---

# Fix 1: keep the count, add the type

<div class="diff-grid mt-6">

<div>

```ts
type IdentifierScopeType = 'local' | 'slot'

export interface TransformContext {
  identifiers: { [name: string]: number | undefined }
  identifierScopes: {
    [name: string]: IdentifierScopeType[] | undefined
  }

  addIdentifiers(exp, type?: IdentifierScopeType): void
  isSlotScopeIdentifier(name: string): boolean
}
```

</div>

<div class="panel text-left">
<div class="eyebrow">Two different questions</div>

`identifiers` stays as is

`identifierScopes` added to record type of identifier

<div class="mt-5 flex gap-2 flex-wrap">
  <span class="mono-chip chip-local">local: v-for, params</span>
  <span class="mono-chip chip-slot">slot: v-slot props</span>
</div>
</div>

</div>
