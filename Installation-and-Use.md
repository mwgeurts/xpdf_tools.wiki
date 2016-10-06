The following sections provide instructions on installing and configuring Xpdf Extensions for MATLAB.  Instructions for using each function can be found under the [[XpdfInfo]], [[XpdfText]], and [[XpdfPNG]] pages.

## Contents

* [Installation](#installation)
* [Compatibility](#compatibility)
* [Xpdf Configuration](#xpdf-configuration)

## Installation

To install the Xpdf Extensions for MATLAB, copy all MATLAB .m files from this repository into your MATLAB path. If installing as a submodule into another git repository, execute `git submodule add https://github.com/mwgeurts/xpdf_tools`.

A copy of the compiled Xpdf utilities for Linux, Macintosh, and Windows are bundled with the MATLAB code. To download a different binary or compile your own, visit http://www.foolabs.com/xpdf/download.html. If the utilities are installed in the system path, or the included binaries are used, this repository will work automatically.  If not, the function `XpdfWhich()` must be configured, as discussed [below](#xpdf-configuration).

## Compatibility

Xpdf Extensions for MATLAB were developed using version 3.04 (released May 28, 2014), although it is highly possible that previous or future versions of Xpdf will also be compatible.

These functions were developed to execute on Linux, Macintosh, and Windows (7 or later) systems.  The `isunix`, `ismac`, and `ispc` MATLAB functions are called to determine the operating system type, and `XpdfWhich()` adjusts the path and executable name (on Windows the .exe extension is appended).  

See [[Unit Testing]] for system configuration details on which these functions were validated.

## Xpdf Configuration

`XpdfWhich()` attempts to find the location of each provided Xpdf command.  This function is called by the other functions to determine how to execute the command.  The command is first searched for in the system path; if not found, the function will successively search through each path provided in the paths variable until it is found. 

As described above, if the Xpdf utilities are installed in the system path (or the installation path is added to the PATH environment variable), then `XpdfWhich()` will automatically find them.  Next, the system will search the included directories (listed below).  If you have installed Xpdf in a different location, edit the `paths` variable, which is an _n_ x 2 cell array of strings.  The first column must contain a descriptor telling `XpdfWhich()` what operating system it is ('linux', 'mac', or 'win'), and the second column contains the path (relative to the current xpdf_tools MATLAB directory).

The following code shows the default, included folders in the `paths` variable:

```matlab
paths = {
    'linux'     'xpdfbin-linux-3.04/bin64'
    'mac'       'xpdfbin-mac-3.04/bin64'
    'win'       'xpdfbin-win-3.04/bin64'
};
```

`XpdfWhich()` will loop incrementally through each entry in the `paths` variable until the operating system descriptor matches and the given command is found within the path provided and return the first match.