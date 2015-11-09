Every benchmark follows the following conventions in order to be integrated with the other tools of the suite. Requirements and guidelines for every files follow.

    short-name/                      % Unique, memorable, short name for the benchmark
        +- Makefile (with capital M) % Driver file for preparing the benchmark to be run, or compiled by   other tools
        +- benchmark.json            % Meta-information about the benchmark, that can be processed by tools
        +- language-1/               % Source code for language 1      
            +- file1.ext
            +- ...
        +- language-2/
            +- ...

# short-name

This is the name of the benchmark that people will be repeating over and over again both to mentally access it on the filesystem, think about the results, and explain their empirical results orally in team meetings and presentations. Ideally it should be 2-3 syllables, short to type, easy to remember. Otherwise, if the name comes from another benchmark suite and is well established, that should take priority over the previous requirement.

The name should be all lowercase.

# Makefile

The Makefile takes the source code, generate multiple versions given experimentation parameters, and output different versions according to particular experiments. 

It needs to support at least the following targets:

TODO

# benchmark.json

This provides meta-information to be used by tools to pull required dependencies to setup the benchmark, run the benchmark, automatically create tables and figures for reports and papers, etc. 

It needs to be a valid JSON file according to JSON linters, and have the following properties:

| Name          | Type | Value           | Example  |
| ------------- | ---- |:-------------: | -----:   |
| name          | String | Long name for the benchmark, should spell out acronyms  | "Lower-Upper Decomposition"   |
| short-name    | String | Short, memorable, easy to remember, unique amongst the suite. Should be the same as the directory name for the benchmark | "lud"      |
| description   | String | Long description of what the benchmark is computing | "In numerical analysis, Lower-Upper Decomposition [...]"|
| version       | String | Version number for the benchmark ("X.Y.Z") | "1.0.2" |
| languages     | Array of Strings | List of language implementations with their canonical language name (see below) | ["c", "js"] |

## Version number convention

"X.Y.Z" where X is incremented after a source code change that modify the output of the benchmark for the same input, Y is incremented if it might have an effect on performance, and Z is incremented in the change is cosmetic and does not change either correctness or the performance characteristics of the program.

## List of language implementations

All names should be lower-case and be the short mnemonic names people use to refer to these languages. Equivalence table:

| Canonical Language Name | Covered Cases |
| ----------------------- | -------|
| c                       | C,c    |
| js                      | JavaScript, javascript |
| matlab                  | MATLAB, matlab |
| opencl                  | OpenCL, opencl |
| webcl                   | WebCL, webcl |




 
