# Python项目环境和依赖管理
三种方式分别适应不同的场景：
1. [极简场景：Python自带的 pip + venv](##极简场景-python自带的-pip-venv)
1. [通用场景：pyenv + pipx + poetry](##通用场景-pyenv-pipx-poetry)
1. [容器场景：Docker + 容器的系统Python](##容器场景-docker-容器的系统python)

注：鉴于科学计算Python的快速发展，直接使用pip安装numpy等科学计算领域的包不再是个问题，**不再推荐基于conda管理环境和依赖**。

## 极简场景：Python自带的 pip + venv
### pip
[[设置镜像源#pip]]

## 通用场景：pyenv + pipx + poetry
pyenv: manage python versions  
pipx: execute binaries from Python packages in isolated environments  
poetry: manage virtual environments and package dependencies    

Ref: [Python Best Practices for a New Project in 2021](https://mitelman.engineering/blog/automating-python-best-practices-for-a-new-project/)  

**Install pyenv & pipx & poetry**
```
cd ~
sudo apt update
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

pip config set global.index-url https://mirrors.aliyun.com/pypi/simple  
pip config set install.trusted-host mirrors.aliyun.com  
pip config set require-virtualenv true  
pip install --upgrade pip

pip install --user pipx
# add pipx path to $PATH in .bashrc
.local/bin/pipx ensurepath  
source .bashrc

# poetry
pipx install poetry
# enable tab completion
poetry completions bash >> ~/.bash_completion

install poetry plugin for pycharm/vscode

pipx upgrade poetry

poetry config --list
# 运行poetry shell命令或者poetry install命令，poetry会为项目创建一个虚拟环境（poetry shell命令会直接激活创建的虚拟环境）
poetry config virtualenvs.path  # 命令查看虚拟环境的位置
poetry config virtualenvs.path --unset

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

# 默认情况下，venv是在主目录中创建的，但是如果可以直接在项目下创建venv会很好
poetry config virtualenvs.in-project true

poetry install
poetry install --no-dev
poetry install -n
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
pipx install awscli
pipx run cookiecutter
pipx install cookiecutter
pipx uninstall cookiecutter
pipx upgrade-all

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

## 容器场景：Docker + 容器的系统Python
比如基于容器的部署环境和开发环境  
没有隔离和隔离的需求，在升级Python版本、环境和依赖时，更新镜像  

