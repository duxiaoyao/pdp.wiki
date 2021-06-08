pyenv: manage python versions  
pipx: execute binaries from Python packages in isolated environments  
poetry / pipenv (**prefer poetry over pipenv**): manage virtual environments and package dependencies    

Ref: [Setting Up a Modern Python Development Environment on Ubuntu 20.04](https://www.laac.dev/blog/setting-up-modern-python-development-environment-ubuntu-20/)  

**Install pyenv & pipx & poetry & pipenv**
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
pip install --upgrade pip

pip install --user pipx
# add pipx path to $PATH in .bashrc
.local/bin/pipx ensurepath  
source .bashrc

# poetry
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python # or download and run python ~/Downloads/get-poetry.py
source $HOME/.poetry/env
# enable tab completion
poetry completions bash > /etc/bash_completion.d/poetry.bash-completion
# or
poetry completions bash > poetry.bash-completion
sudo mv poetry.bash-completion /etc/bash_completion.d/

install poetry plugin for pycharm/vscode

poetry self update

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
poetry self update

pipenv --version
pipx upgrade pipenv
pipenv --version
# upgrade python version for a project (for example from 3.7.3 to 3.7.4)
cd <project-root>
pipenv --python 3.7.4
pipenv update -d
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

