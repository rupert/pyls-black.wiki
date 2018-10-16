1. Update the `version` in `setup.py`
2. Build the wheel:

   ```shell
   python setup.py sdist bdist_wheel
   ```

3. Upload to the test PyPI:

   ```shell
   twine upload --repository-url https://test.pypi.org/legacy/ dist/*
   ```

   https://test.pypi.org/project/pyls-black/

4. Upload to PyPI:

   ```shell
   twine upload --repository-url https://test.pypi.org/legacy/ dist/*
   ```

   https://pypi.org/project/pyls-black/