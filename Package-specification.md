The package will be a tar.gz file organized in the following format. The default naming given by coldbrew is ```<formula name>-<formula version>.cbpkg.tar.bz```.

## Package Root
The package root is also the root directory of the instalation device. Included in this are some special files that help coldbrew know what it is installing and where. These special files won't be placed in the filesystem and will be generated while the package is building.

### .PKGINFO file
This file will contain information about the package as a whole. If it is missing the install will fail. It will contain:

* PKGVER
	* The version of the package
* CBVER
	* The version of coldbrew the package was built with 
* SCRIPTTYP
	* The type of script that was used
	* 0 = coldbrew native
	* 1 = homebrew
	* 2+ = other and reserved
* PKGNAME
	* name of the package
* BULDDATE
	* Date the package was built
* DEPS
	* list of dependencies  
	* format:
		* CSV for each entry 
		* entry format: ```<package name> <version> ```
	* These packages must be installed or be able to be found and installed to install the package
	* if one isnt installed and cant be found to install the install will fail

### .FILEINFO file
This is a gziped file containing information about the files to be installed. Each line will be formated:

```.<absolute path>/<filename> type: <type> <type fields>```

#### Types and type fields

All fields must appear in the order below and include be in the format ```<field name>: <field value>```

##### Dir

TODO

##### File

TODO

##### Link

* src
    * Where the link should point

## Sub Dirs

All files in sub dirs will be installed as they exsist in the package and setup as specified in the .FILEINFO file. 