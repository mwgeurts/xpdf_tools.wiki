`XpdfPNG()` returns PNG images for a PDF by executing the `pdftopng` command. This function acts as a MATLAB wrapper for `pdftopng` and will return a cell array of image arrays containing the PDF text returned from this Xpdf command. This function was created from `pdftopng` version 3.04. 

## Contents

* [Input Variables](#input-variables)
* [Return Variables](#return-variables)
* [Example Use](#example-use)

## Input Variables

| Variable | Type | Description |
|----------|------|-------------|
| varargin | cell&nbsp;array&nbsp;of&nbsp;strings | The full PDF file name.  The name can be provided either as a single string (in `varargin{1}`) containing the path and file, or as separate strings.  If separate strings are provided, they are concatenated using `fullfile()` |

## Return Variables

| Variable | Type | Description |
|----------|------|-------------|
| images | _p_&nbsp;x&nbsp;1&nbsp;cell&nbsp;array | Each cell contains an _m_ x _n_ x 3 truecolor image array containing the 300 DPI PNG image for each page _p_ |

## Example Use

Below is an example of how this function is used:

```matlab
% Retrieve info from test.pdf
images = XpdfPNG('/path/to/file/', 'test.pdf');

% Display the first page
image(images{1});
```