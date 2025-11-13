**🧪 Computational Workflow Automation: Simulation Input Generator**

This project showcases expertise in Computational Workflow Automation, a critical skill for accelerating research in fields like Chemical Engineering and Materials Science.

The tool uses Python to bridge the gap between raw experimental data and the highly structured format required by scientific simulation software (e.g., Density Functional Theory (DFT) or Molecular Dynamics (MD)).

**🎯 Alignment with Research (P16)**

This project demonstrates the ability to solve a major research bottleneck: data preprocessing.

Data Translation: Converts messy CSV data into precise, formatted .inp or .yaml files required by simulation clusters (HPC/supercomputers).

Workflow Efficiency: Eliminates manual data entry, ensuring reproducibility and accelerating the time researchers spend preparing complex simulation jobs.

**📁 Project Structure**

sim-input-generator/
├── main.py                # Core Python script for data processing and file generation.
├── requirements.txt       
├── data/
│   └── raw_experiment.csv # Simulated raw input data (experiment logs).
└── output/
    └── NiFe2O4_job.inp    # Generated simulation job file (example output).


**🛠️ How to Run**

1. Setup

Clone the Repository and navigate into the sim-input-generator folder.

Install Dependencies:

pip install -r requirements.txt


2. Execution

Ensure the data/raw_experiment.csv file exists in the data/ folder, then run:

python main.py


**Output**

The script will print the generation path and create a structured file (e.g., NiFe2O4_job.inp) in the output/ folder, ready for submission to a high-performance computing cluster.
