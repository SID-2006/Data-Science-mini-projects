# Data Science Mini Projects

A collection of hands-on data analysis and machine learning projects. Each project lives in its own folder and includes a Jupyter notebook plus the data and supporting assets it needs.

## Projects

| Project | What it explores |
| --- | --- |
| [Analyzing Car Reviews with LLMs](<Analyzing Car Reviews with LLMs/workspace/notebook.ipynb>) | Use Hugging Face models to classify car-review sentiment, answer questions, summarize reviews, and translate text. |
| [Analyzing Crime in Los Angeles](<Analyzing Crime in Los Angeles/workspace/notebook.ipynb>) | Explore reported crime data to investigate patterns in incidents across Los Angeles. |
| [Clustering Antarctic Penguin Species](<Clustering Antarctic Penguin Species/workspace/notebook.ipynb>) | Prepare penguin measurements and use K-means clustering to explore natural groupings. |
| [Customer Analytics — Preparing Data for Modeling](<Customer Analytics-Preparing Data for Modeling/workspace/notebook.ipynb>) | Prepare customer data for downstream modeling, with a focus on efficient, analysis-ready data. |
| [Detecting Cybersecurity Threats using Deep Learning](<Detecting Cybersecurity Threats using Deep Learning/notebook.ipynb>) | Use PyTorch deep learning to classify suspicious events in the BETH cybersecurity dataset. |
| [Developing Multi-Input Models For OCR](<Developing Multi-Input Models For OCR/workspace/notebook.ipynb>) | Build a PyTorch multi-input OCR model that combines scanned document images with insurance type information. |
| [Exploring Airbnb Market Trends](<Exploring Airbnb Market Trends/workspace/notebook.ipynb>) | Explore New York City Airbnb listings, prices, room types, and review activity. |
| [Exploring NYC Public School Test Result Scores](<Exploring NYC Public School Test Result Scores/workspace/notebook.ipynb>) | Analyze SAT score data for New York City public high schools. |
| [Hypothesis Testing with Men's and Women's Soccer Matches](<Hypothesis Testing with Men's and Women's Soccer Matches/workspace/notebook.ipynb>) | Use statistical hypothesis testing to compare goal-scoring patterns in international soccer. |
| [Investigating Netflix Movies](<Investigating Netflix Movies/workspace/notebook.ipynb>) | Explore a Netflix movie dataset and examine trends in its catalog. |
| [Modeling Car Insurance Claim Outcomes](<Modeling Car Insurance Claim Outcomes/workspace/notebook.ipynb>) | Build a predictive model to estimate car insurance claim outcomes. |
| [Predicting Movie Rental Durations](<Predicting Movie Rental Durations/workspace/notebook.ipynb>) | Engineer rental and movie features, then compare regression models to predict DVD rental duration. |
| [Predictive Modeling for Agriculture](<Predictive Modeling for Agriculture/workspace/notebook.ipynb>) | Use soil measurements to predict suitable crops. |
| [Visualizing the History of Nobel Prize Winners](<Visualizing the History of Nobel Prize Winners/workspace/notebook.ipynb>) | Explore Nobel Prize records and visualize patterns across years and categories. |

## Getting started

### Requirements

The notebooks use Python and Jupyter, along with common data-science libraries. Install the dependencies with:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn pingouin statsmodels openpyxl torch torchmetrics torchvision pillow transformers evaluate
```

Some libraries are only needed for particular projects. If a notebook reports a missing package, install that package in the same Python environment used to run Jupyter.

### Run a project

Open a project's `workspace` folder in Jupyter and run its notebook from top to bottom. For example:

```bash
cd "Analyzing Crime in Los Angeles/workspace"
jupyter lab notebook.ipynb
```

Running from the project workspace ensures relative paths to its datasets and images resolve correctly. Most projects follow this layout; the Airbnb and Nobel Prize projects also keep some data in a `data` subfolder, while the cybersecurity project keeps its notebook and assets directly in the project folder. The OCR project also uses a dataset, utility module, and notebook inside its workspace.

## Repository structure

```text
# Most projects
<project>/
└── workspace/
    ├── notebook.ipynb
    ├── data files (CSV, TSV, or XLSX)
    └── supporting images

# Cybersecurity project
<project>/
├── notebook.ipynb
├── data files (CSV)
└── supporting images and documentation
```

Each project is independent, so you can explore or run one without needing to work through the others.
