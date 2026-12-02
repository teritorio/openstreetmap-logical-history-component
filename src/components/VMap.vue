<script setup lang="ts">
import type { BBox } from 'geojson'
import type { LngLatLike, MapMouseEvent } from 'maplibre-gl'
import type { LoChaGroup } from '@/types'
import turfBbox from '@turf/bbox'
import { featureCollection as turfFeatureCollection } from '@turf/helpers'
import maplibre from 'maplibre-gl'
import { inject, onMounted, onUnmounted, ref, shallowRef, watch } from 'vue'
import { MAP_LOCALE_KEY, MAP_STYLE_URL_KEY } from '@/constants/injectionKeys'
import { MAP_STYLE_URL } from '@/constants/map'
import { BBOX_SOURCE_ID, LAYERS, SOURCE_ID } from '@/constants/mapLayers'
import { clipAndEnvelope, isBboxDegenerate, normalizeBboxForClipping } from '@/utils/geom'
import { OBJTYPE_FULL } from '@/utils/osm-links'
import 'maplibre-gl/dist/maplibre-gl.css'

const props = defineProps<{
  id: string | number
  features: LoChaGroup
  bbox?: GeoJSON.BBox
}>()

const mapStyleUrl = inject(MAP_STYLE_URL_KEY, MAP_STYLE_URL)
const NO_LOCALE = ref(undefined)
const mapLocale = inject(MAP_LOCALE_KEY, NO_LOCALE)

type MapMouseEventWithFeatures = MapMouseEvent & {
  features?: maplibre.MapGeoJSONFeature[]
}

function getPadding(container: HTMLElement) {
  const w = container.offsetWidth
  const h = container.offsetHeight
  return {
    top: Math.min(60, Math.floor(h * 0.15)),
    left: Math.min(60, Math.floor(w * 0.15)),
    right: Math.min(60, Math.floor(w * 0.15)),
    bottom: Math.min(80, Math.floor(h * 0.20)),
  }
}

const map = shallowRef<maplibre.Map>()
const isVisible = shallowRef(false)
const popup = shallowRef<maplibre.Popup>()
const hoveredStateFeature = shallowRef<maplibre.MapGeoJSONFeature>()
const mapContainer = shallowRef<HTMLDivElement>()
let normalizedBbox: [number, number, number, number] | undefined
let createTimer: ReturnType<typeof setTimeout> | undefined
let destroyTimer: ReturnType<typeof setTimeout> | undefined
let intersectionObserver: IntersectionObserver | undefined

function destroyMap() {
  if (map.value) {
    map.value.remove()
    map.value = undefined
    activeMapCount--
  }
}

watch(isVisible, (visible) => {
  if (visible) {
    // Cancel any pending destroy
    if (destroyTimer) {
      clearTimeout(destroyTimer)
      destroyTimer = undefined
    }
    // Debounce creation — skip if user scrolls past quickly (< 150ms)
    if (!map.value && !createTimer) {
      createTimer = setTimeout(() => {
        createTimer = undefined
        if (isVisible.value && !map.value)
          initMap()
      }, 150)
    }
  }
  else {
    // Cancel pending creation (user scrolled away before map was created)
    if (createTimer) {
      clearTimeout(createTimer)
      createTimer = undefined
    }
    // Debounce destruction to absorb brief scroll-out
    if (map.value) {
      if (destroyTimer)
        clearTimeout(destroyTimer)
      destroyTimer = setTimeout(() => {
        destroyMap()
        destroyTimer = undefined
      }, 100)
    }
  }
})

onUnmounted(() => {
  if (createTimer) {
    clearTimeout(createTimer)
    createTimer = undefined
  }
  if (destroyTimer) {
    clearTimeout(destroyTimer)
    destroyTimer = undefined
  }
  if (intersectionObserver) {
    intersectionObserver.disconnect()
    intersectionObserver = undefined
  }
  popup.value?.remove()
  popup.value = undefined
  destroyMap()
  hoveredStateFeature.value = undefined
})

watch(() => props.features, (newValue) => {
  if (!newValue)
    return

  if (!map.value) {
    // Map not yet created (initMap returned early on empty features), retry if visible.
    // Note: if cap is hit inside initMap(), it schedules a createTimer retry; that retry
    // is cancelled by watch(isVisible) when the component scrolls out — intentional.
    if (isVisible.value)
      initMap()
    return
  }

  // Destroy and recreate — ensures handleMapOnLoad starts clean, no setData/resize contention
  destroyMap()
  if (isVisible.value)
    initMap()
})

watch(mapLocale, (newLocale) => {
  if (!map.value || !newLocale) {
    return
  }
  // MapLibre v4+ has no public locale setter — mutating _locale then cycling
  // cooperativeGestures is the only workaround. See maplibre/maplibre-gl-js#5307.
  const l = (map.value as any)._locale as Record<string, string>
  Object.assign(l, newLocale)
  map.value.cooperativeGestures.disable()
  map.value.cooperativeGestures.enable()
})

function initMap() {
  if (!map.value) {
    if (activeMapCount >= MAX_ACTIVE_MAPS) {
      // Cap hit — retry when a slot may be free (aligns with destroy debounce)
      if (!createTimer) {
        createTimer = setTimeout(() => {
          createTimer = undefined
          if (isVisible.value && !map.value)
            initMap()
        }, 300)
      }
      return
    }

    const container = document.getElementById(`map-${props.id}`)
    if (!container)
      return

    normalizedBbox = props.bbox ? normalizeBboxForClipping(props.bbox) : undefined

    const geoFeatures = props.features.filter(f => f.geometry != null)
    if (!geoFeatures.length)
      return

    const clipped = normalizedBbox
      ? clipAndEnvelope(geoFeatures, normalizedBbox)
      : turfFeatureCollection(geoFeatures)

    if (clipped) {
      let rawBounds = turfBbox(clipped) as [number, number, number, number]

      // Expand degenerate bounds (single point) so MapLibre fitBounds doesn't default to world level.
      if (isBboxDegenerate(rawBounds)) {
        rawBounds = [rawBounds[0] - 0.0001, rawBounds[1] - 0.0001, rawBounds[2] + 0.0001, rawBounds[3] + 0.0001]
      }

      // Clamp to original bbox: normalizedBbox adds fixed padding that can dwarf
      // small query bboxes, causing clipped endpoints to fall outside the original bbox.
      const b = props.bbox
      let boundsArray: [number, number, number, number] = b
        ? [
            Math.max(rawBounds[0], b[0]),
            Math.max(rawBounds[1], b[1]),
            Math.min(rawBounds[2], b[2]),
            Math.min(rawBounds[3], b[3]),
          ]
        : rawBounds
      if (boundsArray[0] > boundsArray[2] || boundsArray[1] > boundsArray[3])
        boundsArray = rawBounds

      const bounds: [[number, number], [number, number]] = [
        [boundsArray[0], boundsArray[1]],
        [boundsArray[2], boundsArray[3]],
      ]

      map.value = new maplibre.Map({
        hash: false,
        container: `map-${props.id}`,
        bounds,
        fitBoundsOptions: {
          padding: getPadding(container),
          animate: false,
          maxZoom: 17,
        },
        style: mapStyleUrl,
        cooperativeGestures: true,
        locale: mapLocale.value,
        attributionControl: false,
      })
      activeMapCount++
      map.value.addControl(new maplibre.FullscreenControl())

      map.value.on('load', handleMapOnLoad)
    }
  }
}

function displayBbox(bbox: BBox): void {
  if (!map.value)
    throw new Error('Call initMap() function first.')

  map.value.addSource(BBOX_SOURCE_ID, {
    type: 'geojson',
    data: {
      type: 'Feature',
      geometry: {
        type: 'Polygon',
        coordinates: [[
          [bbox[0], bbox[1]],
          [bbox[2], bbox[1]],
          [bbox[2], bbox[3]],
          [bbox[0], bbox[3]],
          [bbox[0], bbox[1]],
        ]],
      },
      properties: {},
    },
  })

  map.value.addLayer(LAYERS.Bbox)
}

function handleMapOnLoad(): void {
  if (!map.value)
    return // map was destroyed before load fired (e.g. fast scroll-out) — skip silently

  map.value.resize() // ensure canvas dimensions match container before adding layers

  if (props.bbox) {
    const bbox = isBboxDegenerate(props.bbox)
      ? [props.bbox[0] - 0.0001, props.bbox[1] - 0.0001, props.bbox[2] + 0.0001, props.bbox[3] + 0.0001] as [number, number, number, number]
      : props.bbox as [number, number, number, number]
    displayBbox(bbox)
  }

  map.value!.addSource(SOURCE_ID, {
    type: 'geojson',
    data: {
      type: 'FeatureCollection',
      features: props.features,
    },
  })

  setupMapLayers()
  setEventListeners()
}

function setupMapLayers(): void {
  if (!map.value)
    throw new Error('Call initMap() function first.')

  if (!map.value.getLayer(LAYERS.Polygon.id)) {
    map.value.addLayer(LAYERS.Polygon)
  }

  if (!map.value.getLayer(LAYERS.PolygonBorder.id)) {
    map.value.addLayer(LAYERS.PolygonBorder)
  }

  if (!map.value.getLayer(LAYERS.LineStringBorder.id)) {
    map.value.addLayer(LAYERS.LineStringBorder)
  }

  if (!map.value.getLayer(LAYERS.LineString.id)) {
    map.value.addLayer(LAYERS.LineString)
  }

  if (!map.value.getLayer(LAYERS.Point.id)) {
    map.value.addLayer(LAYERS.Point)
  }
}

function handleMouseMove(e: MapMouseEventWithFeatures) {
  if (!e.features || e.features.length === 0)
    return

  if (hoveredStateFeature.value !== undefined) {
    removePopup()
  }

  hoveredStateFeature.value = e.features[0]

  openPopup(e.lngLat, e.features[0])
}

function handleMouseEnter(): void {
  map.value!.getCanvas().style.cursor = 'pointer'
}

function handleMouseLeave(): void {
  map.value!.getCanvas().style.cursor = ''

  if (hoveredStateFeature.value !== undefined) {
    hoveredStateFeature.value = undefined
  }

  removePopup()
}

function setEventListeners(): void {
  if (!map.value)
    throw new Error('Call initMap() function first.')

  Object.values(LAYERS).forEach((layer) => {
    if (layer.id === 'bbox-layer')
      return

    map.value!.on('mousemove', layer.id, handleMouseMove)

    map.value!.on('mouseenter', layer.id, handleMouseEnter)

    map.value!.on('mouseleave', layer.id, handleMouseLeave)
  })
}

function openPopup(coords: LngLatLike, feature: maplibre.MapGeoJSONFeature): void {
  if (!map.value)
    throw new Error('Call initMap() function first.')

  popup.value = new maplibre.Popup()
    .setLngLat(coords)
    .setHTML(`${OBJTYPE_FULL[feature.properties.objtype as keyof typeof OBJTYPE_FULL]}-${feature.properties.id}-v${feature.properties.version}`)
    .addTo(map.value)
}

function removePopup(): void {
  popup.value?.remove()
  popup.value = undefined
}

onMounted(() => {
  if (mapContainer.value) {
    intersectionObserver = new IntersectionObserver(
      (entries) => {
        const entry = entries[0]
        isVisible.value = entry?.isIntersecting ?? false
      },
      { threshold: 0 },
    )
    intersectionObserver.observe(mapContainer.value)
  }
})
</script>

<script lang="ts">
// Module-level state shared across all VMap instances
let activeMapCount = 0
const MAX_ACTIVE_MAPS = 8
</script>

<template>
  <div :id="`map-${id}`" ref="mapContainer" class="v-map" />
</template>

<style lang="css" scoped>
.v-map {
  height: 280px;
  width: 100%;
  isolation: isolate;
}
</style>
