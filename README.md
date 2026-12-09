## Language
- [English](README.md)
- [中文](README_CN.md)

## Preprint
The preprint describing the MFTCNN-VP model is available on ChemRxiv: [Multi-Fidelity Thermodynamically Consistent Neural Networks for Vapor Pressure Prediction of Petroleum Hydrocarbons](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15002200/v1)

BibTeX citation:
```bibtex
@article{Li2026MFTCNNVP,
    author = {Xurui Li  and Zhiguo Gan  and Jiaming Zhang  and Hongxi Zeng  and Zheng Liu  and Diannan Lu },
    title = {Multi-Fidelity Thermodynamically Consistent Neural Networks for Vapor Pressure Prediction of Petroleum Hydrocarbons},
    journal = {ChemRxiv},
    volume = {2026},
    number = {0420},
    pages = {},
    year = {2026},
    doi = {10.26434/chemrxiv.15002200/v1},
    URL = {https://chemrxiv.org/doi/abs/10.26434/chemrxiv.15002200/v1},
    eprint = {https://chemrxiv.org/doi/pdf/10.26434/chemrxiv.15002200/v1}
}
```

## Introduction
Vapor pressure is an important physical property in chemical research, industrial applications, and environmental management. It directly affects the volatility, boiling point, and thermodynamic behavior of a substance. Accurate vapor pressure prediction is important for designing chemical processes, assessing environmental risks, and developing new materials. However, traditional vapor pressure prediction methods often rely on large amounts of experimental data and complex theoretical models, making them difficult to apply across diverse chemical spaces.

To address this problem, we propose a multi-fidelity thermodynamically consistent neural network (MFTCNN-VP) for predicting the vapor pressure of compounds. This model combines multi-fidelity learning with thermodynamic consistency constraints, achieving high predictive accuracy while ensuring that the predictions follow thermodynamic principles.

We evaluate the performance of MFTCNN-VP on a test set containing 40 new hydrocarbon compounds and compare it with existing vapor pressure prediction methods. The results show that MFTCNN-VP outperforms traditional methods on the test set, providing higher accuracy and better thermodynamic consistency.

## Using MFTCNN-VP
1. Clone the repository
    ```bash
    git clone https://github.com/A-Normal-User/MFTCNN-VP.git
    cd MFTCNN-VP
    ```
2. Install the dependencies
    ```bash
    pip3 install -r requirements.txt
    ```
3. Run the thermodynamic consistency test on the test set
    ```bash
    python3 test/Thermodynamic_consistency_test3D.py
    ```
4. Run the code to plot the vapor pressure curve of a selected compound in the test set
    ```bash
    jupyter notebook test/draw3D.ipynb
    ```

## File Description
*   `database`: Contains the feature vectors of the complete test set and the temperature labels of the test set.
    *   `HC459_testset.csv`: Contains the feature vectors and critical-point information of the test set for the MFTCNN-VP (3D) model.
    *   `HC459_testset2D.csv`: Contains the feature vectors and critical-point information of the test set for the MFTCNN-VP (2D) model.
    *   `testset_exp.xlsx`: Contains all temperature labels for the experimental data in the test set.
    *   `mean_std.xlsx`: Contains the means and standard deviations used for Z-score normalization for the MFTCNN-VP (3D) model.
    *   `mean_std2D.xlsx`: Contains the means and standard deviations used for Z-score normalization for the MFTCNN-VP (2D) model.
*   `model`: Contains the trained model parameter files.
    *   `model_fold.zip`: Contains the parameter files for a total of 100 models from 10-fold cross-validation. For example, `model_fold0_1.pt` is the parameter file for the 2rd model of the 0th cross-validation fold, and so on.
*   `test`: Contains the test code and test results.
    *   `draw3D.ipynb`: Test code for plotting the vapor pressure curve of a selected compound in the test set using the MFTCNN-VP (3D) model.
    *   `draw2D.ipynb`: Test code for plotting the vapor pressure curve of a selected compound in the test set using the MFTCNN-VP (2D) model.
    *   `Thermodynamic_consistency_test3D.py`: Code for testing thermodynamic consistency on the test set using the MFTCNN-VP (3D) model.
    *   `Thermodynamic_consistency_test2D.py`: Code for testing thermodynamic consistency on the test set using the MFTCNN-VP (2D) model.
    *   `model.py`: Code defining the model architecture.