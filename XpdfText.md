`XpdfText()` returns PDF text by executing the Xpdf `pdftotext` command. This function acts as a MATLAB wrapper for `pdftotext` and will return a cell array of cells containing the PDF text returned from this Xpdf command. This function was created from `pdftotext` version 3.04.  

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
text = XpdfText(filename)
text = XpdfText(..., filename)
```

## Example

```matlab
% Retrieve info from test.pdf
text = XpdfText('/path/to/file/', 'test.pdf');

% Print the text from the first page
fprintf('%s\n', text{1}{1:end});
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
| text | _n_&nbsp;x&nbsp;1&nbsp;cell&nbsp;array | Text data for _n_ pages. Each cell contains an _m_ x 1 cell array of strings, where _m_ is the number of lines on that page. Note that `pdftotext` is executed with the `-table` flag, so the lines are optimized for tables. |