# Homebrew Compatibly

We hope that coldbrew will be a complete replacement for homebrew but we will have compatibility with homebrew build scripts, repositories and keeping installs in sync. 

## Build scripts

One of the first things we are working on is a compatibly layer so that homebrew build scripts can be installed with coldbrew. When this is complete without any extra coldbrew will detect the build script style and build it appropriately. We do encourage developers create a native coldbrew script.

## Repos

Out of the box coldbrew will have the defualt homebrew repo installed. Other repos can be installed manually. We will have a syntax for this soon.

## Install syncing

When we install a package we will mark it as installed in homebrew. Homebrew may be able to update the package but more testing is requrired. This behavior can be disabled with the ```<coming soon>``` syntax for homebrew style and ```<coming soon>``` for pacman style

If you run ```coldbrew <syntax coming>``` for homebrew syntax or ```coldbrew <syntax coming>``` for pacman syntax coldbrew will mark all packages installed with homebrew as installed. We hope to create a system that will allow coldbrew and homebrew to update these packages but that may not be possible.

We encourage you to use either coldbrew or homebrew to manage packages and if one doesn't have the package use the other. This should alleviate any issues with updates. Eventually we hope that both will be corss compatible but this compatiblity may take a while.