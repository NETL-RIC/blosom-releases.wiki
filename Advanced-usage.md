# Advanced Usage

Here are a few topics that may be useful for folks who are trying to get the most out of the command and control capabilities of BLOSOM.

## Environment Variables

**BLOSOM does not require any environment variables to be set.** However, a few are supported to add some flexibility for the hosting environment.

* `BLOSOM_ROOTDIR`: Points to the directory where the *layers*, *Help*, and *gdal-local* directories are located. The default value is the current working directory.
* `BLOSOM_TEMPDIR`: Currently unused, but reserved for future use. This variable can be used to point to a directory where BLOSOM can place its temp/scratch directory. The current version does not utilize temp files, but this will likely change in the future.
* `BLOSOM_USE_NATIVE_GDAL`: Use the system's native GDAL environment variables instead of overriding.

## Command line arguments

* `nogui`: Disables the Qt-based UI and executes as a command-line tool. This switch does nothing for command-line only builds, as the do not include any GUI. When running in this mode, additional arguments must include an 
 *input mode* and *input argument*.
  *  **input mode**: Either `json` (if pointing to a file) or `json-data` (if a json string is provided as input).
  *  **input argument**: A path to a BLOSOM scenario file, or the contents of a BLOSOM scenario file, depending on the argument to *input mode*. The easiest way to create a scenario file is to use the BLOSOM GUI.
* `resetdefaults`: Resets any user settings (recent scenarios menu, window position, etc.) to the default values. Useful for troubleshooting.
* `ensemble`: Activates the experimental ensemble mode, which is intended to run a single scenario multiple times varying time frame and eventually other variables. Most likely won't work as expected at the moment.