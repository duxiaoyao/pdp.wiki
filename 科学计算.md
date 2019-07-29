不用anaconda：带太多用不到的科学计算包，特别大  
使用miniconda：只有Python和conda，没有预带的包，在用到时使用conda安装  
不使用pyenv管理miniconda版本，可能有兼容问题，无法使用最新的miniconda，主流是直接使用conda  
使用conda管理环境、包和依赖  
参考设置镜像源设置.condarc  
不建议使用pycharm anaconda定制版，推荐使用pycharm CE普通版  
[conda cheat sheet](https://conda.io/projects/conda/en/latest/user-guide/cheatsheet.html)  
```
conda info
conda list
conda config --describe auto_activate_base
conda update conda
conda update --all
conda search --full-name python
conda install python=3.7.3
conda info --envs
conda env list
conda create -h
conda create --name env1 python=3.7 numpy scipy pandas scikit-learn matplotlib
conda run -n env1 pip install TA-Lib
conda create --name env2 --clone env1
conda env remove -n env2
conda list -n env1
conda list -n env1 numpy
conda update --all -n env1
conda run -n env1 which python
conda activate env1
conda update --all
conda update python=3.7.3
conda search/install/update/upgrade/remove/uninstall pandas
conda deactivate 
conda env remove -n env1
```
