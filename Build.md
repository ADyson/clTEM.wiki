## Requirements

* OpenCL SDK
  * [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/)
* [clFFT](https://github.com/clMathLibraries/clFFT)
* [clWrapper](https://github.com/ADyson/clWrapper)

### OpenCL SDK
OpenCL is available from a number of sources. Possibly the easiest way is to download and install the [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/) binaries.

### clFFT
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