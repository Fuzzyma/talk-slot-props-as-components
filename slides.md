---
theme: seriph
title: "Slot Props as Components"
info: |
  ## Slot Props as Components

  A technical meetup talk about Vue compiler PR #13573 / issue #8553: why slot-provided component values used to fall through to component asset lookup, and how typed identifier scope tracking adds the missing feature.
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
duration: 20min
layout: intro
---

<div class="cover-grid">
  <div class="title-stack text-left">
    <div class="eyebrow">Vue compiler deep dive</div>
    <h1>Slot Props as <span class="accent">Components</span></h1>
    <p>...and where to find them</p>
  </div>
  <div class="terminal-card text-left">
    <div class="terminal-bar"><span class="dot"></span><span class="dot"></span><span class="dot"></span><span>template.vue</span></div>

```vue
<Table :data="rows" v-slot="{ Column }">
  <Column prop="name" />
</Table>
```

  </div>
</div>

<!--
This talk is about a very small-looking compiler change with a surprisingly good story.

The question is simple: if a slot gives me a component called Column, why can I not render <Column /> like any other component value?

We will start from the user-facing failure, then trace the old compiler path, then land on the exact code changes that make it work.
-->

---
src: ./pages/01-speaker-intro.md
---

---
src: ./pages/02-why-isnt-that-working.md
---

---
src: ./pages/03-resolver-walkthrough.md
---

---
src: ./pages/04-first-idea-resolve-identifiers-as-components.md
---


---
src: ./pages/05-first-resolver-attempt.md
---

---
src: ./pages/06-how-identifiers-are-tracked.md
---

---
src: ./pages/07-not-all-identifiers-are-equal.md
---

---
src: ./pages/08-typed-scope-stack.md
---

---
src: ./pages/09-scope-stack-mechanics.md
---

---
src: ./pages/10-vslot-passes-type.md
---

---
src: ./pages/11-type-is-tracked-as-well.md
---

---
src: ./pages/12-final-solution.md
---

---
src: ./pages/13-allow-different-casings.md
---

---
src: ./pages/14-result.md
---