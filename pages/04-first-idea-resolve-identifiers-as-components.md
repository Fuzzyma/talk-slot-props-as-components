---
layout: default
---

# First idea: resolve identifiers as components

<div class="two-grid mt-6 items-start">

<div>

```vue
<Example v-slot="{ Foo, msg }">
  <Foo>{{ msg }}</Foo>
</Example>
```

```ts
// the compiler already tracks local names
identifiers = {
  Foo: 1,
  msg: 1,
}
```

</div>

<div class="panel text-left">
  <div class="eyebrow">Already existing machinery</div>
  Identifier tracking already exists so vue knows what identifiers are accessible in a certain scope

  <div class="mt-4 flex gap-2 flex-wrap">
    <span class="mono-chip chip-slot">Foo from v-slot</span>
    <span class="mono-chip chip-slot">msg from v-slot</span>
    <span class="mono-chip chip-local">item from v-for</span>
    <span class="mono-chip chip-resolve">outside -> _ctx.outside</span>
  </div>
</div>

</div>

<div class="callout mt-7 text-left">
If the tag name is an identifier, compile <code>&lt;Foo /&gt;</code> as the value <code>Foo</code> instead of falling through to <code>_resolveComponent("Foo")</code>.
</div>
