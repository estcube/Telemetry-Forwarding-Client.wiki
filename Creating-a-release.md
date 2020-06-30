# Packaging and creating a release

Once you have fixed various bugs, added features and inadvertently created new bugs to fix in the future, it's time to make a [release](https://help.github.com/en/github/administering-a-repository/releasing-projects-on-github).
Make sure everything works and build the front-end.
Once the front-end is built, the application can be packaged into a minimal distributable.

## Universal

The universal package can be built, using the `build.sh` shell script in the client directory. It mostly just does file copying a renaming.
The end result will be put into the `dist` folder.

## Windows

The windows specific packaging is done using `pyinstaller`.
The source is packaged into an `.exe` file along with all the dependencies and the python 3 runtime.

When running `pyinstaller`, the `csv` module has to be marked as a hidden import alongside all the modules that `src/icp.py` imports.

The `icp` module needs to be excluded from the package and copied independently into the `src/`
folder of the distributable, since this file is overwritten by the configuration updater.

## Making it public

Releases are meant to be a easy way for people to use our program.

Release guidelines to be written.
