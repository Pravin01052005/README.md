Cellular Network Frequency Planning and Propagation Analysis Report
Author: Pravin Maurya (RF Systems Engineering Division)
Project Scope: Mid-Sized City Cellular Coverage & Spectrum Optimization (GSM 900 MHz)
1. Executive Summary & Design Parameters
This report outlines the comprehensive RF planning and propagation analysis for deploying a cellular mobile network in a mid-sized city with an approximate service area radius of $5\text{ km}$. The primary objective is to balance high subscriber capacity in dense urban centers with wide-area coverage in suburban and open fringes using GSM 900 MHz architecture.
•	Operating Standard: GSM 900 MHz (Band: 890–915 MHz Uplink, 935–960 MHz Downlink)
•	Total Available Bandwidth: $25\text{ MHz}$ duplex bandwidth
•	Target Service Area: Circular city region with a $5\text{ km}$ radius ($\approx 78.5\text{ km}^2$)
•	Propagation Model: Okumura-Hata Model for path loss estimation across urban, suburban, and open environments.
2. Cell Planning & Hexagonal Grid Topology
To achieve seamless geographic coverage without coverage holes or excessive overlap, the service area is modeled using a regular Hexagonal Grid Pattern.
•	Cell Radius ($R$): $1.0\text{ km}$ ($1000\text{ m}$) for urban core, scaling to $1.5\text{ km}$ in suburban fringes.
•	Justification: A $1\text{ km}$ radius in the urban core provides an optimal compromise between handling high traffic density (subscribers per square kilometer) and maintaining manageable base station counts. Hexagons are chosen over circles because they eliminate coverage gaps and overlapping interference zones.
•	Total Cells: Approximately 19 base station cells arranged in a concentric multi-tier cluster layout covering the $5\text{ km}$ radius.
3. Frequency Planning & Channel Allocation (GSM 900 MHz)
In GSM 900 MHz, the $25\text{ MHz}$ bandwidth is divided into $124$ carrier frequencies using Frequency Division Multiple Access (FDMA) with a channel spacing of $200\text{ kHz}$.
•	Frequency Reuse Pattern: Cluster Size $N = 7$ with a reuse set of $7/21$ (where available channels are divided into 7 distinct cell groups, each utilizing 3 frequency sub-bands).
•	Co-Channel Interference Protection: The reuse distance $D$ is given by $D = R \sqrt{3N}$. For $N = 7$, $\frac{D}{R} = \sqrt{21} \approx 4.58$, which guarantees a safe Signal-to-Interference Ratio ($\text{SIR} \ge 18\text{ dB}$), keeping co-channel interference well below perceptual thresholds.
Channel Allocation Matrix (Sample Sub-Bands)
•	Cell Group 1: Channels C1, C8, C15, C22
•	Cell Group 2: Channels C2, C9, C16, C23
•	Cell Group 3: Channels C3, C10, C17, C24
•	Cell Group 4: Channels C4, C11, C18, C25
•	Cell Group 5: Channels C5, C12, C19, C26
•	Cell Group 6: Channels C6, C13, C20, C27
•	Cell Group 7: Channels C7, C14, C21, C28
4. Propagation Modeling (Okumura-Hata Model)
To predict median path loss ($L_{p}$) in urban environments at $f = 900\text{ MHz}$, the Okumura-Hata empirical formula is applied:
$$L_{p} (\text{urban}) = 69.55 + 26.16 \log_{10}(f) - 13.82 \log_{10}(h_{te}) - a(h_{re}) + [44.9 - 6.55 \log_{10}(h_{te})] \log_{10}(d)$$
Where:
•	$f = 900\text{ MHz}$ (Frequency)
•	$h_{te} = 30\text{ m}$ (Effective Base Station Antenna Height)
•	$h_{re} = 1.5\text{ m}$ (Mobile Receiver Height)
•	$d = 1.0\text{ km}$ (Cell Edge Distance)
•	$a(h_{re}) = 0.8\text{ dB}$ (Correction factor for medium-sized city mobile antenna)
Path Loss & Received Signal Strength Calculation (Cell Edge at $d = 1\text{ km}$)
1.	Predicted Path Loss ($L_{p}$): $\approx 139.2\text{ dB}$
2.	Transmitter Power ($P_{t}$): $+43\text{ dBm}$ ($20\text{ W}$)
3.	Antenna Gain: $+12\text{ dBi}$ (Base station) + $0\text{ dBi}$ (Mobile)
4.	Received Signal Strength ($P_{r}$):
$$P_{r} = P_{t} + G_{t} + G_{r} - L_{p} = 43 + 12 + 0 - 139.2 = -84.2\text{ dBm}$$
5.	Conclusion: Since $-84.2\text{ dBm}$ is well above the GSM receiver sensitivity threshold ($\approx -104\text{ dBm}$), mobile users at the cell edge will maintain clear call connectivity with adequate fade margin.
5. Base Station Antenna Configuration
To maximize sector coverage and minimize spillover interference, a 3-Sector Antenna Configuration is deployed per base station site.
•	Antenna Height ($h_{te}$): $30\text{ meters}$ on rooftop/monopole masts.
•	Antenna Gain: $15\text{ dBi}$ directional panel antennas with a $65^\circ$ horizontal beamwidth.
•	Electrical Down-Tilt: $4^\circ$ to restrict cell footprint, reduce overlapping signal reach into neighboring cells, and mitigate co-channel interference.
•	Antenna Radiation Pattern (Text Illustration):
[ Sector 1: 0° - 120° ]
               ^     ^     ^
              /       \     \
 [ Sector 3 ] ---------+--------- [ Sector 2 ]
 (240° - 360°)         |         (120° - 240°)
                       + (Base Station Mast)
6. Handoff Strategy & Interference Management
•	Handoff Strategy: Implements Received Signal Strength Indicator (RSSI) and Bit Error Rate (BER) threshold-based assisted handoff. When a mobile station's RSSI drops below $-85\text{ dBm}$ in the serving cell while a neighboring cell's pilot signal strengthens by $>3\text{ dB}$, the Base Station Controller (BSC) initiates a seamless intra-system handoff.
•	Interference Sources & Mitigation:
1.	Co-Channel Interference (CCI): Mitigated by strict adherence to the $N=7$ reuse cluster distance and sectorization.
2.	Adjacent Channel Interference (ACI): Controlled via tight base station bandpass filtering and strict $200\text{ kHz}$ channel spacingguard bands.
3.	External Inter-system Interference: Addressed by antenna null steering and spatial isolation.

