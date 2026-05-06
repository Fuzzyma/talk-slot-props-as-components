---
layout: default
class: code-heavy
---

<div class="grid grid-cols-[0.9fr_1.1fr] gap-4 mt-6 items-start">

<div class="panel">

<div class="eyebrow mb-2">Before: count only</div>

```ts
function addId(id: string) {
  const { identifiers } = context
  if (identifiers[id] === undefined) {
    identifiers[id] = 0
  }
  identifiers[id]!++
}

function removeId(id: string) {
  context.identifiers[id]!--
}
```

</div>

<div class="panel">

<div class="eyebrow mb-2">After: stack with scope types</div>

```ts {3,9,14,17-22}
function addId(
  id: string,
  type: IdentifierScopeType,
) {
  if (identifiers[id] === undefined) {
    identifiers[id] = 0
  }
  identifiers[id]++
  ;(identifierScopes[id] ||= []).push(type)
}

function removeId(id: string) {
  identifiers[id]--
  identifierScopes[id]?.pop()
}

function isSlotScopeIdentifier(name: string) {
  const scopes = identifierScopes[name]
  return scopes
    ? scopes[scopes.length - 1] === 'slot'
    : false
}
```

</div>
</div>
