---
layout: default
class: code-heavy
---

# How identifiers are tracked

<div class="grid grid-cols-2 gap-4 mt-5 items-start">

<div>

```ts
addIdentifiers(exp) {
  if (isString(exp)) {
    addId(exp)
  } else if (exp.identifiers) {
    exp.identifiers.forEach(addId)
  } else if (exp.type === NodeTypes.SIMPLE_EXPRESSION) {
    addId(exp.content)
  }
},

removeIdentifiers(exp) {
  if (isString(exp)) {
    removeId(exp)
  } else if (exp.identifiers) {
    exp.identifiers.forEach(removeId)
  } else if (exp.type === NodeTypes.SIMPLE_EXPRESSION) {
    removeId(exp.content)
  }
},
```

</div>

<div>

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

</div>
