# How to run pre-commit hooks
(1) Install pre-commit into your working environment using either:
```
pip install pre-commit
```
>this method is recommended 

or
```
conda install -c conda-forge pre-commit
```

(2) Run pre-commit on all files in the branch by using:
```
pre-commit run --from-ref origin/main --to-ref HEAD
```
>recommended 

or all files in the repository by using:
```
pre-commit run --all-files
```

or a subset of files using wildcards:
```
pre-commit run --files "bin/**/*.py"
```

or a single specific file:
```
pre-commit run --files "bin/visualization/create_1dplot.py"
```