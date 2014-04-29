## 1. I am a beginner. I'm new to Python and I've never heard of homebrew.

Great, this is nice and easy then! To get started you will need two things

- [XQuartz](http://xquartz.macosforge.org/landing/), an open source X11 implimentation for OS X
- [Homebrew](http://brew.sh/), the missing package manager for OS X

Ensure that you have both set up before continuing. In particular check what `brew doctor` has to say. You should find

    >> brew doctor
    Your system is ready to brew.

If not, Google the problems away until the doctor says everything is fine! If you proceed against the doctors advice things may not work in unexpected ways. You have been warned..

With homebrew set up, we install Menpo with three commands

    >> brew tap menpo/menpo
    >> brew tap homebrew/python
    >> brew install menpo
    
Menpo should now be installed.
If you have any problems with this command, please [raise an Issue](https://github.com/menpo/homebrew-menpo).


We suggest you [download the example notebooks](https://github.com/menpo/menpo-notebooks/releases) and go through them to get started. To play with them, navigate to the folder of the examples and in a terminal run

    >> ipython notebook

Note that you will receive upgrades to Menpo just as with any other brew package:

    >> brew update
    >> brew upgrade menpo


## 2. I use Python, and I use Homebrew. I understand how Homebrew interfaces with Python and I am using a brewed Python.

Here you just need to be slightly careful. Menpo's brew script uses brew to install the core scientific stack - e.g. we in effect run 

    >> brew install numpy scipy matplotlib pillow

We do this because we want to have a nice dependable Python stack that just works. We could have `pip install`ed these tools but experience tells us that this leads to a suboptimal setup (e.g pillow will install but won't read jpegs, matplotlib doesn't interface with qt etc etc). The brew receipies above are well maintained and fix all these kinds of niggles.

If you also decided to `brew install` the above packages, then there is no problem at all, go ahead and follow the beginners guide above. If you have pip installed versions of the above packages, you will need to decide whether to switch to using the brew provided stack or manage your OS X install of menpo yourself (see the advanced guide for that). **Do not `brew install menpo` if you have `numpy`, `scipy`, `matplotlib` or `pillow` installed via any means but brew**. Brew will be unable to link it's versions into your Python install and you'll have to untangle the mess.


## 3. I use conda/canopy/python.org Python. Can't I pip install menpo?

You *can*, but you should know that we have a few dependencies to resolve above and beyond the usual Python scientific stack dependencies. We strongly recommend you use the brew to resolve them before pip installing

    >> brew install assimp glew glfw3
    >> pip install menpo
    
In this regime, you can update menpo just like any other Python package

    >> pip install --upgrade menpo


## 4. I'm actually not sure what my current setup is. I installed Python from the internet somehow in the past and I can't remember if I installed homebrew.

This is tricky, because there is a mutitude of ways you could have set up Python. We recommend you get some advice in cleaning up whatever setup you have and follow the basic guide above.


# 5. Using Mayavi on OS X

## Adding support for Mayavi

If you want 3D rendering, we need Mayavi. This gives us a `brew` dependency is `VTK5`. We need to tap some other repos to install this (as it's an *old version* of a particularly *scientific* package:

    >> brew tap homebrew/versions
    >> brew tap homebrew/science
    >> brew install vtk5

Mayavi [doesn't behave particularly well using wx on OS X](https://support.enthought.com/entries/23419888-VTK-Mayavi-on-Mac-OS-X) so we need to force it to use qt. Because of this, we always suggest using qt for 3D rendering in Menpo, i.e. use `%matplotlib qt` before viewing 3D objects. To get Mayavi working with qt, set the following two environment variables:

    QT_API=pyqt
    ETS_TOOLKIT=qt4
