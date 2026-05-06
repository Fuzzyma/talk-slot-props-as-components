---
layout: default
---

# Fix 2: vSlot.ts passes type

<div class="mt-6">


```diff
 export const trackSlotScopes: NodeTransform = (node, context) => {
   if (
     node.type === NodeTypes.ELEMENT &&
     (node.tagType === ElementTypes. COMPONENT ||
       node.tagType === ElementTypes. TEMPLATE)
   ) {
     // We are only checking non-empty  v-slot here
     // since we only care about slots  that introduce scope variables.
     const vSlot = findDir(node, 'slot')
     if (vSlot) {
       const slotProps = vSlot.exp
-       slotProps && context.addIdentifiers(slotProps)
+       slotProps && context.addIdentifiers(slotProps, 'slot')
       }
       context.scopes.vSlot++
       return () => {
         slotProps && context.removeIdentifiers(slotProps)
         context.scopes.vSlot--
       }
     }
   }
 }
```

</div>
