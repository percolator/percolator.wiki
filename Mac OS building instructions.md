This guide contains instructions to build percolator from source on Mac OS. If you only need to run percolator without customisations, download the binaries instead.

The instructions have been tested on a clean install of Mac OS 10.10 (Yosemite). Feel free to skip any steps asking you to install software you already installed, but note that your software could need an update.

1. Open a terminal
2. Install Xcode from the App store and accept the Xcode license by executing the following command in the terminal and following the instructions:<br />
  ```
  sudo xcodebuild -license
  ```
3. Install Xcode Command Line tools by executing the following command in the terminal:<br />
  ```
  xcode-select --install
  ```
4. Install MacPorts by downloading the appropriate package here: https://www.macports.org/install.php
5. Close and reopen the terminal and verify that MacPorts is working by executing:<br />
  ```
  port version
  ```
6. Download CMake from here: http://www.cmake.org/download/ and copy the CMake application to your `/Applications/` folder (they provide a shortcut in the package for your convenience!).
7. We need the command line interface of CMake, therefore first run:
  ```
  sudo /Applications/CMake.app/Contents/MacOS/CMake
  ```
  This will open the GUI for CMake, now in the menu bar go to `Tools -> Install For Command Line Use`
8. Install PackageMaker by going to https://developer.apple.com/downloads/index.action and search for `packagemaker`. The first hit should be `Auxiliary Tools for Xcode - Late July 2012`, download this package. To install, double click on the dmg image and copy the PackageMaker app to your `/Applications/` folder.
 
This concludes the dependency installation, now for the actual percolator building:

1. Open a terminal and navigate to the folder where you want to build percolator
2. Clone the git repository. _Note: On Maverick (10.9) or higher you will be prompted to install git if you have not already done so; if you have an older version of Mac OS look for instructions here: http://git-scm.com/book/en/v2/Getting-Started-Installing-Git_:<br />
  ```
  git clone https://github.com/percolator/percolator.git
  ```
3. Navigate in the terminal to the folder `percolator/admin/builders` and execute the build script. _Note: this might take a while if you do not have boost installed yet_:<br />
  ```
  ./osx_build.sh
  ```
4. After building, you will find the percolator dmg images in `$HOME/release`. You can install these packages by double clicking the dmg image and running the `*.pkg` file, which will launch the installer.