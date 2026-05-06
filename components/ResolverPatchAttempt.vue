<script setup lang="ts">
import { computed } from "vue";
import { useNav } from "@slidev/client";
import { CodeBlockWrapper } from "@slidev/client/builtin";

const { clicks } = useNav();
const stage = computed(() => Math.min(clicks.value, 2));
</script>

<template>
  <div class="patch-grid">
    <div class="terminal-card patch-window">
      <div class="terminal-bar">
        <span class="dot"></span>
        <span class="dot"></span>
        <span class="dot"></span>
        <span>transformElement.ts · resolveComponentType()</span>
      </div>

      <pre
        class="patch-code"
      ><code>  // 2. built-in components
  const builtIn = isCoreComponent(tag) || context.isBuiltInComponent(tag)
  if (builtIn) {
    if (!ssr) context.helper(builtIn)
    return builtIn
  }

<span v-if="stage >= 1" class="inserted">  // 3. component from slot props
  const fromScope = resolveScopeReference(tag, context)
  if (fromScope) return fromScope

  const dotIndex = tag.indexOf('.')
  if (dotIndex &gt; 0) {
    const ns = resolveScopeReference(tag.slice(0, dotIndex), context)
    if (ns) return ns + tag.slice(dotIndex)
  }

</span>
  // {{ stage >= 1 ? '4' : '3' }}. setup bindings
  const fromSetup = resolveSetupReference(tag, context)
  if (fromSetup) {
    return fromSetup
  }</code></pre>

      <Transition name="overlay-pop">
        <div v-if="stage >= 2" class="helper-overlay">
          <div class="overlay-title">resolveScopeReference</div>
          <pre><code>function resolveScopeReference(
  name: string,
  context: TransformContext,
) {
  const identifiers = context.identifiers
  const camelName = camelize(name)
  const PascalName = capitalize(camelName)
  const isInScope = (reference: string) =&gt;
    (identifiers[reference] || 0) &gt; 0

  if (isInScope(name)) return name
  if (isInScope(camelName)) return camelName
  if (isInScope(PascalName)) return PascalName
}</code></pre>
        </div>
      </Transition>
    </div>
  </div>
</template>

<style scoped>
.patch-grid {
  gap: 1rem;
  margin-top: 1.4rem;
}

.patch-window {
  overflow: hidden;
  position: relative;
}

.patch-code {
  color: #edf3ff;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.72rem;
  line-height: 1.33;
  margin: 0;
  padding: 1rem;
  white-space: pre-wrap;
}

.inserted {
  background: rgba(246, 193, 119, 0.1);
  border-left: 3px solid #f6c177;
  color: #fff4d1;
  display: inline-block;
  margin-left: -0.45rem;
  padding-left: 0.45rem;
  width: calc(100% + 0.45rem);
}

.helper-overlay {
  border: 1px solid rgba(66, 211, 146, 0.55);
  border-radius: 8px;
  background: rgba(13, 18, 26, 0.97);
  box-shadow: 0 28px 80px rgba(0, 0, 0, 0.45);
  padding: 0.85rem;
  position: absolute;
  right: 2.2rem;
  top: 5.15rem;
}

.overlay-title {
  color: #42d392;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.78rem;
  margin-bottom: 0.45rem;
}

.helper-overlay pre {
  margin: 0;
}

.helper-overlay code {
  color: #edf3ff;
  display: block;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.67rem;
  line-height: 1.32;
  white-space: pre-wrap;
}

.patch-notes {
  display: flex;
  flex-direction: column;
  min-height: 29rem;
}

.patch-notes h2 {
  color: #f4f7ff;
  font-size: 1.35rem;
  line-height: 1.15;
  margin: 0.55rem 0 0;
}

.patch-notes p {
  color: #c8d3f5;
  font-size: 0.98rem;
  line-height: 1.55;
  margin: 0.75rem 0 0;
}

.note-stack {
  display: grid;
  gap: 0.65rem;
  margin-top: auto;
}

.note-card {
  border: 1px solid rgba(198, 210, 255, 0.16);
  border-radius: 8px;
  color: #aeb9d9;
  font-size: 0.88rem;
  line-height: 1.42;
  padding: 0.7rem;
  transition:
    border-color 160ms ease,
    background 160ms ease,
    color 160ms ease;
}

.note-card.active {
  border-color: rgba(246, 193, 119, 0.65);
  background: rgba(246, 193, 119, 0.1);
  color: #fff4d1;
}

.overlay-pop-enter-active,
.overlay-pop-leave-active {
  transition:
    opacity 180ms ease,
    transform 180ms ease;
}

.overlay-pop-enter-from,
.overlay-pop-leave-to {
  opacity: 0;
  transform: translateY(0.6rem) scale(0.985);
}
</style>
