# OITM: Object-Type Interaction and Temporal Model for OCPM

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![PM4Py](https://img.shields.io/badge/PM4Py-2.0-orange)](https://pm4py.fit.fraunhofer.de/)

> **A PM4PY implementation of the Object-Type Interaction and Temporal Model (OITM) for analyzing OCEL 2.0 event logs. This tool discovers quantitative process relationships using temporal confidence scores, Connection Frequency (CF), Average Interaction Counts (AIC), and dominant activity Qualifiers (Q).**

## Project Overview

Welcome! The primary aim of this project is to uncover and leverage the relationships between different types of objects within **Object-Centric Event Logs (OCEL)**. These insights are used to optimize process models, reduce complexity, and enable data-driven object-type clustering.

Traditional approaches often rely on abstract cardinalities (e.g., "one-to-many") that obscure operational reality. This work introduces **OITM**, a novel discovery approach that transitions from structural possibility to quantitative operational profiling by introducing statistically grounded interaction metrics.

## Key Features

* **Multi-Factor Scoring Model:** Quantifies object relationships using a combination of shared activities, co-occurrence, and temporal proximity.
* **Advanced Interaction Metrics:**
    * **Temporal Confidence Scores:** Explicitly quantifies the consistency of lifespan dependencies (e.g., "Precedes", "During") to reveal process deviations.
    * **Connection Frequency (CF):** Provides precise statistical metrics (average, min, max) on the breadth of object-to-object relationships, replacing vague UML cardinalities.
    * **Average Interaction Count (AIC):** Measures the depth and intensity of collaboration between object pairs throughout their lifespans.
    * **Dominant Qualifiers (Q):** Identifies the primary activity driving the relationship between two object types.
* **Graph-Based Visualization:** Visualizes the OITM model with a data-rich graphical notation that centralizes interaction metrics.
* **Object-Type Clustering:** Uses the calculated interaction strengths to cluster object types, simplifying complex process models and identifying functional groups.

## Methodology (OITM Metrics)

This repository implements the following metrics defined in the research:

| Metric | Description |
| :--- | :--- |
| **TOTEM (Confidence)** | Enhances binary temporal thresholds with a percentage score, indicating how consistently a temporal rule (e.g., *Order precedes Delivery*) holds across the log. |
| **AIC (Avg Interaction Count)** | The mean number of shared events per object pair. High AIC indicates "operationally dense" interactions (e.g., *Trucks* and *Containers*). |
| **CF (Connection Frequency)** | Captures structural multiplicity (e.g., one Order connects to 23 Containers on average). It replaces static "1:N" labels with distributional data. |
| **Qualifier (Q)** | The most frequent shared activity (e.g., "load container") that explains *why* two objects are related. |

## Technologies Used

* **Python**: Core programming language.
* **PM4PY**: Used for handling OCEL 2.0 standards and process mining algorithms.
* **NetworkX**: Used for graph generation and visualization of object interactions.
* **Matplotlib/Viz**: For rendering the OITM graph outputs.

## Data Format

This project expects **OCEL 2.0** event logs in JSON format (as used by PM4Py). At minimum, the log should include:

* **Events** with timestamps and activity names.
* **Object references** linking events to one or more object instances.
* **Object types** and object identifiers consistent across the log.

If your OCEL file follows the standard schema used in the `Sample Datasets/` folder, it should work out of the box. For custom logs, ensure the OCEL 2.0 fields are present and valid.

## Getting Started

To get started with the project, clone the repository and follow the instructions below to run the code and generate interaction models and clusters.

### Prerequisites
* Google Account (for Colab) or a local Jupyter Notebook environment.
* Basic understanding of OCEL (Object-Centric Event Logs).

### Installation & Usage

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
    ```
2.  **Prepare the Environment:**
    * Download the file `OITM_Code.ipynb`.
    * Open it in a suitable editor (Google Colab is recommended for ease of use, or a local Jupyter Notebook).
3.  **Upload Data:**
    * Download the **Sample OCEL datasets** provided in the `Sample Datasets/` folder (e.g., `ContainerLogistics.json`).
    * If using **Google Colab**, upload the datasets to your Google Drive and mount the drive in the notebook.
4.  **Run the Analysis:**
    * Execute the notebook block by block.
    * The script will parse the OCEL, calculate OITM metrics (AIC, CF, Conf), and generate the visualization.

## Contributing

Contributions are welcome! This implementation supports the broader adoption of Object-Centric Process Mining (OCPM). Feel free to fork the repository and submit pull requests to improve the efficiency of the metrics or add new visualization features.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## Citation

If you use this code or model in your research, please cite the original paper:

> **OITM: An Object-Type Interaction and Temporal Model for Object-Centric Process Mining**
> *Anukriti Tripathi, Anshul Singh, Hrithik Roshan, Abhishek Kumar, Ranjana Vyas, and OP Vyas*
> Indian Institute of Information Technology Allahabad, Prayagraj, India

## License

This project is licensed under the **GNU Affero General Public License v3.0**. See the `LICENSE` file for details.