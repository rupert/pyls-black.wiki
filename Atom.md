1.  Install [Atom](https://atom.io/) and the [ide-python](https://atom.io/packages/ide-python) package:

    ```shell
    brew cask install atom
    apm install atom-ide-ui
    apm install ide-python 
    ```

2. Create a Python [virtualenv](https://virtualenv.pypa.io/en/stable/) and install `pyls-black` along with its dependencies:

   ```shell
   # Create a directory to keep your virtualenvs in
   mkdir -p ~/.virtualenvs

   # Create a new virtualenv
   python3 -m venv ~/.virtualenvs/ide-python

   # Install pyls-black in the newly created virtualenv
   ~/.virtualenvs/ide-python/bin/python3 -m pip install pyls-black
   ```

   Note: this will create a virtualenv in `~/.virtualenvs/ide-python` but the exact location is up to you!

# Format on Save

Atom &rarr; Preferences &rarr; Packages &rarr; `atom-ide-ui` &rarr; Code Formatting &rarr; Format on Save

```cson
# config.cson

"*":
  "atom-ide-ui":
    "atom-ide-code-format":
      formatOnSave: true
```