# Understanding and Debugging Copyable

Menpo has a very simple `Copyable` interface. Inheriting from this gives objects an efficient `.copy()` method that is much faster than calling for small objects `copy.deepcopy()` as it avoids some reference-loop checks that the standard library has to do. 

We are safe doing this as, as a design decision in menpo we avoid having two objects strongly link to each other. This means we never use Python's garbage collection, which keeps our memory usage nice and predictable (completely based on reference counting) and that we can have this nice fast copy interface for primitives that frequently only exist transitively (like `PointCloud` and `SimilarityTransform`).

If you want to understand better what is happening in the Copyable interface, try adapting the code in [menpo/base.py](https://github.com/menpo/menpo/blob/master/menpo/base.py) as follows:
```py
# To debug the Copyable interface, we track which objects have a copy() method
# but aren't Copyable ('alien' copies `np.ndarray` principally) and those 
# without .copy() ('non' copies).
# Then we can call `print_copyable_log()` to see exactly what types have been
# skipped in copying and why.
from collections import defaultdict
alien_copies = defaultdict(set)
non_copies = defaultdict(set)


def print_copyable_log():
    print('Has .copy() but not Copyable:')
    for k, v in alien_copies.items():
        print('  {:15}|  {}'.format(k, ', '.join(v)))
    print('\nNo .copy() (shallow copied):')
    for k, v in non_copies.items():
        print('  {:15}|  {}'.format(k, ', '.join(v)))


class Copyable(object):
    """
    Efficient copying of classes containing numpy arrays.
    Interface that provides a single method for copying classes very
    efficiently.
    """

    def copy(self):
        r"""
        Generate an efficient copy of this object.
        Note that Numpy arrays and other :map:`Copyable` objects on ``self``
        will be deeply copied. Dictionaries and sets will be shallow copied,
        and everything else will be assigned (no copy will be made).
        Classes that store state other than numpy arrays and immutable types
        should overwrite this method to ensure all state is copied.
        Returns
        -------
        ``type(self)``
            A copy of this object
        """
        print('copy called on {}'.format(type(self).__name__))
        new = self.__class__.__new__(self.__class__)
        for k, v in self.__dict__.items():
            try:
                new.__dict__[k] = v.copy()
                if not isinstance(v, Copyable):
                    alien_copies[type(v).__name__].add(type(self).__name__)
            except AttributeError:
                new.__dict__[k] = v
                non_copies[type(v).__name__].add(type(self).__name__)
        return new
```