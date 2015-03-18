`XpdfText()` returns PDF text by executing the Xpdf pdftotext command. This function acts as a MATLAB wrapper for `pdftotext` and will return a cell array of cells containing the PDF text returned from this Xpdf command. This function was created from pdftotext version 3.04.  

## Contents

* [Input Variables](#input-variables)
* [Return Variables](#return-variables)
* [Example Use](#example-use)

## Input Variables

The following variables are required for proper execution: 
  varargin: cell array of strings containing the full or PDF file name. 
      The name can be provided either as a single string (in varargin{1})
      containing the path and file, or as separate strings.  If separate 
      strings are provided, they are concatenated using fullfile();

## Return Variables

The following variables are returned upon successful completion:
  text: an n x 1 cell array of cells containing the text data for n 
      pages. Each cell contains an m x 1 cell array of strings, where m 
      is the number of lines on that page. Note that pdftotext is 
      executed with the -table flag.

## Example Use

Below is an example of how this function is used:

```matlab
% Retrieve info from test.pdf
text = XpdfText('/path/to/file/', 'test.pdf');

% Print the text from the first page
fprintf('%s\n', text{1}{1:end});
```