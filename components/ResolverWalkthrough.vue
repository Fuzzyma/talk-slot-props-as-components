<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from "vue";
import { useNav } from "@slidev/client";

type SectionKey =
  | "signature"
  | "dynamic"
  | "builtIn"
  | "setup"
  | "self"
  | "asset";

const sections: Array<{
  key: SectionKey;
  label: string;
  code: string;
}> = [
  {
    key: "signature",
    label: "function boundary",
    code: `export function resolveComponentType(
  node: ComponentNode,
  context: TransformContext,
  ssr = false,
): string | symbol | CallExpression {
  let { tag } = node`,
  },
  {
    key: "dynamic",
    label: "1. dynamic component",
    code: `  // 1. dynamic component
  const isExplicitDynamic = isComponentTag(tag)
  const isProp = findProp(node, 'is', false, true /* allow empty */)
  if (isProp) {
    if (isExplicitDynamic) {
      let exp: ExpressionNode | undefined
      if (isProp.type === NodeTypes.ATTRIBUTE) {
        exp = isProp.value && createSimpleExpression(isProp.value.content, true)
      } else {
        exp = isProp.exp
        if (!exp) {
          // #10469 handle :is shorthand
          exp = createSimpleExpression(\`is\`, false, isProp.arg!.loc)
          exp = isProp.exp = processExpression(exp, context)
        }
      }
      if (exp) {
        return createCallExpression(
          context.helper(RESOLVE_DYNAMIC_COMPONENT),
          [exp],
        )
      }
    } else if (
      isProp.type === NodeTypes.ATTRIBUTE &&
      isProp.value!.content.startsWith('vue:')
    ) {
      tag = isProp.value!.content.slice(4)
    }
  }`,
  },
  {
    key: "builtIn",
    label: "2. built-ins",
    code: `  // 2. built-in components (Teleport, Transition, KeepAlive, Suspense...)
  const builtIn = isCoreComponent(tag) || context.isBuiltInComponent(tag)
  if (builtIn) {
    if (!ssr) context.helper(builtIn)
    return builtIn
  }`,
  },
  {
    key: "setup",
    label: "3. setup bindings",
    code: `  // 3. user component (from setup bindings)
  const fromSetup = resolveSetupReference(tag, context)
  if (fromSetup) {
    return fromSetup
  }
  const dotIndex = tag.indexOf('.')
  if (dotIndex > 0) {
    const ns = resolveSetupReference(tag.slice(0, dotIndex), context)
    if (ns) {
      return ns + tag.slice(dotIndex)
    }
  }`,
  },
  {
    key: "self",
    label: "4. self reference",
    code: `  // 4. Self referencing component (inferred from filename)
  if (
    context.selfName &&
    capitalize(camelize(tag)) === context.selfName
  ) {
    context.helper(RESOLVE_COMPONENT)
    context.components.add(tag + \`__self\`)
    return toValidAssetId(tag, \`component\`)
  }`,
  },
  {
    key: "asset",
    label: "5. global lookup fallback",
    code: `  // 5. user component (resolve)
  context.helper(RESOLVE_COMPONENT)
  context.components.add(tag)
  return toValidAssetId(tag, \`component\`)
}`,
  },
];

const setupHelperCode = `function resolveSetupReference(
  name: string,
  context: TransformContext,
) {
  const bindings = context.bindingMetadata
  if (!bindings || bindings.__isScriptSetup === false) {
    return
  }

  const camelName = camelize(name)
  const PascalName = capitalize(camelName)
  const checkType = (type: BindingTypes) => {
    if (bindings[name] === type) return name
    if (bindings[camelName] === type) return camelName
    if (bindings[PascalName] === type) return PascalName
  }

  return (
    checkType(BindingTypes.SETUP_CONST) ||
    checkType(BindingTypes.SETUP_REF) ||
    checkType(BindingTypes.PROPS)
  )
}`;

const steps: Array<{
  section: SectionKey;
  title: string;
  body: string;
  compact?: boolean;
  overlay?: "setup-helper";
}> = [
  {
    section: "signature",
    title: "Function definition",
    body: "To resolve a component, this function is used.",
  },
  {
    section: "dynamic",
    title: "Dynamic components",
    body: '<component :is="Foo" /> becomes resolveDynamicComponent(\'Foo\').',
  },
  {
    section: "builtIn",
    title: "Built-ins",
    body: "Teleport, Transition, KeepAlive, Suspense, and compiler-provided built-ins. They return their name directly. <Teleport /> becomes Teleport.",
  },
  {
    section: "setup",
    title: "Setup bindings",
    body: "Imported or variables defined in script setup. They are looked up in a metadata object with camelized and PascalCase variants. <Foo /> becomes Foo. <Foo.bar /> becomes Foo.bar.",
  },
  {
    section: "setup",
    title: "How does it know?",
    body: "resolveSetupReference checks binding metadata for script setup names in raw, camelized, and PascalCase forms and reurns the correct variable name",
    overlay: "setup-helper",
  },
  {
    section: "self",
    title: "Self reference",
    body: "A component can reference itself by filename. This still goes through a component asset helper with the __self postfix.",
  },
  {
    section: "asset",
    title: "Global lookup",
    body: 'If nothing matched, Foo became resolveComponent("Foo"). This is where a slot prop named Foo used to fall.',
  },
  {
    section: "asset",
    title: "No Slot props lookup",
    body: "How do we add one?",
    compact: true,
  },
];

const { clicks } = useNav();
const scrollEl = ref<HTMLElement | null>(null);
const sectionRefs = ref<Record<string, HTMLElement>>({});
let scrollSyncTimers: number[] = [];

const stage = computed(() =>
  Math.min(Math.max(clicks.value, 0), steps.length - 1),
);
const current = computed(() => steps[stage.value]);
const showSetupHelper = computed(
  () => current.value.overlay === "setup-helper" && !current.value.compact,
);

function setSectionRef(key: SectionKey, el: Element | null) {
  if (el) sectionRefs.value[key] = el as HTMLElement;
}

function waitForNextFrame() {
  return new Promise<void>((resolve) => requestAnimationFrame(() => resolve()));
}

async function scrollToCurrent(behavior: ScrollBehavior = "smooth") {
  if (current.value.compact) return;
  await nextTick();
  await waitForNextFrame();
  const target = sectionRefs.value[current.value.section];
  if (!target || !scrollEl.value) return;
  target.scrollIntoView({
    behavior,
    block: "start",
    inline: "nearest",
  });
}



watch(
  stage,
  () => {
    void scrollToCurrent();
  },
  { flush: "post" },
);
onMounted(() => {
  scrollToCurrent();
});

</script>

<template>
  <div class="resolver-walkthrough">
    <div class="resolver-main">
      <div class="terminal-card resolver-code-window">
        <div class="terminal-bar">
          <span class="dot"></span>
          <span class="dot"></span>
          <span class="dot"></span>
          <span>
            transformElement.ts · resolveComponentType()
          </span>
        </div>

        <Transition name="resolver-swap" mode="out-in">
          <div
            v-if="!current.compact"
            ref="scrollEl"
            class="resolver-source"
            key="full"
          >
            <section
              v-for="section in sections"
              :key="section.key"
              :ref="(el) => setSectionRef(section.key, el as Element | null)"
              :class="[
                'resolver-section',
                { active: current.section === section.key },
              ]"
            >
              <div class="section-label">{{ section.label }}</div>
              <pre><code>{{ section.code }}</code></pre>
            </section>
          </div>

          <div v-else class="resolver-compact" key="compact">
            <div class="compact-row">dynamic component / is</div>
            <div class="compact-row">built-ins</div>
            <div class="compact-row gap-row">
              missing: slot-props
            </div>
            <div class="compact-row">setup binding</div>
            <div class="compact-row">self reference</div>
            <div class="compact-row">component global lookup</div>
          </div>
        </Transition>

        <Transition name="overlay-pop">
          <div v-if="showSetupHelper" class="setup-overlay">
            <div class="overlay-title">resolveSetupReference</div>
            <pre><code>{{ setupHelperCode }}</code></pre>
          </div>
        </Transition>
      </div>
    </div>

    <aside class="resolver-notes panel">
      <div class="eyebrow">Whats happening?</div>
      <h2>{{ current.title }}</h2>
      <p>{{ current.body }}</p>

      <div class="step-dots" aria-hidden="true">
        <span
          v-for="(_, index) in steps"
          :key="index"
          :class="[
            'step-dot',
            { active: index === stage, done: index < stage },
          ]"
        ></span>
      </div>

      <div class="resolver-example">
        <pre><code>&lt;Example v-slot=&quot;{ Foo }&quot;&gt;
  &lt;Foo /&gt;
&lt;/Example&gt;</code></pre>
        <div class="arrow">becomes</div>
        <pre><code>_resolveComponent(&quot;Foo&quot;)</code></pre>
      </div>
    </aside>
  </div>
</template>

<style scoped>
.resolver-walkthrough {
  display: grid;
  grid-template-columns: minmax(0, 1.42fr) minmax(18rem, 0.78fr);
  gap: 1rem;
  margin-top: 1rem;
}

.resolver-code-window {
  height: 29.2rem;
  overflow: hidden;
  position: relative;
}

.resolver-source {
  height: calc(29.2rem - 2.2rem);
  overflow: auto;
  padding: 0.8rem;
}

.resolver-section {
  border: 1px solid rgba(198, 210, 255, 0.12);
  border-radius: 8px;
  background: rgba(11, 14, 20, 0.76);
  margin-bottom: 0.65rem;
  padding: 0.58rem 0.7rem 0.68rem;
  scroll-margin-block: 18px;
  transition:
    border-color 180ms ease,
    background 180ms ease,
    box-shadow 180ms ease;
}

.resolver-section.active {
  border-color: rgba(246, 193, 119, 0.72);
  background: rgba(246, 193, 119, 0.08);
  box-shadow: 0 0 0 1px rgba(246, 193, 119, 0.12) inset;
}

.section-label {
  color: #f6c177;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.68rem;
  letter-spacing: 0.06em;
  margin-bottom: 0.3rem;
  text-transform: uppercase;
}

pre {
  margin: 0;
}

code {
  color: #edf3ff;
  display: block;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.59rem;
  line-height: 1.28;
  white-space: pre-wrap;
}

.resolver-notes {
  display: flex;
  flex-direction: column;
  min-height: 29.2rem;
}

.resolver-notes h2 {
  color: #f4f7ff;
  font-size: 1.35rem;
  line-height: 1.15;
  margin: 0.55rem 0 0;
}

.resolver-notes p {
  color: #c8d3f5;
  font-size: 0.98rem;
  line-height: 1.55;
  margin: 0.75rem 0 0;
}

.step-dots {
  display: flex;
  gap: 0.35rem;
  margin: 1rem 0;
  align-self: center;
  margin-top: auto;
}

.step-dot {
  width: 0.62rem;
  height: 0.62rem;
  border-radius: 999px;
  background: rgba(198, 210, 255, 0.2);
}

.step-dot.done {
  background: rgba(66, 211, 146, 0.5);
}

.step-dot.active {
  background: #f6c177;
}

.resolver-example {
  border-top: 1px solid rgba(198, 210, 255, 0.16);
  padding-top: 1rem;
}

.resolver-example pre,
.resolver-compact {
  border: 1px solid rgba(198, 210, 255, 0.16);
  border-radius: 8px;
  background: #0b0e14;
  padding: 0.7rem;
}

.resolver-example code {
  font-size: 0.72rem;
}

.arrow {
  color: #8a93ad;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.72rem;
  margin: 0.45rem 0;
  text-align: center;
  text-transform: uppercase;
}

.resolver-compact {
  display: grid;
  gap: 0.65rem;
  height: calc(29.2rem - 2.2rem);
  margin: 0.8rem;
  place-content: center;
}

.setup-overlay {
  border: 1px solid rgba(66, 211, 146, 0.55);
  border-radius: 8px;
  background: rgba(13, 18, 26, 0.97);
  box-shadow: 0 28px 80px rgba(0, 0, 0, 0.45);
  left: 1.9rem;
  padding: 0.85rem;
  position: absolute;
  right: 1.9rem;
  top: 3.5rem;
}

.overlay-title {
  color: #42d392;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.78rem;
  margin-bottom: 0.45rem;
}

.setup-overlay pre {
  margin: 0;
}

.setup-overlay code {
  color: #edf3ff;
  display: block;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.67rem;
  line-height: 1.32;
  white-space: pre-wrap;
}

.compact-row {
  border: 1px solid rgba(198, 210, 255, 0.16);
  border-radius: 8px;
  color: #edf3ff;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.95rem;
  padding: 0.75rem 1rem;
  text-align: center;
}

.gap-row {
  border-color: rgba(247, 118, 142, 0.7);
  background: rgba(247, 118, 142, 0.12);
  color: #ffd7df;
}

.resolver-swap-enter-active,
.resolver-swap-leave-active,
.overlay-pop-enter-active,
.overlay-pop-leave-active {
  transition:
    opacity 180ms ease,
    transform 180ms ease;
}

.resolver-swap-enter-from,
.resolver-swap-leave-to,
.overlay-pop-enter-from,
.overlay-pop-leave-to {
  opacity: 0;
  transform: translateY(0.45rem);
}
</style>
