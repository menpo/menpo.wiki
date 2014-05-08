# Welcome to the Menpo wiki!

## Installation
Here in the Menpo team, we are firm believers in making installation as simple as possible. Unfortunately, we are a complex project that relies on satisfying a number of complex 3rd party library dependencies. The default Python packing environment does not make this an easy task. Therefore, we evangelise the use of the conda ecosystem, provided by [Anaconda](https://store.continuum.io/cshop/anaconda/). In order to make things as simple as possible, we suggest that you use conda too! To try and persuade you, here are the installation instructions for installing Menpo on **Windows (32/64)**, **OS X (64)** and **Ubuntu 14.04 (32/64)**:

 1. Download and install [Miniconda](http://conda.pydata.org/miniconda.html) for your system.
 2. After following the instructions you should be able to access `python` from a terminal/command prompt.
 3. Create a fresh conda environment by using `conda create -n menpo python`
   - This installs a fresh Python 2.7 environment
 4. Activate the environment by executing:
  - Unix: `source activate menpo`
  - Windows: `activate menpo`
 5. Install Menpo and **all** of it's dependancies: `conda install -c menpo menpo`
 6. **Enjoy using your newly installed copy of Menpo!**

More complex installation instructions for each platform for those who do not wish to use conda are listed below:

  - [OS X](./[Installation]-OS-X)
  - [Ubuntu 14.04](./[Installation]-Ubuntu-14.04)
  - [Windows](./[Installation]-Windows)

## Development
Guides for developing on Menpo:

  - [Building the documentation](./[Development]-Documentation)
  - [Deploying a new Menpo release](./[Development]-Deployment)
  - [Setting up a development environment on Windows](./[Development-Windows]-Setting-up-a-development-environment)