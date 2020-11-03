In this page, we attempt to list known issues that could occur while deploying Lingua Franca and their corresponding known solution.

#### [ProtoNoPacking.lf](https://github.com/icyphy/lingua-franca/blob/master/test/Python/ProtoNoPacking.lf) fails to compile in the Python target.
```
File "xxx/python3.7/site-packages/typing.py", line 1004, in __new__
self._abc_registry = extra._abc_registry
AttributeError: type object 'Callable' has no attribute '_abc_registry'
```
##### All Platforms
This case can arise when the `typing` package is installed in combination with Python 3.7. This can be remedied by:
```
sudo pip3 uninstall typing
```
and
```
pip3 uninstall typing
```