Based off this [guide](http://conda.pydata.org/docs/build_tutorials/pkgs.html), expanded and condensed.

For a little script that does this, see [condapure.sh](https://gist.github.com/jabooth/7c5df9f54cbd5e7c0c8b).

To build package `foo` from PyPI for all platforms, Python 2/3:

```
1. Create skeleton at ./foo:
conda skeleton pypi foo

2. Build, yielding a tar.gz (path reported):
conda build --python 2.7 ./foo   

3. Create all 2.7 platform variants from this tar.gz, outputting to ./out_27       
conda convert --platform all /path/reported/foo-0.1.2-py27_0.tar.bz2 -o ./out_27

4. Upload all individual Python 2.7 builds to anaconda.org
cd ./out_27
conda server upload -u menpo ./win-32/foo-0.1.2-py27_0.tar.bz2
conda server upload -u menpo ./win-64/foo-0.1.2-py27_0.tar.bz2
conda server upload -u menpo ./osx-64/foo-0.1.2-py27_0.tar.bz2
conda server upload -u menpo ./linux-32/foo-0.1.2-py27_0.tar.bz2
conda server upload -u menpo ./linux-64/foo-0.1.2-py27_0.tar.bz2
cd ..

5. Create Python 3.4 varient:
conda build --python 3.4 ./foo

6. Create all 3.4 platform variants from this tar.gz, outputting to ./out_34       
conda convert --platform all /path/reported/foo-0.1.2-py34_0.tar.bz2 -o ./out_34

47. Upload all individual Python 3.4 builds to anaconda.org
cd ./out_34
conda server upload -u menpo ./win-32/foo-0.1.2-py34_0.tar.bz2
conda server upload -u menpo ./win-64/foo-0.1.2-py34_0.tar.bz2
conda server upload -u menpo ./osx-64/foo-0.1.2-py34_0.tar.bz2
conda server upload -u menpo ./linux-32/foo-0.1.2-py34_0.tar.bz2
conda server upload -u menpo ./linux-64/foo-0.1.2-py34_0.tar.bz2
```