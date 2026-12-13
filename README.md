# AI Research Foundations

Week 1 的 PyTorch 学习目录。第一天打开 `week01/01_tensor.ipynb`，从张量运算开始。

## 启动

在 **Anaconda Prompt** 运行以下命令。Jupyter 打开后，内核选择 **Python (AI Research Foundations)**。

```bat
cd /d "D:\EngineeringFiles\AI-Research-Foundations"
conda activate .\.conda
jupyter notebook "week01\01_tensor.ipynb"
```

## 重建环境

在项目根目录的 Anaconda Prompt 中运行。

```bat
conda create --prefix .\.conda python=3.12 pip
conda activate .\.conda
python -m pip install numpy pandas matplotlib jupyter
python -m pip install torch==2.14.1 torchvision==0.29.1 --index-url https://download.pytorch.org/whl/cu126
python -m ipykernel install --sys-prefix --name ai-research-foundations --display-name "Python (AI Research Foundations)"
```

[Day 1 学习计划](https://chatgpt.com/s/t_6b1e0ea2d7688191b23178382edf8846) · [PyTorch 官方安装命令](https://pytorch.org/get-started/previous-versions/#v2141)


如果 PyTorch 软件源下载卡住，可以直接从官方站点下载 [torch](https://download.pytorch.org/whl/cu126/torch-2.14.1%2Bcu126-cp312-cp312-win_amd64.whl) 和 [torchvision](https://download.pytorch.org/whl/cu126/torchvision-0.29.1%2Bcu126-cp312-cp312-win_amd64.whl) 的 Windows 安装包。激活环境后，在下载目录运行。

```bat
python -m pip install torch-2.14.1+cu126-cp312-cp312-win_amd64.whl torchvision-0.29.1+cu126-cp312-cp312-win_amd64.whl
```
