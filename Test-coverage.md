## Libraries
The [unittest](https://docs.python.org/3/library/unittest.html) library is used for testing, and the [coverage](https://coverage.readthedocs.io/) library is used for checking test coverage.

## Tests
```bash
python -m unittest discover -s tests/
```

## Coverage
If you want to add other python source files to the coverage, you should change the "source" option in the [pyproject.toml](https://github.com/Pe4enIks/SRGB/blob/main/pyproject.toml) file.
```bash
coverage run
```
or
```bash
python -m coverage run --source api,kaggle,metric,model,optimization,train,ui,utils -m unittest discover -s tests/
```

## Coverage report
Get coverage report in command line.
```bash
coverage report
```
or
```bash
python -m coverage report --show-missing
```

Get html coverage report.
```bash
coverage html && open html_coverage/index.html
```
or
```bash
python -m coverage html --directory html_coverage && open html_coverage/index.html
```