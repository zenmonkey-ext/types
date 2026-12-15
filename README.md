# @zenmonkey-ext/types

TypeScript declarations for [Zenmonkey](https://zenmonkey-ext.github.io/) userscript APIs (`GM_*`, `GM.*`, `unsafeWindow`, and `window.*` grants).

## Installation

```bash
npm install -D @zenmonkey-ext/types
```

## Usage

Add `@zenmonkey-ext/types` to your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": ["@zenmonkey-ext/types"]
  }
}
```

Or reference it directly in a `.ts` / `.js` file:

```ts
/// <reference types="@zenmonkey-ext/types" />
```

## Documentation

Full API reference and interactive type definitions: [zenmonkey-ext.github.io/types/readme/](https://zenmonkey-ext.github.io/types/readme/)
