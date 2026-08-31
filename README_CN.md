
## 语言选择
- [English](README.md)
- [中文](README_CN.md)

## 预印本论文
描述MFTCNN-VP模型的预印本论文可以在ChemRxiv上找到：[Multi-Fidelity Thermodynamically Consistent Neural Networks for Vapor Pressure Prediction of Petroleum Hydrocarbons](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15002200/v1)
BiBTeX引用条目：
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

## 简介
在化学研究、工业应用和环境治理中，蒸气压是一个重要的物理性质参数，直接影响着物质的挥发性、沸点和热力学行为。准确预测蒸气压对于设计化工过程、评估环境风险和开发新材料具有重要意义。然而，传统的蒸气压预测方法往往依赖于大量的实验数据和复杂的理论模型，难以适应多样化的化学空间。
为了解决这一问题，我们提出了一种多保真度热力学一致神经网络（MFTCNN-VP），用于预测化合物的蒸气压。该模型结合了多保真度学习和热力学一致性约束，能够在保持高预测精度的同时，确保预测结果符合热力学规律。
我们在一个包含40种新烃类化合物的测试集上评估了MFTCNN-VP的性能，并与现有的蒸气压预测方法进行了比较。结果表明，MFTCNN-VP在测试集上的表现优于传统方法，具有更高的准确性和更好的热力学一致性。

## 使用MFTCNN-VP
1. 克隆仓库
    ```bash
    git clone https://github.com/A-Normal-User/MFTCNN-VP.git
    cd MFTCNN-VP
    ```
2. 安装依赖
    ```bash
    pip3 install -r requirements.txt
    ```
3. 运行测试集上热力学一致性测试代码
    ```bash
    python3 test/Thermodynamic_consistency_test3D.py
    ```
4. 运行测试集上指定物质的蒸气压曲线绘制代码
    ```bash
    jupyter notebook test/draw3D.ipynb
    ```

## 测试集性能指标对比
| Usage             | $R^2$           | RMSE(Pa)          | MAE(Pa)         | AARD(\%)        | Source          |
|---|---|---|---|---|---|
| MFTCNN-VP (3D)         | **0.9953** | 2,897 | 1,086 | **2.72** | |
| MFTCNN-VP (2D)         | 0.9953 | **2,896** | **1,082** | 2.73 | |
| MFTCNN-VP (3D, prior) | 0.9228          | 11,781         | 7,812        | 19.09         | |
| MFTCNN-VP (2D, prior) | 0.9066          | 12,956         | 8,939        | 21.25         | |
| GRAPPA            |0.9558 | 9,959 | 4,919 | 10.83          | [GRAPPA](https://github.com/marco-hoffmann/GRAPPA) |
| mfp-sum Wagner EE | 0.9563 | 9,826 | 6,475 | 14.25          | [chemprop_VP](https://github.com/fatcat0322/chemprop_VP) |


## 文件说明
*   `database`: 包含全部测试集的特征向量，以及测试集的温度标签。
    *   `HC459_testset.csv`: 包含测试集的特征向量和临界点信息，针对MFTCNN-VP (3D)模型。
    *   `HC459_testset2D.csv`: 包含测试集的特征向量和临界点信息，针对MFTCNN-VP (2D)模型。
    *   `testset_exp.xlsx`: 包含测试集实验数据的全部温度标签。
    *   `mean_std.xlsx`: Z-score标准化的均值和标准差，针对MFTCNN-VP (3D)模型。
    *   `mean_std2D.xlsx`: Z-score标准化的均值和标准差，针对MFTCNN-VP (2D)模型。
*   `model`: 包含训练好的模型参数文件。
*   `test`: 包含测试代码和测试结果。
    *   `draw3D.ipynb`: 测试代码，用于绘制测试集上指定物质的蒸气压曲线，针对MFTCNN-VP (3D)模型。
    *   `draw2D.ipynb`: 测试代码，用于绘制测试集上指定物质的蒸气压曲线，针对MFTCNN-VP (2D)模型。
    *   `Thermodynamic_consistency_test3D.py`: 对测试集进行热力学一致性测试的代码，针对MFTCNN-VP (3D)模型。
    *   `Thermodynamic_consistency_test2D.py`: 对测试集进行热力学一致性测试的代码，针对MFTCNN-VP (2D)模型。
    *   `model.py`: 模型结构的代码。