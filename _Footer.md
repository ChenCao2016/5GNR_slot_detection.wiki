# Build Cython

python cython_setup.py build_ext --inplace

```python
from setuptools import setup
from Cython.Build import cythonize
import numpy

setup(
    ext_modules = cythonize("sUtility.pyx",annotate=True),
    include_dirs=[numpy.get_include()]
)
```