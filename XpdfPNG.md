`XpdfPNG()` returns PNG images for a PDF by executing the `pdftopng` command. This function acts as a MATLAB wrapper for `pdftopng` and will return a cell array of image arrays containing the PDF text returned from this Xpdf command. This function was created from `pdftopng` version 3.04. 

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
images = XpdfPNG(filename)
images = XpdfPNG(..., filename)
```

## Example

```matlab
% Retrieve info from test.pdf
images = XpdfPNG('/path/to/file/', 'test.pdf');

% Display the first page
image(images{1});
```

## Input Arguments

The following variables are required for proper execution: 

| Variable | Type | Description |
|----------|------|-------------|
| filename | cell&nbsp;array&nbsp;of&nbsp;strings | The full PDF file name.  The name can be provided either as a single string (in `filename`) containing the path and file, or as separate strings.  If separate strings are provided (in `varargin`), they are concatenated using `fullfile()` |

## Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| images | _p_&nbsp;x&nbsp;1&nbsp;cell&nbsp;array | Each cell contains an _m_ x _n_ x 3 truecolor image array containing the 300 DPI PNG image for each page _p_ |