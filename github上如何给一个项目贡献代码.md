# 如何给一个项目提交代码？（以pydantic为例）  
在github上fork这个项目：fork[samuelcolvin/pydantic](https://github.com/samuelcolvin/pydantic)到[duxiaoyao/pydantic](https://github.com/duxiaoyao/pydantic)  

Clone your fork and cd into the repo directory  
```
cd ~/projects
git clone git@github.com:duxiaoyao/pydantic.git  
cd pydantic
```
Follow the contribution instructions of the project: [contributing to pydantic](https://pydantic-docs.helpmanual.io/#contributing-to-pydantic)
```
pyenv local 3.7.3
pyenv virtualenv pydantic
pyenv activate pydantic
# pyenv virtualenv-delete pydantic
# pyenv deactivate pydantic

make install # Install pydantic, dependencies and test dependencies

# 在分支上开发，提pull request，合并进去后可以从upstream同步到master；master时刻保持和upstream的同步
git checkout -b kwargs-unpack
# git merge master
# git checkout master
# git merge kwargs-unpack

make format # Fix formatting and imports
make # Run tests and linting
make docs # Build documentation

# commit, push, and create your pull request
```
Add remote from original repository in your forked repository
```
git remote add upstream git://github.com/samuelcolvin/pydantic.git
git fetch upstream
```
Update your fork from original repo to keep up with their changes
```
git pull upstream master --rebase
```
Local dev, commit, and push to your fork repository
```
git pull upstream master --rebase
git commit
git push
```
