# OpenStreetMap logical history (LoCha) UI component

A Vue-based UI component for visualizing and interacting with OpenStreetMap logical history data.

## Usage

### Installation

```bash
npm install @teritorio/openstreetmap-logical-history-component
# or
yarn add @teritorio/openstreetmap-logical-history-component
```

#### Peer dependencies

The component requires `vue` and `maplibre-gl` as peer dependencies:

```bash
npm install vue maplibre-gl
```

### Importing

```ts
import { LoCha } from '@teritorio/openstreetmap-logical-history-component'
import '@teritorio/openstreetmap-logical-history-component/style.css'
```

`LoChaObject` is also exported for standalone use — for example, to render a compact feature card inside a slot passed to `<LoCha>`:

```ts
import { LoCha, LoChaObject } from '@teritorio/openstreetmap-logical-history-component'
```

### Basic example

```vue
<script setup lang="ts">
import type { LoChaData } from '@teritorio/openstreetmap-logical-history-component'
import { LoCha } from '@teritorio/openstreetmap-logical-history-component'
import { ref } from 'vue'

const data = ref<LoChaData>()

// Fetch data from your API and assign it to `data`
</script>

<template>
  <LoCha :data="data" />
</template>
```

### Props

| Prop               | Type                     | Default                                                  | Description                                                                    |
| ------------------ | ------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `id`               | `string`                 | —                                                        | **Required.** A unique, deterministic identifier used to build anchor targets. |
| `data`             | `LoChaData`              | `undefined`                                              | The API response containing features and metadata to display.                  |
| `mapStyleUrl`      | `string`                 | `'https://maps.cartoway.com/styles/positron/style.json'` | URL of the MapLibre style to use for feature maps.                             |
| `mapLocale`        | `Record<string, string>` | `undefined`                                              | Locale mapping for map label translations.                                     |
| `reasonCollapsed`  | `boolean`                | `true`                                                   | Whether conflation reason details are collapsed by default.                    |
| `hash`             | `string`                 | `undefined`                                              | Anchor hash to scroll to on mount.                                             |
| `grayOutThreshold` | `number`                 | `undefined`                                              | Distance threshold (in meters) below which groups are dimmed as minor changes. |

### Slots

All slots are optional and receive generic, position-based props. The LoCha component does not perform domain-specific data lookups — consumers are responsible for their own data processing.

#### `#object-header`

A scoped slot rendered once per feature above the object card header. Use it to display per-feature controls or metadata.

| Prop      | Type       | Description                                            |
| --------- | ---------- | ------------------------------------------------------ |
| `feature` | `IFeature` | The feature being shown.                               |
| `index`   | `number`   | Zero-based index of the group this feature belongs to. |

#### `#object-detail`

A scoped slot rendered once per feature inside each object card. Use it to display tag diffs, validation status, or any per-feature content.

| Prop      | Type       | Description                                            |
| --------- | ---------- | ------------------------------------------------------ |
| `feature` | `IFeature` | The feature being shown.                               |
| `index`   | `number`   | Zero-based index of the group this feature belongs to. |

#### `#filters`

A slot rendered at the top of the group list. Use it to inject global filter controls.

This slot receives no props.

#### `#header-center`

A scoped slot rendered once per group in the center of the group header (between the group name and the end slot).

| Prop    | Type     | Description                                            |
| ------- | -------- | ------------------------------------------------------ |
| `index` | `number` | Zero-based index of the group this feature belongs to. |

#### `#header-start-end`

A scoped slot rendered once per group inside the left section of the group header, between the anchor button and the group name. Useful for injecting a per-group action button close to the anchor.

| Prop    | Type     | Description                                            |
| ------- | -------- | ------------------------------------------------------ |
| `index` | `number` | Zero-based index of the group this feature belongs to. |

#### `#header-end`

A scoped slot rendered once per group at the right end of the group header. Useful for injecting per-group action buttons (e.g. accept/reject validation).

| Prop    | Type     | Description                                            |
| ------- | -------- | ------------------------------------------------------ |
| `index` | `number` | Zero-based index of the group this feature belongs to. |

#### `#content-start`

A scoped slot rendered once per group as the first column (before the "before" column). When provided, the grid switches from 3 to 4 columns. When omitted, the layout remains unchanged at 3 columns.

| Prop    | Type     | Description                                            |
| ------- | -------- | ------------------------------------------------------ |
| `index` | `number` | Zero-based index of the group this feature belongs to. |

Example usage:

```vue
<LoCha :data="data" map-style-url="...">
  <template #object-detail="{ feature, index }">
    <!-- Custom per-feature rendering -->
  </template>
  <template #header-start-end="{ index }">
    <button @click="acceptGroup(index)">Accept</button>
  </template>
  <template #header-end="{ index }">
    <!-- Optional: action at the far right of the group header -->
  </template>
  <template #content-start="{ index }">
    <!-- Custom first-column content -->
  </template>
</LoCha>
```

### Types

All consumer-facing types are exported from the package entry point:

```ts
import type {
  Action,
  Actions,
  ActionType,
  ActionTypeOptions,
  ApiLink,
  ApiLinkGroups,
  GroupSlotProps,
  IFeature,
  LoChaData,
  ObjectDetailSlotProps,
  Reason,
  ReasonGeom,
  ReasonTags,
} from '@teritorio/openstreetmap-logical-history-component'
```

### `LoChaData` shape

`LoChaData` extends `GeoJSON.FeatureCollection` with:

- `features` — an array of `IFeature` objects (GeoJSON features with OSM-specific properties such as `objtype`, `version`, `username`, `tags`, etc.)
- `metadata.links` — a two-dimensional array (`ApiLink[][]`) where each inner array contains the `ApiLink` objects for one link group, describing before/after relationships between features

### Utilities

#### `scrollToSection`

A helper function to programmatically scroll to a group by its anchor ID.

```ts
import type { ScrollToSectionOptions } from '@teritorio/openstreetmap-logical-history-component'
import { scrollToSection } from '@teritorio/openstreetmap-logical-history-component'

// Scroll to a section by ID (with or without leading #)
scrollToSection('group-0')
scrollToSection('#group-0')

// With options
const options: ScrollToSectionOptions = {
  container: document.querySelector('.my-container') ?? document,
  behavior: 'smooth', // default
  block: 'start', // default
  inline: 'nearest', // default
}
scrollToSection('group-0', options)
```

**Parameters:**

| Name        | Type                     | Description                                                 |
| ----------- | ------------------------ | ----------------------------------------------------------- |
| `sectionId` | `string`                 | The anchor ID to scroll to (with or without `#`).           |
| `options`   | `ScrollToSectionOptions` | Optional. Extends `ScrollIntoViewOptions` with `container`. |

**Returns:** `boolean` — `true` if the element was found and scrolled to, `false` otherwise.

## Development

### Prerequisites

- Node.js v22 (see `.nvmrc`)
- Yarn 4 package manager

### Setup

1. **Set up environment variables**

   Copy the environment template and configure it with your settings:

```bash
cp .env .env.local
```

Update `.env.local` with your configuration values.

2. **Install dependencies**

```bash
   yarn install
```

3. **Start the development server**

```bash
   yarn dev
```

The demo page will be available at `http://localhost:5173` (or another port if 5173 is in use).

## Contributing

We welcome contributions! Please see our [contribution guide](CONTRIBUTING.md) for details on how to get started.

## Author

Developed and maintained by [Teritorio](https://teritorio.fr)
