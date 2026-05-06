---
layout: default
---

# Why isn't that working?

<div class="grid grid-cols-[66%_33%] mt-6 items-start">

<div>

```vue
<Table :data="typedData" v-slot="{ Column }">
  <Column prop="firstName" />
  <Column prop="age" />
</Table>
```


<div class="callout callout-red mt-7 text-left">
Failed to resolve component: <code>Column</code> 
If this is a native custom element, make sure to exclude it from component resolution via <code>compilerOptions.isCustomElement</code>.
</div>


<div class="panel mt-4 text-left">
Would be useful though:

 - Table can expose a typed Column that only allows defined fields as prop
 - Headless components can expose specialized componnets

</div>



</div>

<div>

<div class="w-44 h-44 flex items-center justify-center bg-white rounded mx-auto">
    <img src="https://api.qrserver.com/v1/create-qr-code/?size=168x168&data=github.com%2Fvuejs%2Fcore%2Fissues%2F8553" />
</div>

</div>
</div>
