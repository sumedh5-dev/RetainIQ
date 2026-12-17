# RetainIQ — Customer Churn Prediction System

## Project Overview

RetainIQ is a Machine Learning project focused on predicting customer churn and understanding the factors that influence customer retention.

Driven by curiosity about Machine Learning and Data Science, this project explores how customer data can be transformed into meaningful insights and predictive solutions for real-world business problems.

The project combines Machine Learning, Data Analysis and Software Development while emphasizing clean code, reproducibility and structured development practices.

## Problem Statement

Customer churn occurs when customers discontinue their relationship with a business. Identifying customers who are likely to leave can help businesses develop proactive retention strategies.

RetainIQ aims to analyze customer information, identify patterns associated with churn and develop a predictive Machine Learning system to identify customers at risk of leaving.

## Project Objectives

- Understand customer churn and its business significance.
- Perform data cleaning and exploratory data analysis.
- Identify relevant features associated with customer churn.
- Build and compare Machine Learning classification models.
- Evaluate model performance using appropriate evaluation metrics.
- Develop a user-friendly customer churn prediction interface.
- Maintain a reproducible and well-documented codebase.
- Apply Software Development best practices throughout the Machine Learning workflow.

## Technology Stack

| Technology       | Purpose                                     |
| ---------------- | ------------------------------------------- |
| Python           | Core programming language                   |
| NumPy            | Numerical computation                       |
| Pandas           | Data manipulation and analysis              |
| Matplotlib       | Data visualization                          |
| Seaborn          | Statistical data visualization              |
| Scikit-learn     | Machine Learning model development          |
| Joblib           | Model serialization                         |
| Streamlit        | Prediction application development          |
| Jupyter Notebook | Interactive development and experimentation |
| VS Code          | Development environment                     |
| Git and GitHub   | Version control and repository management   |

## Project Structure

```text
RetainIQ/
├── notebooks/
│   ├── 00_environment_check.ipynb
│   └── 01_python_revision.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

The local `.venv/` directory is intentionally excluded from version control.

The project structure will evolve as dataset acquisition, data preprocessing, model development and application development progress.

## Development Setup

The project environment has been configured locally on Windows using Python, VS Code and Git Bash.

### 1. Clone the repository

```bash
git clone https://github.com/sumedh5-dev/RetainIQ.git
cd RetainIQ
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

Windows (Git Bash):

```bash
source .venv/Scripts/activate
```

Linux or macOS:

```bash
source .venv/bin/activate
```

### 4. Install project dependencies

```bash
python -m pip install -r requirements.txt
```

The requirements file records the locally installed package versions. Compatibility with other operating systems and Python versions has not yet been independently verified.

### 5. Verify the environment

```bash
python -m pip check
```

Open the project in VS Code, select the project's virtual environment as the notebook kernel, and run `notebooks/00_environment_check.ipynb`.

## Learning Notebooks

### 00_environment_check.ipynb

Contains environment verification examples covering:

- Python interpreter verification
- Library imports and version checks
- Numerical operations
- Pandas DataFrame creation
- Basic data visualization

### 01_python_revision.ipynb

Contains selected Python revision and practice examples covering:

- Variables and data types
- Type conversion and arithmetic operators
- Lists and list slicing
- Tuples and dictionaries
- Conditional statements
- Reusable functions
- Lambda expressions and sorting
- Pandas DataFrame fundamentals

The learning notebooks use synthetic customer data for educational and experimental purposes.

## Project Roadmap

### Phase 1 — Development Setup and Python Foundations

- [x] Development environment verification
- [x] Local project directory creation
- [x] VS Code and terminal configuration
- [x] Git repository initialization
- [x] README and .gitignore configuration
- [x] Initial Git commit
- [x] GitHub repository setup
- [x] Python virtual environment configuration
- [x] Python library installation and dependency documentation
- [x] Jupyter Notebook setup
- [x] Python revision and selected practice exercises
- [x] Final repository verification

### Upcoming Development Phases

- [ ] Dataset acquisition and understanding
- [ ] Exploratory data analysis
- [ ] Data preprocessing and feature engineering
- [ ] Machine Learning model development
- [ ] Model comparison and evaluation
- [ ] Model optimization and improvement
- [ ] Model serialization
- [ ] Interactive prediction application development
- [ ] Application testing and validation
- [ ] Final technical documentation

## Current Status

**Phase 1 — Development Setup and Python Foundations: Completed**

The development environment, dependencies, learning notebooks and version control infrastructure are ready for subsequent project development.

Dataset acquisition, customer churn model training, model evaluation and prediction application development have not yet started.

RetainIQ is under active development, with a focus on continuous learning, experimentation and practical problem-solving.
