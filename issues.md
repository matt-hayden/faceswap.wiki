i don't see a way to add issues, so i'm doing it here

```
> ./faceswap.py ~/x?.jpg
Traceback (most recent call last):
  File "./faceswap.py", line 8, in <module>
    from . import *		# some constants are moved into __init__.py
ValueError: Attempted relative import in non-package
> python --version
Python 2.7.12
```

how is this intended to run ?

It's a standalone Python package that can be installed with pip. It's not slick enough to automatically /do/ that, but please see the README for the manual steps necessary to install it on your system without colliding with your other Python work.