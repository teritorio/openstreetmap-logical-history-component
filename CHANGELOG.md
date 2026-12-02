# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.5] - 2026-12-02

### Changed

- Slim dependencies: move demo-only packages (echarts, hyparquet, hyparquet-compressors, h3-js, @sentry/vue) to devDependencies
- Remove unused @turf/boolean-equal package
- Remove underscore dependency; replace with inline helpers in LoChaDiff.vue
- Remove @vueuse/components dependency; use native IntersectionObserver in VMap.vue

## [0.9.4] - 2026-12-01

### Fixed

- VMap: map instance is created lazily on first visibility and destroyed on scroll-out, preventing WebGL context accumulation in long lists. A `map.resize()` call on load fixes features not rendering when the canvas had zero dimensions at init time. (#279)

## [0.9.3] - 2024-10-14

### Fixed

- Heatmap: display hexagons at manifest H3 resolution only by @wazolab

## [0.9.2] - 2024-10-12

### Features

- Demo: add tooltips to Include route relations and Dim minor changes by @wazolab

### Fixed

- Demo: always consume skipNextFit flag in bbox watcher by @wazolab
- Demo: increase fitBounds padding to 100px by @wazolab
- Demo: skip fitBounds after drag, resize, or draw interactions by @wazolab
- Demo: restore search params on back navigation by @wazolab
- Demo: reliably reset view to search on browser back by @wazolab
- Demo: correct Dim minor changes tooltip wording by @wazolab
- Demo: restore visible border-left on preset buttons by @wazolab
- Demo: hide histogram placeholder when zoom >= 12 by @wazolab
- Demo: mention Overpass as data source in loading message by @wazolab

## [0.9.1] - 2024-10-10

### Fixed

- CI: explicitly pass GitHub environment vars and secrets to Vite build by @wazolab

## [0.9.0] - 2024-10-09

### Features

- Render `object-header` slot above each feature card in LoChaGroup by @wazolab
- Gray out unchanged and minor-geom objects with filter checkboxes by @wazolab
- Add `include_relation_type_route` checkbox to FilterBar by @wazolab
- Add 4 corner resize handles to bbox by @wazolab
- Integrate KarmaMap heatmap and histogram data bricks by @wazolab
- Demo: two-screen layout with search and results views by @wazolab
- Demo: redesign layout with left sidebar and Splitter by @wazolab
- Demo: introduce CSS design tokens by @wazolab
- Demo: add foundational accessibility (landmark, focus ring, aria-labels) by @wazolab
- Demo: migrate form controls and VDialog to Ark UI primitives by @wazolab
- Demo: add footer with Teritorio credit, license and repo links by @wazolab
- Demo: add empty-state placeholder to DateRangeSlider by @wazolab
- Demo: improve histogram chart readability by @wazolab
- Demo: improve UI polish with more depth by @wazolab
- Demo: viewport-based karma queries with bbox histogram scoping by @wazolab
- Demo: use manifest date_range for slider bounds and adaptive H3 display resolution by @wazolab

### Fixed

- Use stable group key in v-for and remove redundant reset in setLoCha by @wazolab
- Check link-level before instead of group-level for is_new assignment by @wazolab
- Exclude geom-only changes from isUnchangedFeature filter by @wazolab
- Only check after features in shouldDimGroup by @wazolab
- Preserve query params when navigating back from results by @wazolab
- Demo: responsive mobile layout via CSS media query by @wazolab
- Demo: improve VLoading message and screen reader announcements by @wazolab

### Refactored

- Replace isUnchangedFeature+isMinorGeomOnly with isMinorChange by @wazolab
- Demo: remove Drawer and mobile burger menu by @wazolab
- Demo: replace DateRangeSlider with ECharts histogram (ISO KarmaMap) by @wazolab
