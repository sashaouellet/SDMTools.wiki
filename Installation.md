Installing the toolset is really simple with the provided python scripts.

## Houdini

For the Houdini toolset, you must execute the python script `install.py` located within the SDMTools/houdini directory. The script requires a single argument, which is the version of Houdini you are installing this for (i.e. 16.0, 16.0.557, etc.)

_Note:_ `install.py` is a python script, not an executable, so you must run it via `python install.py` followed by the appropriate arguments described above.

If your installation does not find the proper houdini.env, you can manually specify the location with the `--env` flag like so:

`python install.py HOUDINI_VERSION --env path/to/houdiniEnv/houdini.env`