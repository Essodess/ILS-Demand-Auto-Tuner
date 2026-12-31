
Eliminate manual ILS slider micromanagement across your star cluster. **ILS Demand Auto-Tuner** monitors every Interstellar Logistics Station (ILS) in your galaxy and automatically widens receiver storage caps only when real-world travel latency causes stock-outs.

## Features
- **Closed-Loop Dynamic Scaling:** Whenever a **Local Receiver** (Drones in transit) or **Remote Receiver** (Vessels in transit) hits `0` stock while shipments are actively en route, its storage limit automatically steps up by your configured increment up to your chosen hard cap.
- **First-Delivery Guard:** Newly configured slots hold at their starting buffer until their first shipment arrives so long-haul initial deliveries never trigger premature bumps.
- **Auto-Default on Receiver Selection:** Automatically snaps newly assigned or toggled **Local Receiver** (`2,000` default) and **Remote Receiver** (`4,000` default) slots to your preferred starting buffer instead of vanilla's `10,000-20,000`.
- **In-Game Excluded Items Manager:** Pre-excludes Space Warpers, Fuel Rods, and Universe Matrices out of the box, with a collapsible alphabetical checklist (`uncheck to remove`), native DSP icon picker (`+ Add Excluded Item`), **+ Exclude All Buildings** preset, and **Clear Exclusion List** button right inside the UI.
- **In-Game GUI (`F8`):** Starts hidden (`F8` to toggle). Window position, exclusions, and tuning limits persist automatically, with a **Restore Defaults** button in the header.

## Feedback & Bug Reports
Have a suggestion, question, or bug report? Open an issue on the [GitHub Issues Page](https://github.com/Essodess/ILS-Demand-Auto-Tuner/issues).

## Credits
Designed, tested, and maintained by **Essodess**; C# implementation scaffolded with AI assistance.
