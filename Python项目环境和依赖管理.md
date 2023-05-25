三种方式分别适应不同的场景：
1. [极简场景：Python自带的 pip + venv](#极简场景python自带的-pip--venv)  适合不用开发维护代码库的非开发环境
1. [通用场景：pipx + poetry + pyenv](#通用场景pipx--poetry--pyenv)  适合开发环境，管理和更新依赖，为其他场景输出 requirements.txt 
1. [容器场景：Docker + 容器的系统Python](#容器场景docker--容器的系统python)  适合部署环境
1. [科学场景: conda](#科学场景-conda)

Notes:  
- pipx: install and run Python Applications in Isolated Environments **务必使用system python安装**
- poetry: manage virtual environments, dependency, packaging and publishing **推荐使用pipx安装**
- pyenv: manage python versions
- venv: manage virtual environments


# 极简场景：Python自带的 pip + venv

**要点**  
1. [设置pip镜像源](设置镜像源#pip)  
1. 安装包时，不要安装到系统python环境，安装到项目虚拟环境 或者 用户个人环境(per-user installation，pip命令加上 --user)
1. venv
   - python -m venv -h
   - Update the Core Dependencies: python -m venv env --upgrade-deps (automatically poll PyPI for the newest versions of pip and setuptools and install them if the local wheel isn’t up-to-date)
   - Change the Command Prompt: python -m venv env --prompt="dev-env"
   - Overwrite Existing Environments: python -m venv env --clear (discarded the existing virtual environment with the same name and created a new default virtual environment without the previously installed packages)
   - Create Multiple Virtual Environments at Once: python -m venv env /home/name/virtualenvs/venv-copy
1. pip
   - python -m pip -h
   - -U or --upgrade: upgrade an already installed packages
   - freeze dependencies: pip freeze
   - -r: pip install -r requirements.txt (install all dependencies in a Requirements File)
   - --user: install packages that are isolated to the current user
   - --index-url: install from an alternate index
   - --extra-index-url: search an additional index during install
   - -e or --editable: install packages from source in development mode, meaning that changes to the source directory will immediately affect the installed package without needing to re-install
   - --pre: install pre-releases (find pre-release and development versions, in addition to stable versions. By default, pip only finds stable versions.)
   - install from source: pip install <path> or pip install -e <path> 
   - install from local archives: pip install ./downloads/requests-2.18.4.tar.gz
   - install from a local directory containing archives (and don’t check PyPI): pip install --no-index --find-links=/local/dir/ requests

**Linux/Unix/MacOS**
```
python -V
which python
python -m pip -V
python -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install httpx[http2]
pip list
pip freeze > requirements.txt
deactivate
rm -rf venv

venv1\bin\python -m pip freeze > requirements.txt
venv2\bin\python -m pip install -r requirements.txt
```

**Windows PowerShell**
```
python -V
where.exe python
$ENV:PATH
python -m venv venv
venv\Scripts\activate
# 如果出错：“venv\Scripts\activate : 无法加载文件 Y:\ifmsd\venv\Scripts\Activate.ps1，因为在此系统上禁止运行脚本。”
# 打开PowerShell 然后输入 get-executionpolicy ，在计算机上启动 Windows PowerShell 时，执行策略很可能是 Restricted（默认设置）
# 以管理员身份打开PowerShell 输入 set-executionpolicy remotesigned 选择 Y 然后电脑上就可以执行自己编写的脚本文件
python -m pip -V
python -m pip install --upgrade pip
python -m pip -V
pip install httpx[http2]
pip list
pip freeze > requirements.txt
deactivate
rm -rf venv

venv1\Scripts\python -m pip freeze > requirements.txt
venv2\Scripts\python -m pip install -r requirements.txt
```

# 通用场景：pipx + poetry + pyenv
pipx: execute binaries from Python packages in isolated environments **务必使用system python安装**  
poetry: manage virtual environments and package dependencies **推荐使用pipx安装**    
pyenv: manage python versions  

Ref: [Python Best Practices for a New Project in 2021](https://mitelman.engineering/blog/automating-python-best-practices-for-a-new-project/)  

**Install pipx & pyenv & poetry**
```
cd ~
sudo apt update & sudo apt upgrade

# install pipx

sudo apt install python3.8-venv

# 如果有问题，使用 /usr/bin/pip 或者 /usr/bin/python3 -m pip
pip config set global.require-virtualenv true  
pip config set global.index-url https://mirrors.aliyun.com/pypi/simple  
pip config set install.trusted-host mirrors.aliyun.com  

pip config set global.require-virtualenv false  

pip install --upgrade pip

pip install --user pipx
# add pipx path to $PATH in .bashrc
.local/bin/pipx ensurepath  
source .bashrc

pip config set global.require-virtualenv true  

# poetry

pipx install poetry
# enable tab completion
poetry completions bash >> ~/.bash_completion

install poetry plugin for pycharm/vscode

pipx upgrade poetry

# config poetry
poetry config --list
# 运行poetry shell命令或者poetry install命令，poetry会为项目创建一个虚拟环境（poetry shell命令会直接激活创建的虚拟环境）
poetry config virtualenvs.path  # 命令查看虚拟环境的位置
poetry config virtualenvs.path --unset
poetry config virtualenvs.prefer-active-python true
# 默认情况下，venv是在主目录中创建的，但是如果可以直接在项目下创建venv会很好
poetry config virtualenvs.in-project true


poetry init  # Initialising a pre-existing project, 在项目的根目录执行
poetry new poetry-demo # create our new project

poetry env info
poetry env info --path  # get the path to your virtual environment
poetry env list --full-path
poetry env remove project-edtXRBsn-py3.7

# 是否需要？？poetry没有使用pip的镜像源配置，需要在pyproject.toml 文件中添加
[[tool.poetry.source]]
name = "aliyun"
url = "https://mirrors.aliyun.com/pypi/simple"
default = true

poetry add fastapi uvicorn[standard]
poetry add -D pytest

poetry run pytest
poetry shell
pytest
exit

poetry update

poetry show --tree
poetry show --latest

poetry version prerelease
poetry version patch

poetry build  # 完成项目的构建过程，会在dist目录下生成.tar.gz和.whl两种格式的包（都可以直接通过pip install安装）
poetry publish [--build]  # 将上一步构建好的包发布到pypi, 过程中需要填写 pypi 的账户名和密码, 或者通过poetry config pypi-token.pypi <token>设置pypi token

poetry install
poetry install --no-dev
poetry install -n

# install pyenv

sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
curl https://pyenv.run | bash
# Put these lines into ~/.profile before the part that sources ~/.bashrc
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
# Add pyenv into your shell by running the output of pyenv init - to enable autocompletion and all subcommands
echo 'eval "$(pyenv init -)"' >> ~/.bashrc

# pyenv install 3.7.3
# fix the slow speed issue: download python to .pyenv/cache then install
mkdir .pyenv/cache
cd .pyenv/cache
wget -c https://www.python.org/ftp/python/3.7.3/Python-3.7.3.tar.xz
pyenv global 3.7.3
```

**pyenv usage**
```
pyenv --version
# upgrade pyenv
pyenv update
pyenv versions
pyenv version
pyenv install -l
pyenv install 3.7.3
pyenv install 2.7.16
pyenv install miniconda3-4.3.30
# set the latest python version as global right after installing pyenv
pyenv global 3.7.3
pyenv local 2.7.16
pyenv uninstall 3.7.2
```

**pipx Usage**
```
pipx --version
# upgrade pipx
/usr/bin/pip install --user pipx --upgrade
pipx -h
pipx list
pipx install awscli
pipx run cookiecutter
pipx install cookiecutter
pipx uninstall cookiecutter
pipx upgrade-all

# 不需要改，使用系统python
# upgrade python version for pipx and managed packages (for example from 3.7.2 to 3.7.3)
# change python version to run the script
vi ~/.local/bin/pipx
# reinstall all packages using a different version of Python
pipx reinstall-all
```


## Upgrade python  
```
cd

pyenv --version
pyenv update
pyenv --version
pyenv versions
pyenv install 3.7.4
pyenv global 3.7.4

pip install --upgrade pip

pipx --version
# upgrade python version for pipx and managed packages (for example from 3.7.2 to 3.7.3)
# change python version to run the script
vi ~/.local/bin/pipx
# upgrade pipx
pip install --user pipx --upgrade
# reinstall all packages using a different version of Python
pipx reinstall-all
pipx --version

poetry -V
pipx upgrade poetry
```

## project setup  
**dev env.**  
```
# initial setup
cd ~/projects
mkdir emrobot
cd emrobot
git init
#add .gitignore
pipenv install [packages]
git add .
git commit -m '<msg>'
# create project emrobot on github
git remote add origin git@github.com:duxiaoyao/emrobot.git
git push -u origin master
# local development
pipenv install
pipenv update
pipenv lock
git status
# commit and push if having changes
```

**production**  
```
# initial setup
cd ~
mkdir projects
cd projects
git clone git@github.com:duxiaoyao/emrobot.git
# Deploy updates
cd ~/projects/emrobot
git pull
pipenv install --deploy
```


# 容器场景：Docker + 容器的系统Python
比如基于容器的部署环境和开发环境  
没有隔离和隔离的需求，在升级Python版本、环境和依赖时，更新镜像  
推荐使用 slim package such as python:3.11.2-slim  


# 科学场景: conda
**不再推荐基于conda管理环境和依赖**：鉴于科学计算Python的快速发展，直接使用pip安装numpy等科学计算领域的包已不再是问题  

## Better practice  
**2021-05-12: 推荐使用pyenv + pipx + poetry，不再推荐conda**  
不用anaconda：带太多用不到的科学计算包，特别大  
使用miniconda：只有Python和conda，没有预带的包，在用到时使用conda安装  
不使用pyenv管理miniconda版本，可能有兼容问题，无法使用最新的miniconda，主流是直接使用conda  
使用conda管理环境、包和依赖  
参考设置镜像源设置.condarc  
不建议使用pycharm anaconda定制版，推荐使用pycharm CE普通版  

## poetry
```
poetry new jl
cd jl
#!!! use aliyun pypi
poetry add pandas numexpr bottleneck pyarrow openpyxl numba cython scipy scikit-learn tabulate[widechars] matplotlib mplfinance seaborn plotly kaleido jupyterlab xeus-python ipympl statsmodels
poetry add typer[all] rich[jupyter] pydantic line_profiler pandas-profiling 
poetry add ta-lib gm quantstats 
```

## 常用工具
Helpers: conda/miniconda, ipython, jupyterlab  
Analytics: Numpy, Scipy, Pandas  
Visualization: Matplotlib + ipympl(support Matplotlib in jupyterlab) + mplfinance + Seaborn, Plotly + Dash, tabulate[widechars]  
Machine learning: Scikit-learn, PyTorch, PyCaret, jieba, NLTK, spaCy  
Optimization: Numba, Cython / Pybind11 / Boost.Python, CuPy, NVIDIA CUDA / AMD ROC / Intel® Distribution for Python  
Multiprocessing and parallization: Ray / Dask, modin  
Data store: feather V2+, parquet, CSV, Excel, pickle  
Optional Packages/Tools: pandas-profiling, cufflinks(interactive pandas plots)    

## Install miniconda
1. download [Miniconda with Python 3.7](https://docs.conda.io/en/latest/miniconda.html)    
2. install:  
```
cd
bash Miniconda3-latest-Linux-x86_64.sh # input yes for miniconda initialization

pip config set global.index-url https://mirrors.aliyun.com/pypi/simple  
pip config set install.trusted-host mirrors.aliyun.com  

conda config --set auto_activate_base no
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
conda config --set ssl_verify yes
conda config --set show_channel_urls yes
source ~/.bashrc
```
3. update: 
```
conda info
conda update -n base conda
conda update --all
```
4. prepare quant
```
conda install numpy scipy pandas numexpr bottleneck numba cython openpyxl scikit-learn statsmodels tabulate[widechars] matplotlib mplfinance seaborn plotly dash kaleido ipython xeus-python jupyterlab ipympl  
conda install ray # or conda install dask distributed fastparquet 
conda install typer[all] rich[jupyter] pydantic line_profiler pandas-profiling cufflinks
```
6. prepare quant
```
conda create --clone base -n quant
conda env list
# install ta-lib (install on windows, check: https://blog.quantinsti.com/install-ta-lib-python/#windows)
cd ~/Downloads
wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz  # check on: https://ta-lib.org/hdr_dw.html
tar xzvf ta-lib-0.4.0-src.tar.gz
cd ta-lib
./configure --prefix=/usr
make
sudo make install
# install ta-lib python wrapper
cd
conda activate quant
pip install ta-lib
conda deactivate
```
7. prepare gm
```
conda create --clone quant -n gm
conda activate gm
pip install gm
pip install tushare --upgrade
conda deactivate
```

[Uninstall Miniconda](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html#uninstalling-anaconda-or-miniconda)  

## Conda usage
[conda cheat sheet](https://conda.io/projects/conda/en/latest/user-guide/cheatsheet.html)  
```
conda info
conda list
conda config --describe auto_activate_base
conda update --all
conda search --full-name python
conda install python=3.7.3
conda info --envs
conda env list
conda create -h
conda create -n env1 python=3.7 numpy scipy pandas scikit-learn matplotlib
conda run -n env1 pip install TA-Lib
conda create --clone env1 -n env2
conda env remove -n env2
conda list -n env1
conda list -n env1 numpy
conda update --all -n env1
conda run -n env1 which python
conda activate env1
conda update -n base conda
conda update --all
conda update python=3.7.3
conda search/install/update/upgrade/remove/uninstall pandas
conda deactivate 
conda env remove -n env1
```
