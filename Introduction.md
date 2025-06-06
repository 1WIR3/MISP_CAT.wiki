# MISP Correlation Analyzer

A toolkit for analyzing, reporting, and visualizing correlations between Indicators of Compromise (IOCs) from MISP export data.

---

## Features

- Analyze MISP JSON or CSV exports for IOC correlations
- Generate detailed reports and statistics
- Identify clusters and pivot points in threat data
- Visualize correlation networks
- Export high-priority IOCs
- Use via GUI, CLI, or as a Python module

---

## Ways to Use

### 1. Graphical User Interface (GUI)

**How:**  
Run the script with no arguments:
python misp_correlation_analysis.py


**What you can do:**
- Browse and select a MISP export file (`.json` or `.csv`)
- Click "Analyze" to generate a correlation report
- Click "Visualize" to see the correlation network graph

---

### 2. Command-Line Interface (CLI)

**How:**  
Run the script with a MISP export file as an argument:
python misp_correlation_analysis.py misp_export.json
or
python misp_correlation_analysis.py misp_export.csv


**Options:**
- Add `--visualize` or `-v` to display the correlation network graph:

python misp_correlation_analysis.py misp_export.json --visualize


**What happens:**  
The script prints a detailed correlation analysis report to the terminal. If `--visualize` is used, it also shows the network visualization.

---

### 3. As a Python Module

**How:**  
Import and use the classes/functions in your own Python scripts or Jupyter notebooks:

from misp_correlation_analysis import MISPCorrelationAnalyzer, quick_misp_analysis


Load and analyze a MISP export
analyzer = MISPCorrelationAnalyzer() analyzer.load_from_misp_export('misp_export.json') print(analyzer.generate_correlation_report()) analyzer.visualize_correlation_network()


---

### 4. Batch or Automated Analysis

**How:**  
Integrate the script into scheduled jobs or automation pipelines to regularly analyze new MISP exports and generate reports or visualizations.

---

### 5. Exporting High-Priority IOCs

**How:**  
Use the `export_high_priority_iocs` method to get a DataFrame of the most important IOCs for further action (e.g., blocking, sharing):
df = analyzer.export_high_priority_iocs() df.to_csv('high_priority_iocs.csv', index=False)


---

### 6. Threat Intelligence Sharing

**How:**  
Use the generated reports and exported IOCs to share insights with partners, ISACs, or other teams.

---

## Summary Table

| Use Case                | How to Run/Use                                      |
|-------------------------|-----------------------------------------------------|
| GUI                     | `python misp_correlation_analysis.py`               |
| CLI (report)            | `python misp_correlation_analysis.py file.json`     |
| CLI (with visualization)| `python misp_correlation_analysis.py file.json -v`  |
| Python import           | `from misp_correlation_analysis import ...`         |
| Automation/Batch        | Schedule or script CLI/module usage                 |
| IOC Export              | `analyzer.export_high_priority_iocs()`              |

---

## Requirements

- Python 3.7+
- pandas
- networkx
- matplotlib
- seaborn
- numpy
- (Tkinter is included with most Python installations)

Install dependencies with:

pip install -r requirements.txt




---

## Notes

- The script is flexible—use it interactively, in automation, or as a library in your own Python projects.
- For more details, see the code comments and docstrings.




