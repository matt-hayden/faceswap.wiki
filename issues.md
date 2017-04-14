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