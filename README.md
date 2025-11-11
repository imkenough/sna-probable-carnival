# Social Network Analysis - Community Detection Experimentsupdat

## Enhancing Community Detection in Social Networks: Addressing Scalability and Interpretability Challenges in Deep Learning Approaches

This project contains experiments with community detection algorithms on social networks. The main logic is within the Jupyter Notebook `community_detection_experiments.ipynb`.

## Getting Started

### Prerequisites

This project is intended to be run in a Google Colab environment. The project is configured to run on a CPU, and using Colab helps manage all the necessary dependencies smoothly. While it can be run locally, it has been tested and confirmed to work in a Colab environment.

### Running the Notebook

1.  Go to [Google Colab](https://colab.research.google.com/).
2.  Click on `File -> Upload notebook`.
3.  Upload the `community_detection_experiments.ipynb` file.
4.  Run the cells in the notebook sequentially.

## Project Structure

- **`community_detection_experiments.ipynb`**: The main Jupyter Notebook that implements the experimental pipeline. It loads datasets (like Reddit, DBLP, or a simulated graph), trains the proposed models (GAT/GraphSAGE) and baselines (Node2Vec, DGI), performs community detection, and evaluates the results using metrics like Modularity, NMI, and Conductance. It also runs ablation studies and generates visualizations.
- **`data/`**: This directory is intended to store any input data used for the experiments.
- **`outputs/`**: This directory stores the results of the community detection experiments.
  - **`main_results.csv`**: Contains the primary experimental results, comparing the proposed model against baselines.
  - **`ablation_results.csv`**: Stores results from the ablation study, where model components are removed to test their impact.
  - **`plots/`**: Contains visualizations of the results, such as bar charts comparing model performance (e.g., `modularity_by_model.png`) and attention heatmaps (`attention_heatmap.png`) for interpretability.
- **`Enhancing Community Detection in Social Networks.pdf`**: Research paper written based on the experiment findings.
