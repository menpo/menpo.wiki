## 1. Prerequisites
To get started you will need two things

- [XQuartz](http://xquartz.macosforge.org/landing/), an open source X11 implimentation for OS X
- [Homebrew](http://brew.sh/), the missing package manager for OS X

Ensure that you have both set up before starting this script. In particular check what `brew doctor` has to say. You should find

    >> brew doctor
    Your system is ready to brew.
    
If not, Google the problems away until the doctor says everything is fine! If you proceed against the doctors advice things may not work in unexpected ways. You have been warned..


## The easy option

Note - this isn't actually possible at the moment, but thought it would be good to do the docs for it while I was at it :)

If you're new to Python, take the easy option:

    >> brew tap menpo/menpo
    >> brew install menpo
    
 
Menpo should now be installed, along will all the tools you need for development.
If you have any problems with this command, please raise an Issue at [github.com/menpo/homebrew-menpo](https://github.com/menpo/homebrew-menpo).


We suggest you download the example notebooks and go through them to get started. To play with them, navigate to the folder of the examples and in a terminal run

    >> ipython notebook

## 2. Installing system libraries and tools

If you are a more advanced user and want to learn about the interplay between Python, brew and git so you can develop on core Menpo functionality, read on.

We are now going to use `brew` to install all the system libraries and tools we need for Menpo. We'll also use the brew versions of `numpy`, `scipy`, `matplotlib` and `pillow` to get everything setup smoothly.

First, we will need to tap the python repository (see [here](https://github.com/mxcl/homebrew/wiki/Homebrew-0.9) for a bit more info on what tap does):

    >> brew tap homebrew/python
    
and now grab everything we need

    >> brew install git pyqt numpy scipy matplotlib pillow assimp glew gflw3
    
That's it, everything else is now done in Python. Run a final

    >> brew doctor
    
and check everything is fine before proceeding. If you run

    >> brew list
    
you should see all the packages above listed.

## 3. Setting up a scientific Python install on OS X

Homebrew now has it's own Python install in `/usr/local` which is totally seperate to the system Python that ships with OS X. Note that this got installed for us as a dependency to `numpy`. The great thing about this is that we can install Python packages globally without fear of damaging OS X. *Global Python* now actually means *Homebrew's Python*  - so if anything goes badly wrong we can just

    >> brew uninstall python
    >> brew install python

and reinstall our global Python packages. This is a nice advantage of OS X over Linux, where we would have to create an isolated environment for all of this stuff (otherwise we would have to invoke all these commands with `sudo` and clobber the system Python - which is **very bad!**).


Let's get going by checking pip, setuptools and virtualenvwrapper
are up to date.

    >> pip install --upgrade pip setuptools virtualenvwrapper
    
Next, we can grab the IPython notebook and the scientific tools we want (including some docs tools at the end)

    >> pip install --upgrade 'ipython[notebook]' cython sphinx numpydoc nose

Running

    >> pip list

should show all the above packages are installed in the global
namespace. If not, raise an issue!

At this point you have a Matlab-esque Python setup ready to go. Check

    >> ipython notebook
   
works as expected.

# 4. Creating a virutalenv for Menpo development

Now we want to get hold of our code and install it for use. Installing Menpo at this point is super simple - we *could* just do:

    >> pip install git+git@github.com:menpo/menpo.git#egg=menpo
    
(This is just like the pip commands above, only with some extra syntax to tell pip to get the code from a remote git repository.)

However we also want the ability to develop - change files, change git branches, commit new code, and issue pull requests. If we just starting messing around with the python files installed in Homebrew's Python folder, we would quickly be in a world of trouble.

Luckily, Python resolved this problem long ago with virtualenv. Virtualenv creates isolated Python installs where we can mess around to our hearts content without fear of breaking anything. If you don't know anything about virutalenv, you should probably have a read up on it and come back here.

Virtualenv is the tool that allows us to do all this clever work, but it's a bit of a pain to use directly. Thankfully, virtualenvwrapper makes working with virtualenv a breeze. Again, have a quick read up on virutalenvwrapper and pop back here. 

You already have everything you need to use virtualenvwrapper installed, but it may not be accessable to you yet. Unfortunatley, how we enable virtualenvwrapper is dependent on the shell you are using. If you are using the default OS X shell (`/bin/bash`) then all you need to do is add

    if [[ -s "/usr/local/bin/virtualenvwrapper.sh" ]]; then
      source "/usr/local/bin/virtualenvwrapper.sh"
    fi
    
to the end of your `~/.bashrc` file. (If you don't have one yet, then make it with just those lines in!) To reload the file, type

    >> . ~/.bashrc
    
and you should find you can use the virutalenvwrapper tools. If you are on a different shell I'll assume you know how to add a similar source statement to the relevent startup dotfile!

To check everything is fine you should be able to make a virtualenv for Menpo development

    >> mkvirutalenv menpo
     
This will create a folder at `~/.virtualenvs/menpo/` which is **where we will do all of our development**.

By default, virtualenv's are totally isolated from the global Python. We want to reuse all the tools we installed globally so we can run

    (menpo) >> toggleglobalsitepackages
    
to allow global Python packages to be visable in the virutalenv. If you run

    (menpo) >> pip list
    
now you will see all the previously installed global tools. Adding the `-l` flag allows us to just see what's in the virtualenv - you should see there isn't much at all

    (menpo) >> pip list -l
    
Notice the `(menpo)` on the left hand side of the prompt. This reminds us that the menpo virutalenv is active. If we issue the deactivate command

    (menpo) >> deactivate
    >>
    
you see that the prompt goes back to normal. To renable menpo, we just use the `workon` command

    >> workon menpo
    (menpo) >>
    
Issuing a pip install command with the menpo virtualenv active will install the python package to `~/.virtualenvs/menpo` as opposed to `/usr/local/`. 

The final piece of the puzzle is that we would like to be able to edit the package we want to install easily. To do so, we just pass the `-e` flag to pip

    >> pip install -e git+git@github.com:menpo/menpo.git#egg=menpo

Packages installed with the editable flag are installed in the `src` folder under the virtualenv, so now we can find menpo at 
    
    ~/.virtualenvs/menpo/src/menpo/
    
This is an actual git repository, and is wired up as a true Python package! What this means is, as long as the `menpo` virutalenv is active, I can open an IPython notebook **anywhere** on my system, import menpo, and **this folder is what is loaded**. If I made a change, say add `print 'hi there!'` to `~/.virtualenvs/menpo/src/menpo/menpo/__init__.py`, restart the IPython notebook, and `import menpo` I should get a warm greeting. 

Now you are all set! Just setup your IDE or whatever (we strongly recommend PyCharm) to point to `~/.virtualenvs/menpo/src/menpo/`, make changes, reload your Python interpreter, and test.


# 5. Using Mayavi on OS X

## Adding support for Mayavi

If you want 3D rendering, we need Mayavi. This gives us a `brew` dependency is `VTK5`. We need to tap some other repos to install this (as it's an *old version* of a particularly *scientific* package:

    >> brew tap homebrew/versions
    >> brew tap homebrew/science
    >> brew install vtk5



Mayavi [doesn't behave particularly well using wx on OS X](https://support.enthought.com/entries/23419888-VTK-Mayavi-on-Mac-OS-X) so we need to force it to use qt. Because of this, we always suggest using qt for 3D rendering in Menpo, i.e. use `%matplotlib qt` before viewing 3D objects. To get Mayavi working with qt, set the following two environment variables:

    QT_API=pyqt
    ETS_TOOLKIT=qt4
