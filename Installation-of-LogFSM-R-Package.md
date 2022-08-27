# Installation of LogFSM R Package 

## Outdated Dependencies 

The package LogFSM needs other R packages to work. The `remotes` package takes care of the required dependencies. If required packages are available in a more recent version than they are currently installed, R offers us to update these packages. 

Example: 

<pre>
Downloading package from url: https://github.com/kroehne/LogFSM/releases/download/0.4.5.0/LogFSM_0.4.5.0.tar.gz
These packages have more recent versions available.
Which would you like to update?

1: All                                       
 2: CRAN packages only                        
 3: None                                      
 4: curl         (3.3      -> 4.3     ) [CRAN]
5: jsonlite     (1.6      -> 1.6.1   ) [CRAN]
6: ggplot2      (3.2.0    -> 3.2.1   ) [CRAN]
7: rmarkdown    (1.13     -> 2.1     ) [CRAN]
...

Enter one or more numbers, or an empty line to skip updates:
</pre>

Solutions: 

* If you have no other reason, try to update the packages automatically by typing `1` (All). 

* If this fails, or you want to update CRAN packages only, select `2` (CRAN packages only). 

* To install or update `LogFSM` only, select `3` (None). If `LogFSM` was built and tested with more recent packages, this procedure can lead to errors. 

Thanks to [@beckerbenj](https://github.com/beckerbenj/) for mentioning potential problems.

## Background

### Why not the normal approach via `devtools`?

`LogFSM` uses a worker which is necessary for the execution of the package. The worker is included in the source and binary versions of the package, but cannot be compiled directly by R. Therefore, the compilation is done on github using github actions and the source of the worker can be found in the folder `vs/` of the repository. 

The following error message is therefore "expected": 

<pre>
> devtools::install_github("kroehne/LogFSM")
Downloading GitHub repo kroehne/LogFSM@master
Fehler: Failed to install 'LogFSM' from GitHub:
  Does not appear to be an R package (no DESCRIPTION)
</pre>

Solution: 

* Use `source("http://logfsm.com/latest")` or load the package manually from the release tab and install the package and dependencies manually. With the `remotes` package used in the install script provided at `source("http://logfsm.com/latest")`, the installation is done directly from the latest release of the package (as source package). R parts are compiled and installed locally, and the worker is shipped in the package as executable. See the [actions](https://github.com/kroehne/LogFSM/actions) tab for more details. 
