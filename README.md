# Load Profile & TOU Simulator

[English](README.md) | [ภาษาไทย](README_TH.md)

## Overview

Analyze electricity **load profile** data (power readings, usually every 15 minutes) and simulate **TOU (Time of Use)** or single-rate electricity cost. The app runs in your web browser on your own computer, so your data stays local.

## Features

1. **Upload** `.csv`, `.txt`, `.xlsx`, or `.xls` files (up to 20 files, 50 MB each, 200 MB total). Multiple files are combined automatically.
2. **Configure billing**: choose TOU or single rate, enter the rates, the On-Peak hours, and a holiday list.
3. **Review results** in four tabs:
   - **Energy Overview**: total energy (kWh), peak demand (kW), estimated cost, and anomalies.
   - **Daily Insights**: a 15-minute chart and table for a selected day.
   - **Shift Graph**: move load earlier or later and compare it with the original.
   - **Cost Analysis**: cost summaries by total, month, day, or custom date range.
4. **Download** the results as CSV files.

For a full walkthrough, see the [User Guide](docs/USER_GUIDE_EN.md).

## Tech Stack

- **Python 3.12** (recommended; used by CI workflows)
- `pandas`, `numpy`, `plotly`, `streamlit`, `openpyxl`, `xlrd` (`xlwt` is included in the install command in [GETTING_STARTED_EN.md](docs/GETTING_STARTED_EN.md), though not imported in the current code)
- `unittest` (built-in) with `requirements-test.txt` for testing

## Download (Windows)

Download the latest build from the [Releases page](https://github.com/OkayOkay101/DATAelectricWORKs/releases). Extract the zip and double-click `DATAelectricWORKs.exe`. Python does not need to be installed.

The executable is not digitally signed, so Windows may show a SmartScreen warning. Choose "More info", then "Run anyway", if you trust the download.

## Setup and Usage (Run from Source)

```bash
python -m venv venv
venv\Scripts\activate            # macOS / Linux: source venv/bin/activate
pip install pandas numpy plotly streamlit openpyxl xlrd xlwt
streamlit run app.py
```

You can also launch the app via `python run_main.py`. To generate sample data in `mock_data/`, run `python generate_mock_data.py`.

### Run Tests

```bash
pip install -r requirements-test.txt
python -m unittest discover -s tests -p "test_*.py"
```

## Project Structure

| Path | Purpose |
| :--- | :--- |
| `app.py` | Streamlit user interface |
| `data_handler.py` | Upload checks, file parsing, and preprocessing |
| `tou_analyzer.py` | TOU period assignment, cost, and anomaly detection |
| `generate_mock_data.py` | Generates sample data in `mock_data/` |
| `run_main.py` | Launcher that starts the app with Streamlit |
| `packaging/` | Windows PyInstaller build script and launcher |
| `scripts/` | Repository checks (such as syntax verification) |
| `tests/` | Unit and documentation tests |
| `docs/` | Bilingual user and developer guides |

For full developer details (CI workflows, Windows build, and test details), see the [Developer Guide](docs/DEVELOPMENT_EN.md).

## Documentation

| Document | Language |
| :--- | :--- |
| [User Guide](docs/USER_GUIDE_EN.md) / [คู่มือผู้ใช้งาน](docs/USER_GUIDE_TH.md) | EN / TH |
| [Quickstart Guide](docs/GETTING_STARTED_EN.md) / [คู่มือเริ่มต้นใช้งานอย่างรวดเร็ว](docs/GETTING_STARTED_TH.md) | EN / TH |
| [Input Formats](docs/INPUT_FORMATS_EN.md) / [รูปแบบข้อมูลนำเข้า](docs/INPUT_FORMATS_TH.md) | EN / TH |
| [Troubleshooting](docs/TROUBLESHOOTING_EN.md) / [แก้ปัญหาการใช้งาน](docs/TROUBLESHOOTING_TH.md) | EN / TH |
| [Developer Guide](docs/DEVELOPMENT_EN.md) / [คู่มือนักพัฒนา](docs/DEVELOPMENT_TH.md) | EN / TH |
| [Functional Tests](docs/FUNCTIONAL_TESTS_EN.md) / [การทดสอบเชิงฟังก์ชัน](docs/FUNCTIONAL_TESTS_TH.md) | EN / TH |
| [Test Quality](docs/TEST_QUALITY_EN.md) / [คุณภาพของการทดสอบ](docs/TEST_QUALITY_TH.md) | EN / TH |

## License

No license file has been added yet.
