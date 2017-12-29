Coldbrew will support 2 diffrent repos formats, Homebrew taps and native coldbrew repos.

## Native coldbrew repos
In the root directory there is a file (.REPO) that discribes the packages in the repo. The basic directory structure is ```OS/ARCH/package-name-version.pkg```.

### .REPO file
The file will start with a general description of the repo. After the general repo information package information will follow.

#### repo info
field format: ```field name: value\n```.  all fields are optional unless denoted. 

* rpname
	* this is a user friendly name for the repo
* rpdesc
	* this is a description of the repo
	* will be displayed with some queries
* pakcount - ***REQUIRED***
	* the count of packages in the repo

#### package info

format: ```Name version os arch\n```. If a package is compatible with multiple archectures or operating systems each one must be listed seprately. if a package is archectcture and/or oses independent (like fonts) use ```ANY``` as the aproprate field.