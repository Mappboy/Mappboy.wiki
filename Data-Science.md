## Data Science 🔬

### Installing Pandas/Holoviews in Python 3.9 on a Mac

Here's my full workflow
```shell
# Create virtualenv
pyenv virtualenv 3.9.1 <name_of_env>
pyenv activate <name_of_env>

pip install Cython
pip install numexpr bottleneck
pip install pyviz holoviews bokeh

```