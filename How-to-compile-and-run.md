Welcome to the tbmsearch wiki!

This project aims at searching for possible solution of Yukawa matrices of the Standard Model.

### To compile and run the program
* Download and install [CMake](https://cmake.org/) of version 2.8.11 or later.
* Download the latest C++ library for linear algebra [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page). Extract the downloaded file (no installation is required).
* Change the value of the variable `$EIGEN_ROOT` in the CMakeList.txt under the project root folder to the path of the Eigen library. 
     `SET(EIGEN_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/../eigen)`  
where ${CMAKE_CURRENT_SOURCE_DIR} is the project root folder.
* Create a directory "build" under the project root folder and cd to the "build" folder under command line.
* Run "cmake ../" under the command line. 
* On unix-like os, type "make" to compile the program and then "source/tbmsearch" to execute program. On Windows system with Visual Studio, double click tbmsearch.sln to start the Visual studio.
 