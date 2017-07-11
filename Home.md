# Some information about publishing library to PyPi.

**[Best guide 👍 ](https://packaging.python.org/guides/migrating-to-pypi-org/#uploading)**

* Use `twine upload dist/*` instead of `python setup.py upload`. *Note, that `python setup.py sdist` is mandatory.*
* Move `.pypirc` to your home dir, not in `/` or project dir.

for testing: https://test.pypi.org/legacy/