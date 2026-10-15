# 🛰️ Satellite Data Processing with Hadoop MapReduce

A Python-based MapReduce project for processing and analyzing satellite measurement data, with a focus on distributed processing workflows and ground station analytics.

## 📌 Project Overview

This project explores how satellite measurement data can be processed using the MapReduce programming model. It includes a synthetic data generation script, custom mapper and reducer scripts, a CSV dataset, and a collection of ground station output files.

The project demonstrates the core stages of a data processing pipeline: data generation, transformation, aggregation, and output analysis.

## ✨ Key Features

- 🛰️ **Satellite Data Generation:** Generate synthetic satellite measurement data.
- 🗺️ **Mapper Processing:** Process input records using a custom Python mapper.
- 📊 **Reducer Aggregation:** Aggregate intermediate results using a Python reducer.
- 📁 **CSV Data Handling:** Work with structured satellite measurement data.
- 🌍 **Ground Station Outputs:** Store processed results for ground station analysis.
- 🔄 **MapReduce Workflow:** Explore the mapper–reducer processing model.

## 🛠️ Technologies Used

- **Python** — Data generation and processing
- **MapReduce** — Distributed data processing model
- **CSV** — Structured measurement data storage
- **Hadoop** — Include as the execution platform if the project was run on an actual Hadoop installation

## 📂 Repository Structure

```text
Hadoop_Satelite/
│
├── satellite_data_builder.py
├── satellite_measurements.csv
├── mapper.py
├── reducer.py
├── ground_station_outputs.zip
└── README.md
```

## 📁 File Descriptions

| File | Description |
|---|---|
| `satellite_data_builder.py` | Generates synthetic satellite measurement data |
| `satellite_measurements.csv` | Contains structured satellite measurements |
| `mapper.py` | Processes input records and emits intermediate results |
| `reducer.py` | Aggregates mapper output |
| `ground_station_outputs.zip` | Archive of processed ground station outputs |

## ⚙️ Getting Started

### Prerequisites

- Python 3.x
- A terminal or command-line environment
- Hadoop Streaming and a configured Hadoop environment, if running the workflow on Hadoop

### 1. Clone the repository

```bash
git clone https://github.com/Eman-AliKhan/Hadoop_Satelite.git
cd Hadoop_Satelite
```

### 2. Generate the dataset

```bash
python satellite_data_builder.py
```

Check the script to confirm its output filename and any required arguments.

### 3. Run the MapReduce workflow

The mapper and reducer can be tested locally using standard input and output streams, provided they are implemented for that workflow.

For a basic local test:

```bash
cat satellite_measurements.csv | python mapper.py | sort | python reducer.py
```

**Note:** This command is appropriate only if your mapper and reducer use a compatible text-based key-value format. The exact commands may need adjustment to match your implementation.

### 4. Inspect the results

Extract `ground_station_outputs.zip` and review the generated files to understand the output format and aggregated measurements.

## 🔄 Processing Pipeline

```text
Synthetic Data Generation
          ↓
Satellite Measurements CSV
          ↓
       Mapper
          ↓
   Intermediate Records
          ↓
        Sort
          ↓
       Reducer
          ↓
Ground Station Analysis Outputs
```

## 🎯 Learning Objectives

- Understand the MapReduce programming model.
- Process structured data using Python.
- Implement mapper and reducer functions.
- Explore data transformation and aggregation.
- Develop a basic satellite-data processing pipeline.
- Understand how batch processing can support ground station analytics.

## 🔮 Future Improvements

- Execute the workflow on a real Hadoop cluster.
- Add data validation and error handling.
- Generate visualizations of satellite measurements.
- Add summary statistics and anomaly detection.
- Document sample input and output records.
- Compare local execution with distributed execution.

## 👩‍💻 Developer

**Eman Ali Khan**

GitHub: [@Eman-AliKhan](https://github.com/Eman-AliKhan)

---

*A data engineering project exploring Python-based MapReduce processing for satellite measurement analytics.*
