# Machine Learning

This repository is a learning and practice collection for Python data analysis, machine learning, mathematics, and deep learning. Most work is organized as Jupyter/Google Colab notebooks, with examples ranging from NumPy and Pandas basics to regression, gradient descent, CNN/RNN models, U-Net segmentation, and Mask R-CNN.

## Repository Structure

```text
Machine-Learning/
|-- Data Analysis Process/
|   |-- Data Accessing and Cleaning/
|   |-- Data Wrangling/
|   `-- EDA/
|-- DL Algorithms/
|   |-- CNN.ipynb
|   |-- RNN.ipynb
|   |-- Mask R CNN/
|   `-- U_NET/
|-- Libraries/
|   |-- Matplotlib/
|   |-- Numpy/
|   |-- Pandas/
|   |-- Plotly/
|   `-- Seaborn/
|-- Mathematics/
|   `-- Statistics/
`-- ML Algorithms/
    |-- Gradient Descent/
    |-- Linear Regression/
    `-- Multiple Regression/
```

## What Is Included

- **Python libraries:** NumPy, Pandas, Matplotlib, Seaborn, Plotly, and Streamlit practice notebooks.
- **Data analysis:** data accessing, data cleaning, data wrangling, web scraping, CSV/JSON/SQL handling, and EDA notebooks.
- **Mathematics:** statistics notebooks used as ML foundations.
- **Machine learning algorithms:** simple linear regression, multiple linear regression, and gradient descent from scratch.
- **Deep learning algorithms:** CNN, RNN, U-Net, and Mask R-CNN notebooks.
- **Dataset:** brain tumor image data for classification and segmentation tasks inside `DL Algorithms/U_NET/DATASET`.

## Dataset Summary

The U-Net dataset folder contains image data for both classification and segmentation.

Classification data:

| Split | Glioma | Meningioma | No Tumor | Pituitary |
|---|---:|---:|---:|---:|
| Training | 1321 | 1339 | 1595 | 1457 |
| Testing | 300 | 306 | 405 | 300 |

Segmentation data:

| Class | Files |
|---|---:|
| Glioma | 1108 |
| Meningioma | 1416 |
| Pituitary tumor | 1860 |

The repository currently contains **49 notebooks**, **1 CSV file**, and more than **11,000 image files** in the U-Net dataset directory.

## Main Notebooks

### ML Algorithms

- `ML Algorithms/Linear Regression/SimpleLR.ipynb`
- `ML Algorithms/Linear Regression/9-april-2026.ipynb`
- `ML Algorithms/Multiple Regression/MLR.ipynb`
- `ML Algorithms/Gradient Descent/gradient_descent_step_by_step.ipynb`
- `ML Algorithms/Gradient Descent/gradient-descent-code-from-scratch.ipynb`
- `ML Algorithms/Gradient Descent/batch-gradient-descent (1).ipynb`

### Deep Learning

- `DL Algorithms/CNN.ipynb`
- `DL Algorithms/RNN.ipynb`
- `DL Algorithms/U_NET/U_NET.ipynb`
- `DL Algorithms/Mask R CNN/Mask_R_CNN.ipynb`

### Data Analysis

- `Data Analysis Process/EDA/eda_on_Titanic.ipynb`
- `Data Analysis Process/Data Wrangling/working-with-csv.ipynb`
- `Data Analysis Process/Data Wrangling/Web scraping demo.ipynb`
- `Data Analysis Process/Data Accessing and Cleaning/Data Accessing and Cleaning.ipynb`

## Setup

Create and activate a Python environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install commonly used packages:

```bash
pip install numpy pandas matplotlib seaborn plotly scikit-learn jupyter notebook streamlit
```

For deep learning notebooks, install the framework used in the notebook environment. Many notebooks are written in Google Colab style, so running the deep learning notebooks in Colab is recommended, especially for GPU support.

Common deep learning packages may include:

```bash
pip install tensorflow keras opencv-python pillow
```

## How To Use

1. Open the repository in VS Code, Jupyter Notebook, JupyterLab, or Google Colab.
2. Start with the `Libraries` folder if you are reviewing Python data tools.
3. Move to `Mathematics` and `ML Algorithms` for model fundamentals.
4. Use `Data Analysis Process` for cleaning, wrangling, and EDA practice.
5. Use `DL Algorithms` for CNN, RNN, U-Net, and Mask R-CNN experiments.

To launch Jupyter locally:

```bash
jupyter notebook
```

## Notes About Large Data

The dataset directory is large. If you plan to push this repository to GitHub, consider one of these options:

- Use `.gitignore` to exclude large datasets.
- Store datasets externally, such as Google Drive, Kaggle, or Hugging Face.
- Use Git LFS for large image files.
- Keep only a small sample dataset in the repository for demonstration.

## Suggested Learning Path

1. `Libraries/Numpy`
2. `Libraries/Pandas`
3. `Libraries/Matplotlib`, `Libraries/Seaborn`, and `Libraries/Plotly`
4. `Mathematics/Statistics`
5. `Data Analysis Process`
6. `ML Algorithms/Linear Regression`
7. `ML Algorithms/Gradient Descent`
8. `DL Algorithms/CNN.ipynb`
9. `DL Algorithms/U_NET/U_NET.ipynb`

## Author

This repository is maintained as a personal machine learning learning workspace.
