# How to install and start programming with Ada?

The following will provide thorough steps on how to install and configure Ada on MacOS, Windows, and Linux!

### MacOS

To get started, you will first need to download the latest version of Air here: https://github.com/alire-project/alire/releases/download/v2.1.0/alr-2.1.0-bin-universal-macos.zip 


-> Unzip the file, -d ~/.local ~/Downloads/alr-2.1.0-bin-universal-macos.zip

-> Remove quarantine from it (put in terminal) : xattr -d com.apple.quarantine ~/.local/bin/alr

-> Install Toolchain: alr toolchain --select


### Windows

To start programming with Ada, you must first download the latest version of Aire here: https://alire.ada.dev/ 

-> Extract or run the installer - *** it will configure your environment

-> Add the alr command to your Powershell Path 

-> Open new Powershell windows and verify installation

-> Run toolchain selection command - *** Alire will prompt you to download GNAT compiler

### Alternative Method: 

**MSYS2 method**, install the mingw-w64-ucrt-x86_64-gcc-ada package in your PATH

* msys2, provides external libraries 


### Linux

-> Download the latest version of Aire here: https://github.com/alire-project/alire/releases/download/v2.1.0/alr-2.1.0-bin-x86_64-linux.zip 

-> Unzip : unzip -d ~/.local ~/Downloads/alr-2.1.0-bin-x86_64-linux.zip 

-> Install Toolchain: alr toolchain --select
