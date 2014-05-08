## 1. I am new to Python.


### 1. Acquiring dependencies


First, we need to ask Ubuntu to give us the build dependencies for all the Python packages we depend on.

Note that we don't actually install our python dependencies from Ubuntu - just the build dependencies.
This is simply because we need newer versions of the packages than those provided by Ubuntu. We also grab a few other dependencies we need.


    >> sudo apt-get build-dep python-numpy python-scipy python-matplotlib cython python-pil
    >> sudo apt-get install libassimp-dev libglew-dev
    
    
Now we need to install [GLFW3](http://www.glfw.org/index.html). Unfortunately we need to compile this from source - there is no `apt-get` package (`libglfw` is `GLFW2`). Don't worry it's easy - download the code and extract. Say the extracted folder is at `./glfw`, then

    >> sudo apt-get install cmake
    >> cd glfw
    glfw >> mkdir build && cd build
    glfw/build >> cmake -DBUILD_SHARED_LIBS=ON ../
    glfw/build >> make
    glfw/build >> sudo make install
    glfw/build >> sudo ldconfig 
   
note that we need to elect to build the shared libs which is not the default.

  
### 2. Setting up a virtualenv for scientific python

We strongly recommend using a virtualenv to isolate the installation of Menpo's Python code and dependencies. virutalenvwrapper makes this easy

    >> sudo apt-get install virtualenvwrapper
 
Restart a new terminal window and you'll have some new commands available. We can make a virtualenv easily

    >> mkvirutalenv menpo

This will create a folder at `~/.virtualenvs/menpo/` which is **where we will do all of our development**.

Notice the `(menpo)` on the left hand side of the prompt. This reminds us that the menpo virutalenv is active. If we issue the deactivate command

    (menpo) >> deactivate
    >>
    
you see that the prompt goes back to normal. To renable menpo, we just use the `workon` command

    >> workon menpo
    (menpo) >>

If you run

    >> pip list
    
you should see tons of Python packages (they got installed by the `build-dep` command above and you might have other apt-get installed Python packages here too!)

However, if you run the same command when on the `menpo` virutalenv

    (menpo) >> pip list
    
you should see there isn't much at all - this enviroment is isolated from the Ubuntu Python namespace.

Issuing a `pip install` command whilst the `menpo` virtualenv is active will install the python package to `~/.virtualenvs/menpo` as opposed to `/usr/local/`. Note that it **doesn't matter where you are on the filesystem** - just look for the `(menpo)` on the left, that's all that matters.

Let's get going by checking pip and setuptools are up to date

    (menpo) >> pip install --upgrade pip setuptools
    
Next, we can grab the IPython notebook and the most basic scientific tools we want

    (menpo) >> pip install ipython[notebook] numpy cython

And finally we install Menpo itself

    (menpo) >> pip install menpo
