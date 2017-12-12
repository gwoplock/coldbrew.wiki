The basic usage in this style is ```coldbrew <mode> [option[s]] [package[s]]```.

## Modes

### install
This mode is used to install a package. In this mode at least 1 package must be specified. 

### upgrade
This mode will update specified packages. If not are provided all packages will be upgraded. packages installed from a local script or a local blob **WILL NOT** be updated

### update
This mode will update coldbrew's repos. No package should be specified. 

### sync
This mode will sync coldbrew's internal database with homebrew's installs. If packages are specified only those will be synced. 

TODO finish.