## Prerequisites
 
Menpo on Windows requires [Conda](http://conda.pydata.org/). Installation is very simple - just [download the latest Windows 'Miniconda' installer for Python 2](http://conda.pydata.org/miniconda.html#miniconda) and run the executable.


## Installing

Use the Start menu search to find and launch the `Anaconda Command Prompt`. First we make a Python environment to work in called `menpo`

    >> conda create -n menpo python

type `y` and hit enter when prompted. As you will be instructed, to work in this environment we have to activate it

    >> activate menpo

Now anything we install goes into a this self contained environment (this is a Good Thing). You can tell what environment is enabled by looking at the left of the prompt - you should find `[menpo]`.

Now we install Menpo and all it's dependencies into this env

    [menpo] >> conda install -c menpo menpo

again, type`y` and hit enter when prompted.

That's it! In order to use Menpo in the future, just launch the `Anaconda Command Prompt` and

    >> activate menpo

At this point we suggest you [download the example notebooks](https://github.com/menpo/menpo-notebooks/releases) and go through them to get started. To play with them, run `ipython notebook` once the `menpo` env is activated

    [menpo] >> ipython notebook

And then navigate to `Downloads...` in the IPython dashboard that appears in your browser.