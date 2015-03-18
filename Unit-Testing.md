Unit testing was performed using an automated test harness developed to execute each unit test stored in `UnitTest()` and, where relevant, compare the results to pre-validated reference data.  Refer to the documentation `UnitTest()` for a description and conditions of each unit test. 

## Contents

* [System Configuration](#system-configuration)
* [RPC Phantom Test Suite Results](#rpc-phantom-test-suite-results)

## Test System Configuration

Computation times are documented based on the following system configuration and reflect elapsed real time (as opposed to CPU time). Note, other hardware configurations may also be run during compatibility testing.

| Specification | Configuration |
|----|----|
| Operating System | Mac OS X 10.10.2 |
| Processor | Intel(R) Core(TM) i5-3427U CPU @ 1.80GHz |
| Frequency | 1800 MHz |
| Number of Cores | 2 |
| L2 Cache (per core) | 256 KB |
| Memory | 4.00 GB (0.09 GB available) |
| Graphics Card | No compatible GPU device found |
| Graphics Total Memory | |
| Graphics Memory Available | |
| CUDA Version | |
| MATLAB Version | R2015a |

## RPC Phantom Test Suite Results

| Input Data | Value |
|------------|-------|
| PDF File | ../test_data/RPC_Phantom.pdf |
| Reference Data | ../test_data/RPC_Phantom.mat |

| ID | Test Case | Result |
|----|-----------|--------|
| 1 | XpdfInfo Result Identical | Pass |
| 2 | XpdfInfo Code Analyzer Messages | 0 |
| 3 | XpdfInfo Cumulative Cyclomatic Complexity | 55 |
| 4 | XpdfText Result Identical | Pass |
| 5 | XpdfText Code Analyzer Messages | 0 |
| 6 | XpdfText Cumulative Cyclomatic Complexity | 68 |
| 7 | XpdfPNG Result Identical | Pass |
| 8 | XpdfPNG Code Analyzer Messages | 0 |
| 9 | XpdfPNG Cumulative Cyclomatic Complexity | 66 |