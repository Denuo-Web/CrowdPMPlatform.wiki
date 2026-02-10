The map and ball code mostly in two files

## MapPage.tsx

This is a container page that handles all data fetching and state management. It never renders a ball itself — it transforms raw API data into a simple MeasurementPoint[] array and hands it to Map3D.

The flow is:

1. **Batch list** — fetched via React Query listBatches() → populates the <select> dropdown
1. **Batch detail** — when a batch is selected, a second query fetchBatchDetail() fetches the individual measurement points
1. **Data transformation** — pointsToMeasurementRecords() normalizes API points into MeasurementRecord[], then the data useMemo at MapPage.tsx:475] strips them down to the shape Map3D expects: { lat, lon, timestamp, value, precision, altitude }
1. **Selection state** — selectedIndex (driven by the slider and indexOverride tells Map3D which single point to highlight as "the ball"


## Map3d.tsx — The rendering engine
This component owns the Google Map instance and uses deck.gl @deck.gl/google-maps to overlay WebGL layers on top of it. The critical function is createLayers. 

## How the Ball Gets Rendered

```typescript
// ── createLayers ─────────────────────────────────────────────────────
// Builds the deck.gl Layer[] that gets overlaid on the Google Map.
// Called on every data or selection change via syncOverlay().
// Returns two layers: a PathLayer (the breadcrumb trail) and a
// SimpleMeshLayer (the colored sphere / "ball").
function createLayers(
  series: MeasurementPoint[],
  selectedIndex: number,
  onSelectIndex: ((index: number) => void) | undefined,
  sphereGeometry: SphereGeometry
): Layer[] {
  if (!series.length) return [];

  // ── 1. Compute value range for color mapping ──────────────────────
  // Scans the full series to find min/max PM2.5 values.
  // These bounds feed into interpolateColor() so the ball's color
  // reflects where its value falls on a green-to-red gradient.
  let min = Infinity;
  let max = -Infinity;
  for (const point of series) {
    if (point.value < min) min = point.value;
    if (point.value > max) max = point.value;
  }
  const [scaledMin, scaledMax] = ensureRange(min, max);

  // ── 2. Build the breadcrumb path ─────────────────────────────────
  // Flattens every point into [lon, lat, 0] for the PathLayer.
  // This draws the blue connecting line between all measurement
  // locations on the map.
  const pathPoints = series.map((point) => [point.lon, point.lat, 0]);
  const selected = series[selectedIndex] ?? series[series.length - 1];

  const pathLayer = new PathLayer<PathDatum>({ /* ... */ });

  // ── 3. The ball: a SimpleMeshLayer with a SphereGeometry ─────────
  // Only ONE sphere is rendered at a time — the currently selected
  // measurement point. The sphere's mesh is a pre-allocated
  // SphereGeometry(radius=1) that gets scaled per-point.
  //
  // Key accessors:
  //   getPosition → places the sphere at [lon, lat, altitude]
  //   getColor    → green-to-red gradient based on PM2.5 value
  //   getScale    → sphere radius derived from GPS precision field;
  //                 larger precision = bigger sphere (more uncertainty)
  //   pickable    → true, so deck.gl hit-tests clicks against it
  //   onClick     → forwards the clicked point's index back to
  //                 MapPage via onSelectIndex (currently only fires
  //                 for the single visible sphere)
  const sphereLayer = new SimpleMeshLayer<MeasurementPoint & { index: number }>({
    id: "measurement-sphere",
    data: selected ? [{ ...selected, index: selectedIndex }] : [],
    mesh: sphereGeometry,
    getPosition: (d) => [d.lon, d.lat, (d.altitude ?? 0)],
    getColor: (d) => {
      const base = interpolateColor(d.value, scaledMin, scaledMax);
      return [...base, 220] as [number, number, number, number];
    },
    getScale: (d) => {
      const radiusMeters = Math.max(0.5, (d.precision ?? 20) / 2);
      return [radiusMeters, radiusMeters, radiusMeters];
    },
    pickable: true,
    onClick: (info) => {
      const index = info.object?.index;
      if (typeof index === "number" && onSelectIndex) onSelectIndex(index);
    }
  });

  return [pathLayer, sphereLayer];
}
```

