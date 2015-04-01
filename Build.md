# Requirements

* OpenCL SDK
  * [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/)
* [clFFT](https://github.com/clMathLibraries/clFFT)
* [Boost](http://www.boost.org/)
* [clWrapper](https://github.com/ADyson/clWrapper)

## OpenCL SDK
OpenCL is available from a number of sources. Possibly the easiest way is to download and install the [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/) binaries.

## clFFT
Requires - AMD APP SDK

Whilst AMD does provide binaries for performing FFTs using OpenCL, they are often out of date and missing key features. It is therefore recommended to compile [clFFT](https://github.com/clMathLibraries/clFFT) from source (requires OpenCL and CMake).

#### Compiling
Make sure beforehand that you have the OpenCL SDK installed (see above) and [CMake](http://www.cmake.org/).
Start by using the command prompt to clone the git repository to a directory of your choice

`>git clone https://github.com/clMathLibraries/clFFT.git`

Then navigate to the `src` directory in the newly created `clFFT` folder and create a new directory

`>mkdir build`

Navigate into this folder and run

`>cmake .. -G "Visual Studio 12 Win64"`

where you can replace `"Visual Studio 12 Win64"` with whichever compiler you intend to use. CMake will then run and produce `clFFT.sln` you can then open and compile.

## Boost

Download and unpack [Boost](http://www.boost.org/) and navigate to the directory in the command prompt. First run

`bootstrap`

then run

`b2 --toolset=msvc-12.0 address-model=64 --build-type=complete stage --stagedir=lib\x64 -j 8`

where the `--stagedir` is the destination directory of the output libraries and the number after `-j` sets the number of threads to use. Again the compiler and address model can be changes to suit your needs.

## clWrapper
Requires: AMD APP SDK, clFFT, Boost

First clone [clWrapper](https://github.com/ADyson/clWrapper) 

`git clone https://github.com/ADyson/clWrapper.git`

Then open and compile the clWrapper.sln
