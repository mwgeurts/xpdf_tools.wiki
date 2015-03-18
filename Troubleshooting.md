
## Event Calling

These functions optionally return execution status and error information to an `Event()` function. If available in the MATLAB path, `Event()` will be called with one or two variables: the first variable is a string containing the status information, while the second is the status classification (`INFO`, `WARN` or `ERROR`). If the status information is only informative, the second argument is not included. Finally, if no `Event()` function is available errors will still be thrown via the standard `error()` MATLAB function.