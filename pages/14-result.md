---
layout: center
class: text-center
---

# And all that just for this...

<div class="text-left">

```vue
<Example v-slot="{ Foo }">
  <Foo />
</Example>
```

</div>

<div class="diff-grid mt-8 text-left">

<div>

before:

```ts
_resolveComponent("Foo")
```

</div>

<div>

after:

```ts
_createVNode(Foo)
```

</div>
</div>

<a href="https://play.vuejs.org/#eNqVUbFOwzAQ/RXrli4lGWCqDBKgIsEACBi9ROm1uDi2ZTshUpV/5+wkJYIqUjNEd/fes5/vHeDW2qypEVbAfemkDcxjqO2N0ELLyhoX2LotKquQbZ2p2CLLhz7KFpHG816ZNDwggUVA6hjjo7a58MqEawEH9mAM6wQkNqOPx0E+tHw8nXqeT86CJQRfGr2Vu2zvjSbDhygQUJrKSoXuxQZptBewYgmJWKGU+X5Ks+BqXI7z8hPLrxPzvW/jTMCrQ4+uQQFHLBRuh6GH1+/P2FJ9BCuzqRWxZ8A39EbV0WNPu6v1hmxPeMntY1q61LsPv24Daj8+KhqNzC7xBdD672ee/mv3MrtKOqE72uIkvROhD5HHSMa4qR6ingt6I5tUUBmTZiuSUdz0F5DSjdn2pL+5Dhf8c3POdXM3dD9hXfYD">Vue Playground</a>
