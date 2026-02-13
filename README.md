# Bloodstone Distribution Helper for Guilds
#### Data Management and Distribution
* **Automated Calculation:** Automatically distributes a defined total of Bloodstones equally across the current member list.
* **Multi-Character Allocation:** Supports assigning multiple alt characters to a single member, with automatic calculation of the per-character share.
* **Member CRUD Operations:** Full functionality to add, edit, and delete guild members including name, activity points, and character preferences.
* **Persistent Data:** Integration with the Browser LocalStorage API ensures that guild rosters and total amounts are saved locally and persist across sessions.

#### Administrative Tools
* **System Export:** Integrated screenshot functionality using the html2canvas library to generate PNG images of the distribution table for external sharing.
* **UI-Aware Capture:** Export script automatically removes action buttons and navigation elements during the screenshot process for a clean output.
* **Timestamp Logging:** Automatic tracking of the last modification date and time, displayed in a standardized system format.
* **Data Reset:** Secure reset protocol to clear the local database for new distribution cycles.

#### User Interface and Design
* **Optimized Layout:** Wide-format, centered container (1400px) designed for high-density data visibility.
* **Visual Hierarchy:** Distinct separation between the global status HUD and the detailed member breakdown table.
* **Standardized Alignment:** Precise vertical alignment between branding, status indicators, and data tables.
* **Component Styling:** Custom-themed modals for data entry and confirmation utilizing a consistent color palette and typography.

#### Technical Specifications
* **Architecture:** Vanilla JavaScript (ES6+), HTML5, and CSS3.
* **External Dependencies:** html2canvas for image rendering and Google Material Icons for interface elements.
* **Responsive Styling:** Utilizes Flexbox for alignment and relative units for consistent rendering across various desktop resolutions.
