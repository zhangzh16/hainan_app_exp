# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 环境

- Conda 环境名：`hainanhangkong`，Python 3.12.13
- 激活：`conda activate hainanhangkong`
- 运行脚本：`conda run -n hainanhangkong python <script.py>`（当前 conda 版本不支持多行 `-c`，多行脚本需写 `.py` 文件执行）

## 包管理

- pip（清华镜像，首选，速度快）：
  ```
  conda run -n hainanhangkong pip install -i https://pypi.tuna.tsinghua.edu.cn/simple <package>
  ```
- conda（清华镜像，备选，依赖求解慢）：
  ```
  conda install -n hainanhangkong -c https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/ -c https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/ --override-channels <package>
  ```
- 新依赖安装后同步更新 `requirements.txt`

## 核心库

numpy, scipy, scikit-learn, pandas, matplotlib, seaborn, statsmodels, jupyter/jupyterlab。未安装深度学习框架（torch、tensorflow）。

## 项目结构

```
src/        — Python 源码
notebooks/  — Jupyter notebooks
data/       — 数据文件（大文件 gitignore：data/raw/、data/processed/、*.parquet、*.h5、*.hdf5）
tests/      — 测试代码
```

## Git

- 远程仓库：`https://github.com/zhangzh16/hainan_app_exp`
- `gh` CLI：`/c/Program Files/GitHub CLI/gh.exe`（部分 shell 不在 PATH 中）
- 修改代码后同步到 GitHub：
  ```
  git add -A && git commit -m "<改动描述>" && git push
  ```
