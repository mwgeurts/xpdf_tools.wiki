`XpdfInfo()` returns PDF information by executing the Xpdf `pdfinfo` command. This function acts as a MATLAB wrapper for `pdfinfo` and will return a structure containing the PDF information returned from this Xpdf command. See below for the information retrieved.  This function was created from `pdfinfo `version 3.04.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
info = XpdfInfo(filename)
info = XpdfInfo(..., filename)
```

## Example

```matlab
% Retrieve info from test.pdf
info = XpdfInfo('/path/to/file/', 'test.pdf');

% Print the author
fprintf('%s\n', info.author);
```

## Input Arguments

The following variables are required for proper execution: 

| Variable | Type | Description |
|----------|------|-------------|
| filename | cell&nbsp;array&nbsp;of&nbsp;strings | The full PDF file name.  The name can be provided either as a single string (in `filename`) containing the path and file, or as separate strings.  If separate strings are provided (in `varargin`), they are concatenated using `fullfile()` |

## Output Arguments

The following variables are returned upon successful completion:

| Variable | Type | Description |
|----------|------|-------------|
| info | structure | a structure containing information about the PDF file, including many the XML header contents and page/file size |

The following structure fields are provided in the return variable `info`. More information on the box types can be found at http://www.prepressure.com/pdf/basics/page-boxes.

| Field | Type | Description |
|-------|------|-------------|
| title | string | PDF XML header title |
| subject | string | PDF XML header subject |
| keywords | string | PDF XML header key words (as a comma separated list) |
| author | string | PDF XML header author |
| creator | string | PDF XML header creator |
| producer | string | PDF XML header producer |
| creationdate | datetime | PDF creation date |
| moddate | datetime | PDF modification date |
| tagged | logical | Flag indicating whether the PDF includes structure tags |
| form | string | String containing the form type (AcroForm, etc), or 'none' if no forms are present |
| pages | int | number of pages in the PDF |
| encrypted | logical | Flag indicating whether the PDF is encrypted |
| pagesize | 1x2 ints | Width and height of largest page, in points |
| mediabox | 1x4 doubles | X, Y, width, and height of the largest page box, in points |
| cropbox | 1x4 doubles | X, Y, width, and height of the region to which page contents are cropped |
| bleedbox | 1x4 doubles | X, Y, width, and height of the region to which the page contents needs to be clipped when output in a production environment |
| trimbox | 1x4 doubles | X, Y, width, and height of the intended dimensions of the finished page |
| artbox | 1x4 doubles | X, Y, width, and height of the ArtBox, a region within a page that is of special interest |
| filesize | int | size of the PDF file, in bytes |
| optimized | logical | Flag indicating whether the PDF was optimized to reduce file size |
| version | string | PDF file format version |