Our documentation is built using [Spinx](http://sphinx-doc.org/) with the [numpydoc](https://pypi.python.org/pypi/numpydoc/0.4) plugin and our own small plugin - [sphinx-map-xrefrole](https://github.com/menpo/sphinx-map-xrefrole). All are acquired through pip:


    >>> pip install sphinx numpydoc sphinxmapxrefrole sphinx_rtd_theme
    
To build the documentation, simply go into the docs folder and run make:

    >>> cd ./docs
    >>> make
    
    
This will then output a set of HTML documentation pages within the `_build/html` directory.

  
### Numpydoc

Numpydoc was designed by the NumPy team to be both highly legible in both the terminal and once rendered into HTML. It has the additional benefit that you can check the numpy docs for examples of good practice. For a guide of how to use this documentation class, see the [numpy repo](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt).