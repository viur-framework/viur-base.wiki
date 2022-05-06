## Installation
Install pipenv and pyenv like in [these scripts](https://github.com/viur-framework/awesome-viur#tutorials--examples)


## Set-Up a virtualenv from a Pipfile
```sh
$ pipenv install
```
## Install dependency for development
```sh
$ pipenv install -e path_to_package
```
_Hint: `-e` is the shothand of `--editable`._


## Use the virtualenv shell:
```sh
$ pipenv shell
```

## Run a command inside the virtualenv 
like the local development sever with the [viur-cli](https://github.com/viur-framework/viur-cli):
```sh
$ pipenv run viur run
```
(Excecute `viur run` with pipenv)


## Create a new env and ignore parent
```sh
PIPENV_NO_INHERIT=True pipenv --python 3.9
```


