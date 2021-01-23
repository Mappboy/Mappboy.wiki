## Data Science 🔬

### Installing Pandas/Holoviews in Python 3.9 on a Mac

Here's my full workflow
```shell
# Create virtualenv
# As at 23-01-2021 Python 3.9 is failing with llvm issues https://github.com/numba/llvmlite/issues/669
pyenv virtualenv 3.8.3 <name_of_env>
pyenv activate <name_of_env>

pip install poetry
# Run usual poetry setup
poetry init
poetry add Cython numexpr bottleneckpyviz holoviews[all] bokeh pytest black jupyter
```