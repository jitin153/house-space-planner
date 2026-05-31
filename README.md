# Accurate House Space Planner

An advanced, engineering-grade Single-Page Web Application designed for architects, interior designers, and civil estimators to calculate the exact internal usable (open) area of a residential or commercial floor plan. 

Unlike generic design tools that round off dimensions, this application focuses on absolute mathematical accuracy, tracking micro-details down to fractional inches (e.g., `4.5"` or `0.75"`) to eliminate discrepancy between on-screen blueprints and on-site execution.

---

## 🚀 Key Features

* **📐 Micro-Detail Estimation:** Dynamically factors in base wall thicknesses along with editable global modifiers for Single/Both Side Plaster and Single/Both Side Tiles.
* **⛓️ Progressive Chain Partitioning:** Supports adding dynamic vertical and horizontal partition walls. Custom positioning operates on a continuous chain logic (measuring inside-to-inside clear space from the immediate preceding adjacent wall rather than the outer boundary).
* **🧭 Static Canvas Orientation with Dynamic Labels:** To eliminate axis-swapping orientation bugs, the layout keeps a stable viewport (Gate permanently at the bottom). Selecting a facing direction (N/S/E/W) instantly and intelligently updates the perimeter alignment text labels.
* **🔢 Zero-Rounding Floating-Point Precision:** Automatically converts all inch configurations to decimal feet ($Value \div 12$). Every metric—including Internal Width, Internal Depth, Open Area, and Wall Loss Area—is strictly calculated via a single master state waterfall function to prevent JavaScript float errors.
* **📊 Calculations Breakdown Modal:** Features a dedicated mathematical auditing modal that reveals the exact step-by-step reduction formulas used to arrive at the final square footage.
* **📱 Fluid Responsive Layout:** Built using modern Bootstrap 5 grid mechanics. The HTML5 Canvas dynamically scales to utilize 100% card width on large screens (Mac/Desktop monitors) while perfectly stacking vertically on Mobile/Tablet viewports with zero horizontal scrolling overflow.
* **💾 Native Canvas Exports:** Offers native canvas scale controls (Zoom In / Zoom Out) and a lightweight *Download Layout* button that exports high-resolution PNG blueprints without relying on bulky or heavily licensed third-party libraries.

---

## 🛠️ Tech Stack & Architecture

- **Frontend:** HTML5, CSS3, Bootstrap 5 (UI Framework)
- **Core Logic:** Pure Vanilla JavaScript (ES6+)
- **Graphics Engine:** Native HTML5 Canvas API
- **Licensing:** 100% Free & Open-source dependencies (Zero legal or security compliance risks from third-party libraries).

---

## 📖 How to Use

1. **Define the Plot:** Input your total plot Width and Depth (in feet).
2. **Set the Facing Direction:** Select your plot's orientation to automatically position the directional labels relative to your bottom-facing main gate.
3. **Adjust Boundaries:** Input wall thicknesses for all 4 sides and toggle internal/external plaster or tile offsets.
4. **Chain Rooms Together:** Use the `+` buttons to add horizontal or vertical dividers. Check *Custom Position* to lock a partition wall an exact clear distance away from the previous wall.
5. **Verify & Export:** Open the *Calculation Breakdown* to double-check the structural math, adjust your zoom, and hit *Download Layout* to save your crisp PNG schematic.
