The basic usage in this style is ```coldbrew [coldbrew options[s]] <mode> [mode option[s]] [package[s]]```.

## coldbrew options
All options should be ```--option``` on the command line.

### color

Sets the output to be colored. Default behavior on a TTY. If ```color``` and ```no-color``` are specified the last one provided will be used.

### no-color

Sets the output to not be colored. Default behavior on a non-TTY. If ```color``` and ```no-color``` are specified the last one provided will be used.

### verbose

prints extra information.

### debug

prints even more information. When reporting bugs include a log with this on.

### no-confirm

disables all confirmations, picks the default options.

### confirm

overrides ```no-confirm``` option.

### no-sync

disables syncing with homebrew. see the [compatibly](Homebrew-Compatibly#install-syncing) page for a little more information.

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

### help
Displays help information. If no "package" is specified general help will be printed. For specific help specify mode in place of a package.

## mode Options
all options should be ```--option``` on the command line. The format below is ```option: valid modes```. If a option that is invalid for the mode is supplied coldbrew will terminate and not complete the transaction.

### local: install, check, build
* This option will install a local package or script. 
* In place of a package name provide the path to the local file.

### no-deps: install, uninstall
* This option causes coldbrew to not check for dependencies.

### force: install, upgrade, build
* This has different meaning depending on the mode.
* This option is very dangerous, use it sparingly.  
* install, upgrade modes
    * coldbrew will overwrite any file that needs to be.  
* build mode
    * coldbrew will overwrite the output file without prompting

### needed: install, update
* This will skip packages if they are already installed and up to date

### cascade: remove
* This will remove all packages that depend on the package being removed. 
* Be careful with this. This can remove a lot of packages.
* This option overrides the ```no-confirm``` coldbrew option due to the danger with this. 

### no-save: remove, upgrade 
* this will remove or overwrite protected config files.
* normal behavior is they are kept or the upgraded file is saved as ```<filename>.cbnew```

### recursive: remove
* This will remove the dependencies of the package
* rules for removal:
    1. Not required by other packages
    2. Not explicitly installed
* To ignore rule 2 use the ```recursive-strong``` option

### recursive-strong: remove
* This will remove the dependencies of the package
* ignores rule 2 of ```recursive``` option
* rules for removal:
    1. Not required by other packages
* Be careful with this. This can remove a lot of packages.
* This option overrides the ```no-confirm``` coldbrew option due to the danger with this. 

### unneeded: remove
* removes orphan packages, any package that was installed as a dependency but isn't required anymore

### as-dep: install
* Marks packages as installed as a dependency even though they weren't

### as-expl: install
* change a package from a dependency to explicitly installed