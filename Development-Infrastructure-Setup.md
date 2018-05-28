To have a functional development setup, you need two components

1) R-dyntrace
2) evaldyntracer

R-dyntrace is our modified version of R interpreter that contains probes embedded inside it. These probes get called at some key events and provide us with the relevant interpreter state at the point the event occurred. Currently, the master branch of R-dyntrace has an older development version of R. I have created a branch r-3.5.0 which contains the latest stable release of R, R-3.5.0. I have added probes to it as part of a pull request which I am still finalizing.

evaldyntracer is an R package which will contain all of our logic for tracing evals. Note that this package will only work with R-dyntrace and not with an ordinary version of R interpreter. It relies upon the probe declarations exported by R-dyntrace. evaldyntracer contains a header only logging library for easy logging and debugging. 

Please make sure you fork both repositories and work with your fork. Send pull requests once you have finished working on a feature. I also recommend using clang-format and clang-tidy to ensure that the code has consistent look and feel.