Our documentation is built using [Spinx](http://sphinx-doc.org/) with the [numpydoc](https://pypi.python.org/pypi/numpydoc/0.4) plugin and our own small plugin - [sphinx-map-xrefrole](https://github.com/menpo/sphinx-map-xrefrole). All are acquired through pip. Assuming you are inside the top level of the Menpo repository:

    $ cd docs
    $ pip install -r requirements.txt
    
To build the documentation, simply ensure you are inside the docs folder and run make:

    $ make
    
This will then output a set of HTML documentation pages within the `_build/html` directory. Make will attempt to detect when files are changed so that you can avoid doing a complete recompile when editing the RST files. However, you may need to clean the old files to make some changes go through. To do this, run make clean:

    $ make clean
    
### Numpydoc
Numpydoc was designed by the NumPy team to be both highly legible in both the terminal and once rendered into HTML. It has the additional benefit that you can check the numpy docs for examples of good practice. For a guide of how to use this documentation class, see the [numpy repo](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt).

### Class Mapping
We use a small extension that automatically 'prettifies' our linking scheme. Any reference that was previously of the verbose form [menpo.image.base.Image](#) will be rewritten in a pretty form as [Image](#). To use it inside the documentaton, the syntax is:

    :map:`Image`
 
then, inside the ``docs`` folder there is a Python file called ``xref_map.py``. This maps this shorthand to the proper linking scheme for Sphinx. The syntax is to add a new dictionary key mapping the shorthand name to a tuple which specifies the type of object and its absolute Package location. For example:

    xref_map = {'Image': ('class', 'menpo.image.base.Image')}
