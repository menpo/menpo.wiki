## Novice
In these instructions we aim to make it very simple to install Menpo. If anything is *at all* unclear, please let us know on the [menpo-users](https://groups.google.com/forum/#!forum/menpo-users) mailing list.

#### Install a Python environment
First, we need to install a Python environment. The Python environment we will use is called **conda**, and it is provided by an installation package called **Miniconda**.

**[Download Miniconda from here](http://conda.pydata.org/miniconda.html)**

Download the **Python 2.7** copy of Miniconda for your architecture of Windows (32-bit or 64-bit). If you are unsure what version of Windows you are running, you can find out by visiting [this page](http://support.microsoft.com/kb/827218).

![Miniconda Windows Download]

## Expert
We assume you are very familiar with the Windows environment and with entering commands in to the command prompt. If you feel uncomfortable with this, or at any time you feel confused, please refer to the [novice instructions above.](#novice)

 1. Download and install [Miniconda for Python 2.7](http://conda.pydata.org/miniconda.html) on Windows. Make sure to choose the correct architecture (32/64) for your copy of Windows.
 2. After following the instructions you should be able to access `python` and `conda` from a command prompt.
 3. Create a fresh conda environment by using
   - `conda create -n menpo python`
 4. Activate the environment by executing:
  - `activate menpo`
 5. Install Menpo and **all** of it's dependancies: 
  - `conda install -c menpo menpo`
 6. Download the notebooks from:
  - [Menpo Notebooks](https://github.com/menpo/menpo-notebooks/releases)
  - Make sure you choose the version of the notebooks that corresponds to your copy of Menpo. In general, this will be the version at the top of the page.
 7. In a command prompt, navigate to where the notebooks were downloaded, make sure the Menpo conda environment is activated, and run:
  - `ipython notebook`
 8. Open any of the notebooks to begin learning how to use Menpo. For a more in-depth user guide, head to the [documentation](http://menpo.readthedocs.org).