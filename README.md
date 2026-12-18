# Human Activity Recognition & Event Detection

**Digital Health Technical Project | Hochschule Düsseldorf (HSD) | Winter Semester 2026/27**

## Overview

This collaborative student project aims to build a quality-checked, documented and reusable dataset of human movement recorded with wearable sensors. The dataset is intended for research in digital health, machine learning and movement analysis.

The dataset supports two types of tasks:

- **Human Activity Recognition (HAR):** classification of activities from sensor recordings.
- **Event Detection:** identification of specific movement events within continuous recordings.

**Project status:** Dataset development and documentation are in progress.

## Sensor Setup

The current measurement protocol specifies MbientLab MetaMotionS sensors with a sampling frequency of 50 Hz. The recording setup uses four body locations and captures two types of sensor data:

| Signal | Axes | Unit |
| --- | --- | --- |
| Accelerometer | X, Y, Z | g |
| Gyroscope | X, Y, Z | °/s |

<p align="center">
  <img src="docs/images/sensor_placement.png" alt="Sensor placement on the left wrist, right wrist, right thigh and torso" width="460">
</p>
<p align="center"><em>Figure 1. Sensor placement and measurement setup.</em></p>

## Data Collection and Annotation

Two tools are used to record sensor data and ground-truth annotations:

| Tool | Purpose |
| --- | --- |
| [HEDAR_DataCollector](https://github.com/MelikcanAkcay/HEDAR_DataCollector) | Sensor recording and data export |
| [Activity Tracker](https://github.com/a-rabanus/activity_tracker) | Activity and event annotation |

Both tools use the same trial ID and sensor start time as a common reference. Timestamp alignment is checked during data processing.

Two scenarios (`SC01` and `SC02`) contain the same activities and events in different orders. Their definitions are maintained in the Activity Tracker repository.

## Data Access and Structure

Raw recordings are stored in the restricted HSD Teams/SharePoint workspace:

`Digital Health 2026/2027 → Digital Health Technical Project → raw_data`

Authorized project members can download the recordings for local processing. **Raw recordings, annotations and identifying participant information must not be committed to this public repository.**

Each recording is identified by a unique trial ID following the convention:

```text
YYYYMMDD_Pxx_Sxx_SCxx
```

Example: `20261117_P03_S03_SC01` (date, participant, session, scenario).

The shared raw data archive is organized into trial folders. A complete trial is expected to contain four accelerometer files, four gyroscope files, one CSV annotation file and one sensor timing file.

| File pattern | Content |
| --- | --- |
| `<trial_id>_<position>_acc.csv` | Accelerometer measurements |
| `<trial_id>_<position>_gyro.csv` | Gyroscope measurements |
| `<trial_id>_labels.csv` | Activity and event annotations |
| `<trial_id>_stop_times.json` | Sensor start and stop times |

Valid positions: `left_wrist`, `right_wrist`, `right_thigh`, `torso`.

The Activity Tracker also exports SQLite annotations. Physical sensor IDs are recorded separately in the DataCollector's `data/metadata/recording_log.csv`.

## Repository Structure

```text
.
├── data/           # Dataset-related structure and metadata
├── docs/           # Project documentation
├── notebooks/      # Exploratory analysis
├── protocols/      # Measurement protocols
├── src/            # Source code
├── main.py         # Python entry-point file
├── pyproject.toml  # Python project configuration
├── uv.lock         # Dependency lock file
├── LICENSE
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ZDDuesseldorf/human_activity_recognition_zdd2026.git
cd human_activity_recognition_zdd2026
```

If you need recording data, obtain it through the restricted SharePoint workspace. Detailed environment setup and processing instructions will be added once verified.

## Dataset Workflow

```mermaid
flowchart LR
    A[Data collection and annotation] --> B[Raw data in SharePoint]
    B --> C[Processing and quality checks]
    C --> D[Integration]
    D --> E[Versioned dataset]
```

This describes the intended project workflow. Before release, recordings should be checked for completeness, consistent trial IDs, valid annotations and timestamp alignment.

## Dataset Releases

The project aims to provide an initial beta dataset, an improved dataset version and a final `v1.0` release. Release documentation will describe the dataset version, changes, data access and known limitations.

## Contributing

The project is organized into six work packages: dataset design, sensors, data collection, annotation, data processing and integration.

Contributions are coordinated through GitHub issues and pull requests. Please follow the agreed team conventions, document changes and keep restricted data out of the repository.

## License

See [LICENSE](LICENSE) for the repository's software license. Dataset access and usage conditions are separate and will be documented with the dataset release.