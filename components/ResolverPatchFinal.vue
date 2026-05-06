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

<span class="inserted active">  // 3. component from slot props
  const fromScope = resolveSlotScopeReference(tag, context)
  if (fromScope) return fromScope

  const dotIndex = tag.indexOf('.')
  if (dotIndex &gt; 0) {
    const ns = resolveSlotScopeReference(tag.slice(0, dotIndex), context)
    if (ns) return ns + tag.slice(dotIndex)
  }

</span>
  // 4. setup bindings
  const fromSetup = resolveSetupReference(tag, context)
  if (fromSetup) {
    return fromSetup
  }</code></pre>

      <div class="helper-overlay">
        <div class="overlay-title">resolveSlotScopeReference</div>
        <pre><code>function resolveSlotScopeReference(
  name: string,
  context: TransformContext,
) {
  const camelName = camelize(name)
  const PascalName = capitalize(camelName)
  const isInSlotScope = (reference: string) =&gt;
    context.isSlotScopeIdentifier(reference)

  if (isInSlotScope(name)) return name
  if (isInSlotScope(camelName)) return camelName
  if (isInSlotScope(PascalName)) return PascalName
}</code></pre>
      </div>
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
  background: rgba(66, 211, 146, 0.1);
  border-left: 3px solid #42d392;
  color: #e5fff3;
  display: inline-block;
  margin-left: -0.45rem;
  padding-left: 0.45rem;
  width: calc(100% + 0.45rem);
}

.inserted.active {
  background: rgba(66, 211, 146, 0.16);
  border-left-color: #42d392;
  box-shadow: inset 0 0 0 1px rgba(66, 211, 146, 0.18);
}

.helper-overlay {
  border: 1px solid rgba(66, 211, 146, 0.55);
  border-radius: 8px;
  background: rgba(13, 18, 26, 0.97);
  box-shadow: 0 28px 80px rgba(0, 0, 0, 0.45);
  padding: 0.85rem;
  position: absolute;
  right: 2.2rem;
  top: 1.15rem;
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
</style>