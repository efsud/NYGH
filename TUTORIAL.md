# NYGH Parking & Mode Choice — Video Walkthrough

[Watch the tutorial](https://efsud.github.io/NYGH/tutorial.html) · [Open the dashboard](https://efsud.github.io/NYGH/)

## Caption

A guided walkthrough of the North York General Hospital / Point A parking and mode-choice dashboard. Explore how changes in parking, carpool, and transit costs interact with commuting frequency and travel-mode choice. The tutorial shows how to set a scenario, apply changes, compare Drive and Transit predictions, read the area-level staff-count legend, and toggle the map overlays. Results are model-based what-if estimates, not observed travel counts.

**Example shown:** +$20 parking-cost change, five commuting days per week, followed by a -$20 transit-cost change. These are illustrative inputs, not a policy recommendation.

**Built with:** JavaScript, Mapbox GL JS, GeoJSON, and a mode-choice model.

#TransportationEngineering #ParkingManagement #ModeChoice #DataVisualization #DecisionSupport

## Steps

1. Start with all cost changes at zero and inspect the selected mode’s predicted staff counts.
2. Enter +20 in Parking Cost and select five commuting days per week. Cost inputs represent changes from the baseline.
3. Click Apply Changes and read the Drive predictions against the Mode Choice Population legend.
4. Select Transit and apply the same scenario to compare modes.
5. Enter -20 in Transit Cost and apply again to explore a transit-cost reduction.
6. Use Toggle to hide or show the colored areas and centroid points.
7. Reload the dashboard to restore the default inputs.

The video is a silent, captioned walkthrough made from actual dashboard captures. Orange outlines highlight the controls discussed in each step.
