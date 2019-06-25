## pyenv & pipx & pipenv
pyenv: manage python versions  
pipx: execute binaries from Python packages in isolated environments  
pipenv: manage virtual environments and package dependencies    

**Install pyenv & pipx & pipenv**
```
cd ~
sudo apt update
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
curl https://pyenv.run | bash
# add pip environment variables in .bashrc
> # set pip environment variables
> export PIP_INDEX_URL=https://mirrors.aliyun.com/pypi/simple
source .bashrc

pyenv install 3.7.3
pyenv global 3.7.3

pip install --upgrade pip
pip install --user pipx
# add pipx path to $PATH in .bashrc
.local/bin/pipx ensurepath  
source .bashrc

pipx install pipenv
# add pipenv environment variables in .bashrc
> # set pipenv environment variables
> #export PIPENV_VENV_IN_PROJECT=1
> export PIPENV_PYPI_MIRROR=https://mirrors.aliyun.com/pypi/simple
> # enable shell completion
> eval "$(pipenv --completion)"
source .bashrc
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
pip install --user pipx --upgrade
pipx -h
pipx list
pipx run cookiecutter
pipx install cookiecutter
pipx uninstall cookiecutter
pipx upgrade-all

# upgrade python version for pipx and managed packages (for example from 3.7.2 to 3.7.3)
# change python version to run the script
vi ~/.local/bin/pipx
# reinstall all packages using a different version of Python
pipx reinstall-all python
```

**pipenv Usage**
```
# use pipx to install pipenv. pipenv is meant to be a global binary and pipx makes updating it very easy.
pipx install pipenv
# use pipx upgrade pipenv
pipenv --version
pipx upgrade pipenv
pipenv --version

# install an environment with a predefined Pipfile. By default it will install development and production packages
pipenv install
# install an environment with a predefined Pipfile with production settings
pipenv install --deploy
# gegenerate the Pipfile.lock
pipenv lock

pipenv shell
pipenv run
# upgrade all packages and lock
pipenv update
pipenv install requests
pipenv uninstall requests

pipenv --help
pipenv --venv
# remove the virtualenv before deleting the project from the disk 
# warning: otherwise need manually create the virtualenv under ~/.local/share/virtualenvs/
pipenv --rm

# integrate pipenv with pyenv so if you want to install an environment with a version of Python that isn't on your system, pyenv will automatically install it and use it for that environment. 
pipenv --python 3.7.3

# install a pipenv with miniconda3 (conda Python or data science)
pyenv install miniconda3-4.3.30
pyenv local miniconda3-4.3.30
pipenv install

# upgrade python version for a project (for example from 3.7.2 to 3.7.3)
cd <project-root>
pipenv --python 3.7.3
pipenv install
pipenv update

# pipenv in docker: https://tech.zarmory.com/2018/09/docker-multi-stage-builds-for-python-app.html#pipenv
pipenv install --system --deploy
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

## 科学计算  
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

## 设置镜像源
**pip**  
在~/.bashrc中设置：export PIP_INDEX_URL=https://mirrors.aliyun.com/pypi/simple  
或配置文件（linux为$HOME/.config/pip/pip.conf，windows为C:\Users\dejavu\AppData\Roaming\pip\pip.ini）  
```
[global]
trusted-host = mirrors.aliyun.com
index-url = https://mirrors.aliyun.com/pypi/simple
```
或运行命令  
```
pip config set global.index-url https://mirrors.aliyun.com/pypi/simple  
pip config set user.index-url https://mirrors.aliyun.com/pypi/simple  
```
**pipenv**  
在~/.bashrc中设置：export PIPENV_PYPI_MIRROR=https://mirrors.aliyun.com/pypi/simple  

**conda**  
在.condarc中（windows为`C:\Users\你的用户名\.condarc`，Linux为`/home/你的用户名/.condarc`）设置  
```
auto_activate_base: false
channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
ssl_verify: true
show_channel_urls: true
```
或运行命令：  
```
conda config --set auto_activate_base yes
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
conda config --set ssl_verify yes
conda config --set show_channel_urls yes
```
更多conda第三方源镜像参见：[conda镜像使用帮助](https://mirror.tuna.tsinghua.edu.cn/help/anaconda/)  

**ubuntu**  
在/etc/apt/sources.list中使用：https://mirrors.aliyun.com/ubuntu/  

## pytest  
[pytest in pycharm](https://www.jetbrains.com/help/pycharm/pytest.html)  
```
cd tests
pipenv run pytest
pipenv run pytest -s
pipenv run pytest --show-capture=all --log-level=info
```

## other notes
OS: latest ubuntu LTS
Python: Python3 with good stuff such as asyncio, type hints, dataclass  
IDE: Pycharm Community Edition or Visual Studio Code  
Testing: pytest, pytest-asyncio, pytest-mock, pytest-benchmark, Hypothesis, Tox, bandit  
.gitignore: https://github.com/github/gitignore/blob/master/Python.gitignore, then add: .idea   
