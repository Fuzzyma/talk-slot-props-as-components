# When a Slot Prop Becomes a Component

A Slidev meetup talk about the Vue compiler PR `allow-slot-props-components`.

## Commands

```bash
pnpm install
pnpm dev
pnpm build
pnpm export
```

The talk explains how Vue now distinguishes slot-scope identifiers from ordinary local identifiers so slot-provided component constructors can be used directly in templates.