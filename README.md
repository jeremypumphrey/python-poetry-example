# Python example with version locking + SHA–based integrity
## To reduce project supply-chain risk (e.g., registry compromises like the recent Shai-Hulud incident)

### Example using poetry
Install requirements:  
Don't use "brew install poetry" on Mac because of later issues with installing poetry-audit-plugin  
`curl -sSL https://install.python-poetry.org | python -`  
`poetry self add poetry-audit-plugin`  

1) Run `poetry new repo-name` to create a new project directory

2) Use Broad dependencies in `pyproject.toml` only pinned to Major versions using `^`. Human editable, but easiest with `poetry add`  
`poetry add numpy`  
>  dependencies = [  
>    "numpy (>=2.3.5,<3.0.0)">

3) Run `poetry update` to pull in updated versions

4) Run `poetry lock` to create `poetry.lock` with specific version locks and SHA package validation. Never edit manually.  
>version = "2.3.5"  
>python-versions = ">=3.11"  
>files = [  
>    {file = "numpy-2.3.5-cp311-cp311-macosx_10_9_x86_64.whl", hash = "sha256:de5672f4a7b200c15a4127042170a694d4df43c992948f5e1af57f0174beed10"},  

5) Run `poetry audit` to ensure you aren't locked to known vulnerable packages  

6) Commit the `poetry.lock` file
 
7) In CI/CD pipelines run `poetry install --no-dev --no-interaction --no-ansi` or `poetry install --no-root` to do a clean install using only versions (SHA based) and depenedencies from the lockfile

### Example using pip-tools
See https://github.com/jeremypumphrey/python-example
