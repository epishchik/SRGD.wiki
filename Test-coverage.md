## Libraries
The [unittest](https://docs.python.org/3/library/unittest.html) library is used for testing, and the [coverage](https://coverage.readthedocs.io/) library is used for checking test coverage.

## Tests
```bash
python -m unittest discover -s tests/
```

## Coverage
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
python -m coverage report --fail-under 75 --show-missing
```

Get html coverage report.
```bash
coverage html && open html_coverage/index.html
```
or
```bash
python -m coverage html --directory html_coverage && open html_coverage/index.html
```

## Example
<img src="https://github.com/Pe4enIks/SRGB/assets/57502208/8cf54344-d176-46ef-a553-edda50c2c1ec" height="480" />