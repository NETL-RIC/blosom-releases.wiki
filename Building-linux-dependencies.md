Presently we bundle BLOSOM with dependencies for the version of Linux which we develop for: Ubuntu 16.04 on amd64 hardware. However, if you'd like to collect your own dependencies, what follows are instructions on how to do so.

## Tools: ##

You'll need the following to build some of the dependencies:

* [GCC](https://gcc.gnu.org/) and/or [Clang](http://clang.llvm.org/) - either (or both) of these compilers work with QtCreator; The GDB debugger is better integrated with QtCreator, but Clang provides some additional features. Both can be retrieved and built from standard package managers.
* [CMake](https://cmake.org/) - Used for building a number of cross-platform projects, including a few listed below.

## Libraries: ##

* [Qt framework and QtCreator](https://www.qt.io/download/) - BLOSOM is built against 5.7, but another 5.x version may work as well. Best to grab this using the web installer. The free community/open source version should be fine. You will need to register through the installer to fully install. Be sure to include the optional packages for web services and QtCharts.
* [GDAL](https://trac.osgeo.org/gdal/wiki/DownloadSource) - download source code for version 2.2. **Some repositories don't carry this version, so its best to build from source**. The install scripts work fine.
* [netCDF4](http://www.unidata.ucar.edu/software/netcdf/) - can be downloaded from the debian repository; just make sure that you grab a version with v4 support. 
* [NetCDF C++](https://github.com/Unidata/netcdf-cxx4/releases/v4.3.0) - Build from source. Version must be at least 4.3.0. Building is easy enough using CMake along with make && make install.
* [boost](http://www.boost.org/) - Pretty much all linux repos carray boost; Retrieve from software repository. BLOSOM was built against 1.58, but any recent version will probably work.