## Typical procedures

**以pydantic为例**  

Fork the repo  
fork [samuelcolvin/pydantic](https://github.com/samuelcolvin/pydantic) 到 [duxiaoyao/pydantic](https://github.com/duxiaoyao/pydantic)  

Clone your fork on your local computer  
```
cd ~/projects
git clone git@github.com:duxiaoyao/pydantic.git  
cd pydantic
```

Follow the contribution instructions of the project: [contributing to pydantic](https://pydantic-docs.helpmanual.io/#contributing-to-pydantic)
```
# make a virtualenv for the project
pyenv local 3.7.3
pyenv virtualenv pydantic
pyenv activate pydantic
# pyenv virtualenv-delete pydantic
# pyenv deactivate pydantic

make install # Install pydantic, dependencies and test dependencies

make format # Fix formatting and imports
make # Run tests and linting
make docs # Build documentation
```

Create a branch for your work  
```
git checkout -b kwargs-unpack
# git merge master
# git checkout master
# git merge kwargs-unpack
```

Remember to include tests and documentation updates if applicable  
```
make format # Fix formatting and imports
make # Run tests and linting
make docs # Build documentation
```

Once ready, push to your remote  
```
# git commit
git push origin kwargs-unpack
```

Open a pull request  

## Others  
Configure a remote for a fork  
```
git remote -v
git remote add upstream git://github.com/samuelcolvin/pydantic.git
git remote -v
```

Sync a fork of a repository to keep it up-to-date with the upstream repository  
```
git fetch upstream

git checkout master
# if not local commits, do merge
git merge upstream/master
# otherwise do rebase
git rebase upstream/master

# push to your forked repository, need to use the -f the first time after you've rebased 
git push 
```
