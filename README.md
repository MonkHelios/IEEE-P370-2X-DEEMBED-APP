# IEEE P370 2X-Thru Fixture De-Embedding App

A Streamlit web application for **IEEE P370 compliant 2X-Thru fixture de-embedding** of S-parameter (Touchstone) measurements, powered by [`scikit-rf`](https://scikit-rf.org/) (`IEEEP370_SE_NZC_2xThru`).

![Block Diagram: Fixture A - DUT - Fixture B](P370_Block.JPG)

## Features

- **Symmetric & Asymmetric Fixtures:** De-embed identical left/right fixtures (`Fixture A = Fixture B`) from a single 2X-Thru standard, or distinct fixtures (`Fixture A ≠ Fixture B`) using separate 2X-Thru standards.
- **1X Fixture Extraction:** Split 2X-Thru standards into 1X fixture models (`FixtureA_1x.s2p`, `FixtureB_1x.s2p`) with 1X vs. 2X S-parameter overlay plots.
- **DUT De-Embedding:** Remove fixture effects from composite `FIX-DUT-FIX` measurements via inverse fixture cascading (`fixture_l.inv ** composite ** fixture_r.inv`).
- **Verification Plots:** Inspect `S11`, `S21`, `S12`, and `S22` (dB) along with Hamming-windowed Time-Domain Reflectometry (TDR) impulse responses.
- **Touchstone Export:** Download tab-delimited `.s2p` files in Real/Imaginary (`RI`) format with IEEE P370 metadata headers.

## Quick Start

### Prerequisites

- Python 3.9+

### Installation & Run

```bash
git clone https://github.com/MonkHelios/IEEE-P370-2X-DEEMBED-APP.git
cd IEEE-P370-2X-DEEMBED-APP
pip install -r requirements.txt
streamlit run app.py
```

## Usage Workflow

1. **Fixture Configuration:** Select whether the test setup uses **1** (symmetric) or **2** (asymmetric) distinct fixture types.
2. **Calibration Standards (2X Thru):** Upload the 2X-Thru Touchstone file(s). Optionally plot the 2X-Thru S-parameters or generate, inspect, and download the bisected 1X fixture `.s2p` file(s).
3. **Composite Measurement (`FIX-DUT-FIX`):** Upload the raw composite measurement containing the fixtures and DUT.
4. **Execution & Extraction:** Click **Run IEEE P370 De-embedding** to view the extracted DUT S-parameters and TDR impulse response, and download `DeEmbedded_DUT.s2p`.

## Notes & Roadmap

- **Current Implementation (v1):** Single-ended, Non-Impedance Corrected (NZC) 2X-Thru de-embedding (`IEEEP370_SE_NZC_2xThru` in `scikit-rf==1.4.0`), targeting 2-port `.s2p` networks.
- **Planned (v2):** Time-Domain Layer Peeling / Impedance-Corrected (ZC) 2X-Thru de-embedding.

## Repository Structure

```text
.
├── app.py                   # Main Streamlit application
├── requirements.txt         # Python dependencies
├── P370_Block.JPG           # Fixture A - DUT - Fixture B block diagram
├── .streamlit/config.toml   # Streamlit configuration
├── app_old1.py              # Archived earlier revision
└── app_old2.py              # Archived earlier revision
```

## Author

Aditya Mukherjee ([mukherjee.tech](https://mukherjee.tech))
