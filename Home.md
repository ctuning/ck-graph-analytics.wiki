<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Workflow authors and contributors](#workflow-authors-and-contributors)
- [Introduction](#introduction)
- [Installing and customizing CK](#installing-and-customizing-ck)
- [Helping CK to detect software dependencies](#helping-ck-to-detect-software-dependencies)
  - [Other GCC compilers](#other-gcc-compilers)
  - [Intel compilers](#intel-compilers)
  - [Intel MPI library](#intel-mpi-library)
- [Contacting the CK community](#contacting-the-ck-community)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->






# Workflow authors and contributors

* Flavio Vella, Free University of Bozen-Bolzano
* Grigori Fursin, dividiti/cTuning foundation





# Introduction

This repository contains beta [Collective Knowledge](https://github.com/ctuning/ck) 
workflows to automate installation, execution and customization of different graph analytics
applications across different platforms, environments and datasets.

*Note that this is an ongoing and evolving project!*





# Installing and customizing CK

First you need to install Collective Knowledge framework (CK) as described 
[here](https://github.com/ctuning/ck#Installation). 

If you have never used CK, we also suggest you to check this
[CK getting started guide](https://github.com/ctuning/ck/wiki/First-Steps).

You may also want to check how to [customize your CK installation](https://github.com/ctuning/ck/wiki/Customization).
For example, you can force CK to install all packages (code, data sets and models) to your scratch file system 
instead of the default ${HOME}/CK-TOOLS by specifying the path using environment variable "CK_TOOLS"! 
You can also specify where to install all CK repositories instead of the default ${HOME}/CK 
using environment variable "CK_REPOS".




*Note that [CK](https://github.com/ctuning/ck/wiki) 
is a continuously evolving community project similar to Wikipedia,
so if you don't like something or something is not working, 
please do not hesitate to send your feedback
to the [public mailing list](https://groups.google.com/forum/#!forum/collective-knowledge),
open tickets in related [CK GitHub repositories](http://cKnowledge.org/shared-repos.html),
or even contribute patches, updates, new workflows and research components!*







# Helping CK to detect software dependencies

Sometimes CK software detection plugins can't find a given software if it's in an unusual path,
or if it simply takes too long to find it (we use brute-force search for simplicity). 
In such case, you can help CK to manually detect and register a given software.

For example, you can force CK to detect and register a given python version as follows:

```
$ ck detect soft --tags=compiler,python --full_path={full path to a given python compiler}
$ ck show env --tags=compiler
```

Alternatively, you can reduce the search paths in the CK as follows:

```
$ ck set kernel var.soft_search_dirs="{path1},{path2},..."
```


## Other GCC compilers

Sometimes compilation may fail due to incompatible GCC 
(we had some issues building SeisSol using GCC 7.3 on a few platforms).
In such case, you can detect and register multiple GCC versions 
to be used with the CK program workflows as follows:

```
$ ck detect soft --tags=compiler,gcc
```

If required GCC is in an unusual path, you can help CK detect it by providing a search path as follows:
```
$ ck detect soft:compiler.gcc --search_dirs={path to GCC installation}
```
or
```
$ ck detect soft:compiler.gcc --full_path={full path to gcc}
```

Next time you run the "seissol-proxy" workflow, CK will ask you which GCC to use:
```
ck run program:seissol-proxy
```


## Intel compilers

If you would like to use Intel compilers in the CK program workflows, but did not
yet install them, you can first download them from [here](https://software.intel.com/en-us/intel-compilers).
You can then automatically detect and register them via CK as follows:

```
$ ck detect soft --tags=compiler,icc
```

Note that if Intel compiler was not automatically found, you can provide a path to Intel installation as follows:
```
$ ck detect soft --tags=compiler,icc --search_dirs={INSTALLATION_PATH}
```

If automatic detection is too slow (on NFS), use the following command:
```
$ ck detect soft --tags=compiler,icc --full_path={full path to compilervars.sh}
```


## Intel MPI library

Install Intel MPI lib following the instruction [here](https://software.seek.intel.com/performance-libraries)
or via [**apt**](https://software.intel.com/en-us/articles/installing-intel-free-libs-and-python-apt-repo)

```
1. wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB
2. apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB

3. sudo wget https://apt.repos.intel.com/setup/intelproducts.list -O /etc/apt/sources.list.d/intelproducts.list
4. sudo sh -c 'echo deb https://apt.repos.intel.com/mpi all main > /etc/apt/sources.list.d/intel-mpi.list'
5. sudo apt-get update
6. sudo apt-get install intel-mpi

7. ck detect soft --tags=lib,mpi,intel
```

Note that if this library is installed in an unusual path, you can help CK detect it as follows:
```
7. ck detect soft --tags=lib,mpi,intel --search_dirs={INSTALLATION_PATH}
```

If automatic detection is too slow (on NFS), use the following command:
```
$ ck detect soft --tags=lib,mpi,intel --full_path={full path to mpiicc}
```






# Contacting the CK community

If you still encounter problems, please feel free to get in touch with the 
[CK community](https://github.com/ctuning/ck/wiki/Contacts) and we will help you fix them. 
You feedback is very important since the whole point of CK is to continuously and collaboratively 
improve all shared research workflows and components thus gradually improving 
their stability and reproducibility across diverse platforms and environments!


