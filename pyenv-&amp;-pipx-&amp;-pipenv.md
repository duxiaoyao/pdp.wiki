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

# pyenv install 3.7.3
# fix the slow speed issue: download python to .pyenv/cache then install
mkdir .pyenv/cache
cd .pyenv/cache
wget -c https://www.python.org/ftp/python/3.7.3/Python-3.7.3.tar.xz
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
