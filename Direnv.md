## Python
`.config/fish/config.fish`:

```bash
# setup workon area
mkdir -p $HOME/.virtualenvs
export WORKON_HOME=$HOME/.virtualenvs
```

`.config/direnv/direnvrc`:
```bash
layout_virtualenv() {
  local venv_path="$1"
  source ${venv_path}/bin/activate
}

layout_virtualenvwrapper() {
  local venv_path="${WORKON_HOME}/$1"
  layout_virtualenv $venv_path
}
```

`$project/.direnv`:

```bash
export MY_VAR=foo

eval "$(lorri direnv)" # needs to be first so that we can override python in virtualenv
layout virtualenvwrapper $project
unset SOURCE_DATE_EPOCH

```

Run

```bash
virtualenv $WORKON_HOME/$project
```
