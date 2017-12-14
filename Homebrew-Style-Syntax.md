The basic usage in this style is ```coldbrew <mode> [option[s]] [package[s]]```.

## Modes

### install
This mode is used to install a package. In this mode at least 1 package must be specified. 

### upgrade
This mode will update specified packages. If not are provided all packages will be upgraded. packages installed from a local script or a local blob **WILL NOT** be updated.

### update
This mode will update coldbrew's repos. No package should be specified. 

### sync
This mode will sync coldbrew's internal database with homebrew's installs. If packages are specified only those will be synced. 

### query
This mode will query the installed database. If a package is specified that package's information will be displayed. Otherwise, all packages name and version will be displayed. 

### search
This mode will search all repos for the term specified. The term is provided in place of a package. The term is required.

### uninstall
This mode will uninstall a package. In this mode at least 1 package must be specified. 

### build
This mode will build a package but not install it. In this mode at least 1 package must be specified. The resulting package will be placed in the current directory with the name format ```<formula name>-<formula version>.cbpkg.tar.bz```

### check
This mode will check that a build script or package is in the correct format. In this mode an option of either ```script``` or ```package``` and 1 package is required.

## Options
### local: install, check, build
* This option will install a local package or script. 
* In place of a package name provide the path to the local file.

### no-deps: install, uninstall
* This option causes coldbrew to not check for dependencies.

### force: install, uninstall, upgrade, build
* This has different meaning depending on the mode
* install, upgrade modes
    * it will overwrite any file that needs to be.  
* build mode
    * coldbrew will overwrite the output file without prompting
* uninstall mode
    * 
TODO finish