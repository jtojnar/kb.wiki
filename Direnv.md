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
layout virtualenvwrapper fwaste
eval "$(lorri direnv)"
unset SOURCE_DATE_EPOCH
```

Run

```bash
virtualenv $WORKON_HOME/fwaste
```
