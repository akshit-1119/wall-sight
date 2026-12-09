# wall-sight
Wall Sight is an innovative home mapping and visualization solution that enables users to digitally map their homes, visualize wall structures, and explore their spaces through an interactive 3D environment.
WallSight: Sub-Surface Wall Hazard Detection System

Preventing catastrophic structural, electrical, and plumbing failures before the drill bit ever touches the wall.

 Table of Contents

The Problem

Real-World Impact & Case Studies

Our Solution

Key Features

System Architecture

Getting Started

Roadmap

Contributing

License

The Problem

Drilling blindly into drywall, plaster, or concrete without knowing what lies behind the surface is one of the most frequent yet hazardous mistakes in residential renovations and commercial construction. A single misplaced hole can trigger immediate safety emergencies, cascading utility failures, and massive financial liabilities:

Pressurized Water & Fire Suppression Lines: Puncturing domestic water risers or wet-pipe fire sprinkler systems causes instant flooding, destroys electrical switchgear, and triggers building-wide emergency evacuations. Delayed "slow leaks" from nicked PEX/PVC pipes also lead to hidden structural rot and toxic mold.

High-Voltage Electrical Conduits: Striking live 120V–480V wiring risks fatal electrocution and arc-flash burns. Partially nicked wire insulation creates high-resistance hotspots inside wall cavities that can ignite fires months later.

Gas Lines & HVAC Refrigerant Pipes: Rupturing concealed natural gas lines (CSST or black-iron) fills wall cavities with explosive gas that can be ignited by a drill motor's sparks.

Structural Integrity & Post-Tension Cables: In concrete slabs and load-bearing walls, drilling blindly can sever rebar or post-tensioned steel cables held under tens of thousands of pounds of tension—causing violent structural whip hazards and compromising floor load capacities.

Real-World Impact & Case Studies

High-Rise Flooding Disasters: In multiple documented incidents (such as the 2011 Manhattan luxury high-rise flood), contractors installing simple wall fixtures punctured main pressurized risers, cascading water down 10+ floors and causing millions of dollars in damage to elevators and interiors.

Subway & Infrastructure Breaches: On an urban scale, blind surface boring in cities like Tokyo, Moscow, and Los Angeles has pierced directly through active underground transit tunnel roofs, narrowly missing passing trains.
 Our Solution

WallSight is an integrated sub-surface detection and visualization tool designed to map hidden utilities and structural elements behind walls in real time. By combining multi-modal sensor fusion with an intuitive visual interface, users can identify live AC wires, copper/PEX pipes, metal studs, and structural voids prior to drilling.

Key Features

Live AC Voltage Detection: Non-contact electromagnetic sensing to pinpoint active electrical wiring and shielded conduits.

Pipe & Moisture Profiling: Capacitive and thermal differential scanning to distinguish between empty voids, wooden studs, and fluid-filled pipes.

Ferrous & Non-Ferrous Metal Tracking: High-sensitivity inductive sensing to detect rebar, metal studs, and copper tubing.

Real-Time Depth & Hazard Mapping: Visualizes detected anomalies with depth estimation and clear SAFE / CAUTION DO NOT DRILL indicators.

Active Drill-Stop Alerts: Audible and haptic feedback when approaching a critical utility zone.

System Architecture

+-------------------------------------------------------+
|                  Sensor Array (Front-End)             |
|  [Capacitive]   [Inductive]   [EMF/AC]   [Thermal IR] |
+---------------------------+---------------------------+
                            | (I2C / SPI / ADC)
                            v
+-------------------------------------------------------+
|              Microcontroller (ESP32 / MCU)            |
|   - Signal Filtering & Noise Cancellation             |
|   - Sensor Fusion & Material Classification           |
+---------------------------+---------------------------+
                            | (BLE / Wi-Fi / Serial)
                            v
+-------------------------------------------------------+
|             User Interface (OLED / Mobile App)        |
|   - 2D Wall Cross-Section Heatmap                     |
|   - Hazard Warnings & Calibration Controls            |
+-------------------------------------------------------+


 Getting Started

Prerequisites

Hardware: Microcontroller (e.g., ESP32), capacitive/inductive sensor modules, non-contact AC voltage sensor, and OLED display (see /hardware/BOM.md for full list).

Software: PlatformIO or Arduino IDE, Python 3.9+ (for data visualization dashboard).

Installation

Clone the repository:

git clone https://github.com/yourusername/wallsense.git
cd wallsense


Flash the Firmware:

cd firmware
pio run --target upload


Launch the Visualization Dashboard (Optional):

cd dashboard
pip install -r requirements.txt
python app.py


 Roadmap

[x] Research and document blind-drilling failure modes and hazard categories

[x] Core sensor fusion algorithm for stud vs. metal pipe differentiation

[ ] Integrate thermal imaging overlay for active hot-water line detection

[ ] Mobile companion app (iOS/Android) with AR wall-overlay mode

[ ] Machine learning model for classifying PEX/PVC plastic piping

 Contributing

Contributions are welcome! Whether you are improving sensor filtering algorithms, designing a 3D-printable enclosure, or enhancing the UI, please feel free to submit a Pull Request.

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingFeature)

Commit your Changes (git commit -m 'Add some AmazingFeature')

Push to the Branch (git push origin feature/AmazingFeature)

Open a Pull Request

 License

Distributed under the MIT License. See LICENSE for more information.
