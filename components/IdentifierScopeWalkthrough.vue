<template>
  <div class="identifier-scope-grid">
    <div class="template-card">
      <div class="walkthrough-label">template</div>

      <div class="template-code" aria-label="template example">
        <span class="code-line"><span class="token-punctuation">&lt;</span><span class="token-component">Table</span> <span class="token-directive">v-slot</span><span class="token-operator">=</span><span class="token-string">&quot;{ </span><span class="scope-token token-component"><span class="scope-base">Foo</span><span v-click="1" class="scope-overlay slot">Foo</span></span><span class="token-punctuation">, </span><span class="scope-token token-variable"><span class="scope-base">row</span><span v-click="1" class="scope-overlay slot">row</span></span><span class="token-string"> }&quot;</span><span class="token-punctuation">&gt;</span></span>
        <span class="code-line indentus-1"><span class="token-punctuation">&lt;</span><span class="token-component">Cell</span><span class="token-punctuation">&gt;</span><span class="token-interpolation">&#123;&#123; </span><span class="scope-token token-variable"><span class="scope-base">row</span><span v-click="1" class="scope-overlay slot">row</span></span><span class="token-property">.label</span><span class="token-interpolation"> &#125;&#125;</span><span class="token-punctuation">&lt;/</span><span class="token-component">Cell</span><span class="token-punctuation">&gt;</span></span>
        <span class="code-line indentus-1"><span class="token-punctuation">&lt;</span><span class="token-tag">template</span> <span class="token-directive">v-for</span><span class="token-operator">=</span><span class="token-string">&quot;</span><span class="scope-token token-variable"><span class="scope-base">item</span><span v-click="2" class="scope-overlay local">item</span></span><span class="token-string"> in </span><span class="scope-token token-variable"><span class="scope-base">row</span><span v-click="1" class="scope-overlay slot">row</span></span><span class="token-property">.items</span><span class="token-string">&quot;</span><span class="token-punctuation">&gt;</span></span>
        <span class="code-line indentus-2"><span class="token-punctuation">&lt;</span><span class="scope-token token-component"><span class="scope-base">Foo</span><span v-click="1" class="scope-overlay slot">Foo</span></span> <span class="token-directive">:item</span><span class="token-operator">=</span><span class="token-string">&quot;</span><span class="scope-token token-variable"><span class="scope-base">item</span><span v-click="2" class="scope-overlay local">item</span></span><span class="token-string">&quot;</span> <span class="token-punctuation">/&gt;</span></span>
        <span class="code-line indentus-1"><span class="token-punctuation">&lt;/</span><span class="token-tag">template</span><span class="token-punctuation">&gt;</span></span>
        <span class="code-line indentus-1"><span class="token-punctuation">&lt;</span><span class="token-tag">template</span> <span class="token-directive">v-for</span><span class="token-operator">=</span><span class="token-string">&quot;</span><span class="scope-token token-component"><span class="scope-base">Foo</span><span v-click="3" class="scope-overlay local">Foo</span></span><span class="token-string"> in </span><span class="scope-token token-variable"><span class="scope-base">row</span><span v-click="1" class="scope-overlay slot">row</span></span><span class="token-property">.actions</span><span class="token-string">&quot;</span><span class="token-punctuation">&gt;</span></span>
        <span class="code-line indentus-2"><span class="token-punctuation">&lt;</span><span class="scope-token token-component"><span class="scope-base">Foo</span><span v-click="3" class="scope-overlay local">Foo</span></span> <span class="token-punctuation">/&gt;</span></span>
        <span class="code-line indentus-1"><span class="token-punctuation">&lt;/</span><span class="token-tag">template</span><span class="token-punctuation">&gt;</span></span>
        <span class="code-line"><span class="token-punctuation">&lt;/</span><span class="token-component">Table</span><span class="token-punctuation">&gt;</span></span>
      </div>

      <div class="legend-row">
        <span class="legend-chip legend-slot">slot prop identifier</span>
        <span class="legend-chip legend-local">other identifier</span>
      </div>
    </div>

    <div class="state-card">
      <div class="walkthrough-label">compiler state</div>

      <div class="state-stage" v-click.hide="1">
        <div class="stage-title">before entering the slot</div>
        <div class="object-grid">
          <div>
            <div class="object-label">context.identifiers</div>
            <div class="object-code" aria-label="identifier map before entering slot">
              <span class="code-line"><span class="token-punctuation">{}</span></span>
            </div>
          </div>
          <div>
            <div class="object-label">context.identifierScopes</div>
            <div class="object-code" aria-label="identifier scopes before entering slot">
              <span class="code-line"><span class="token-punctuation">{}</span></span>
            </div>
          </div>
        </div>
        <div class="stage-note">No local template bindings are active yet.</div>
      </div>

      <div class="state-stage" v-click="[1, 2]">
        <div class="stage-title">enter the slot scope</div>
        <div class="object-grid">
          <div>
            <div class="object-label">context.identifiers</div>
            <div class="object-code" aria-label="identifier map after entering slot scope">
              <span class="code-line"><span class="token-punctuation">{</span></span>
              <span class="code-line indentus-1"><span class="token-key">Foo</span><span class="token-punctuation">:</span> <span class="token-number">1</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">row</span><span class="token-punctuation">:</span> <span class="token-number">1</span><span class="token-punctuation">,</span></span>
              <span class="code-line"><span class="token-punctuation">}</span></span>
            </div>
          </div>
          <div>
            <div class="object-label">context.identifierScopes</div>
            <div class="object-code" aria-label="identifier scopes after entering slot scope">
              <span class="code-line"><span class="token-punctuation">{</span></span>
              <span class="code-line indentus-1"><span class="token-key">Foo</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason slot">'slot'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">row</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason slot">'slot'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line"><span class="token-punctuation">}</span></span>
            </div>
          </div>
        </div>
        <div class="stage-note"><code>Foo</code> and <code>row</code> can be used as components.</div>
      </div>

      <div class="state-stage" v-click="[2, 3]">
        <div class="stage-title">enter a <code>v-for</code> scope</div>
        <div class="object-grid">
          <div>
            <div class="object-label">context.identifiers</div>
            <div class="object-code" aria-label="identifier map after entering v-for scope">
              <span class="code-line"><span class="token-punctuation">{</span></span>
              <span class="code-line indentus-1"><span class="token-key">Foo</span><span class="token-punctuation">:</span> <span class="token-number">1</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">row</span><span class="token-punctuation">:</span> <span class="token-number">1</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">item</span><span class="token-punctuation">:</span> <span class="token-number">1</span><span class="token-punctuation">,</span></span>
              <span class="code-line"><span class="token-punctuation">}</span></span>
            </div>
          </div>
          <div>
            <div class="object-label">context.identifierScopes</div>
            <div class="object-code" aria-label="identifier scopes after entering v-for scope">
              <span class="code-line"><span class="token-punctuation">{</span></span>
              <span class="code-line indentus-1"><span class="token-key">Foo</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason slot">'slot'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">row</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason slot">'slot'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">item</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason local">'local'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line"><span class="token-punctuation">}</span></span>
            </div>
          </div>
        </div>
        <div class="stage-note"><code>item</code> is local, but not a slot prop. It will not be recognized as comoponent.</div>
      </div>

      <div class="state-stage" v-click="3">
        <div class="stage-title">another <code>Foo</code> enters deeper scope</div>
        <div class="object-grid">
          <div>
            <div class="object-label">context.identifiers</div>
            <div class="object-code" aria-label="identifier map after reusing Foo in inner scope">
              <span class="code-line"><span class="token-punctuation">{</span></span>
              <span class="code-line indentus-1"><span class="token-key">Foo</span><span class="token-punctuation">:</span> <span class="token-number">2</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">row</span><span class="token-punctuation">:</span> <span class="token-number">1</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">item</span><span class="token-punctuation">:</span> <span class="token-number">1</span><span class="token-punctuation">,</span></span>
              <span class="code-line"><span class="token-punctuation">}</span></span>
            </div>
          </div>
          <div>
            <div class="object-label">context.identifierScopes</div>
            <div class="object-code" aria-label="identifier scopes after reusing Foo in inner scope">
              <span class="code-line"><span class="token-punctuation">{</span></span>
              <span class="code-line indentus-1"><span class="token-key">Foo</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason slot">'slot'</span><span class="token-punctuation">, </span><span class="scope-reason local">'local'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">row</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason slot">'slot'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line indentus-1"><span class="token-key">item</span><span class="token-punctuation">:</span> <span class="token-punctuation">[</span><span class="scope-reason local">'local'</span><span class="token-punctuation">]</span><span class="token-punctuation">,</span></span>
              <span class="code-line"><span class="token-punctuation">}</span></span>
            </div>
          </div>
        </div>
        <div class="stage-note">Slot prop <code>Foo</code> is shadow by a local <code>Foo</code>. It will not resolve.</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.identifier-scope-grid {
  display: grid;
  grid-template-columns: 50% 50%;
  gap: 1rem;
  margin-top: 1.5rem;
}

.template-card,
.state-card {
  border: 1px solid rgba(198, 210, 255, 0.18);
  border-radius: 8px;
  background: rgba(23, 27, 36, 0.92);
  box-shadow: 0 22px 60px rgba(0, 0, 0, 0.28);
  padding: 1rem;
}

.state-card {
  min-height: 27rem;
  position: relative;
}

.walkthrough-label,
.object-label {
  color: #8a93ad;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.8rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.template-code,
.object-code {
  margin: 0;
  border: 1px solid rgba(198, 210, 255, 0.18);
  border-radius: 8px;
  background: #0b0e14;
  color: #edf3ff;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  overflow: hidden;
}

.template-code {
  margin-top: 0.8rem;
  padding: 0.95rem 1rem;
  font-size: 0.82rem;
  line-height: 1.8;
}

.object-label {
  display: block;
  margin-bottom: 0.45rem;
}

.object-code {
  font-size: 0.82rem;
  line-height: 1.55;
  min-height: 10.6rem;
  padding: 1rem;
}

.code-line {
  display: block;
  white-space: pre-wrap;
}

.indentus-1 {
  padding-inline-start: 1.35rem;
}

.indentus-2 {
  padding-inline-start: 2.7rem;
}

.token-punctuation {
  color: #8a93ad;
}

.token-tag {
  color: #7dcfff;
}

.token-component {
  color: #82aaff;
}

.token-directive {
  color: #bb9af7;
}

.token-operator {
  color: #f7768e;
}

.token-string {
  color: #9ece6a;
}

.token-variable,
.token-interpolation {
  color: #c0caf5;
}

.token-property {
  color: #73daca;
}

.token-key {
  color: #f6c177;
}

.token-number {
  color: #ff9e64;
}

.scope-token {
  display: inline-block;
  position: relative;
}

.scope-base,
.scope-overlay {
  border-bottom: 2px solid transparent;
  border-radius: 3px;
  padding: 0 0.08rem;
}

.scope-overlay {
  inset: 0;
  position: absolute;
  transition: border-color 160ms ease, background 160ms ease, color 160ms ease;
}

.scope-overlay.slidev-vclick-hidden {
  opacity: 0;
  pointer-events: none;
  transform: none;
}

.scope-overlay.slot {
  background: rgba(246, 193, 119, 0.12);
  border-bottom-color: rgba(246, 193, 119, 0.92);
  color: #fff4d1;
}

.scope-overlay.local {
  background: rgba(122, 162, 247, 0.14);
  border-bottom-color: rgba(122, 162, 247, 0.95);
  color: #dbe8ff;
}

.scope-reason {
  border: 1px solid transparent;
  border-radius: 999px;
  display: inline-flex;
  line-height: 1.2;
  padding: 0.08rem 0.34rem;
}

.scope-reason.slot {
  border-color: rgba(246, 193, 119, 0.45);
  background: rgba(246, 193, 119, 0.1);
  color: #fff4d1;
}

.scope-reason.local {
  border-color: rgba(122, 162, 247, 0.45);
  background: rgba(122, 162, 247, 0.12);
  color: #dbe8ff;
}

.legend-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-top: 0.9rem;
}

.legend-chip {
  border: 1px solid rgba(198, 210, 255, 0.18);
  border-radius: 999px;
  display: inline-flex;
  font-size: 0.82rem;
  padding: 0.24rem 0.58rem;
}

.legend-slot {
  border-color: rgba(246, 193, 119, 0.55);
  color: #fff4d1;
}

.legend-local {
  border-color: rgba(122, 162, 247, 0.55);
  color: #dbe8ff;
}

.state-stage {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
  inset: 2.55rem 1rem 1rem;
  position: absolute;
}

.stage-title {
  color: #f4f7ff;
  font-size: 1.02rem;
  font-weight: 600;
}

.object-grid {
  display: grid;
  grid-template-columns: 38% 62%;
  gap: 0.8rem;
}

.stage-note {
  border-left: 3px solid #42d392;
  background: rgba(66, 211, 146, 0.08);
  border-radius: 0 8px 8px 0;
  color: #dfe9ff;
  font-size: 0.92rem;
  line-height: 1.6;
  padding: 0.8rem 0.95rem;
}
</style>