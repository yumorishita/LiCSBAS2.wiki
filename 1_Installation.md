# 1. Installation

## 1.1. Python3 and Required Modules

LiCSBAS2 uses following modules and versions in Python3. Other versions may also work, but not guaranteed.

- python=3.10.16
- astropy=6.1.3
- beautifulsoup4=4.12.3
- gdal=3.6.2
- h5py=3.12.1
- matplotlib=3.7.1
- numpy=1.26.4
- psutil=5.9.0
- requests=2.32.3
- shapely=2.0.6 (optional, only for LiCSBAS_contour.py)
- statsmodels=0.14.4
- cupy (if use GPU)

### Example 1. Using Miniconda and LiCSBAS.yml

Otherwise you can use [Miniconda](https://docs.conda.io/en/latest/miniconda.html) (minimal installer for conda) and [LiCSBAS.yml](https://github.com/yumorishita/LiCSBAS2/blob/master/LiCSBAS.yml) to install only the required modules. After installing Miniconda,

```bash
conda env create -f LiCSBAS.yml
conda activate licsbas2
```

will create and activate an "licsbas2" environment (see also [Managing environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file)). 

### Example 2. Install in existing virtual environment

If you have already created the virtual environment for LiCSBAS2, you can install the required modules using [requirements.txt](https://raw.githubusercontent.com/yumorishita/LiCSBAS2/master/requirements.txt) by:

```
conda install --file requirements.txt
```

### Example 3. Install from Anaconda or Miniconda without being root

To install Anaconda or Miniconda without being root, [pyenv](https://github.com/pyenv/pyenv) is one of the easiest ways. If you are not familiar with configuring the python environment, just run the following commands in bash:

```bash
### Install pyenv and pyenv-virtualenv
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
git clone https://github.com/pyenv/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile
source ~/.bash_profile
### Install miniconda and licsbas environment
pyenv install miniconda3-latest
pyenv shell miniconda3-latest
wget https://raw.githubusercontent.com/yumorishita/LiCSBAS2/master/LiCSBAS.yml
conda env create -f LiCSBAS.yml
pyenv global miniconda3-latest/envs/licsbas2
```

## 1.2. LiCSBAS Module

```bash
cd <your_LiCSBAS_path>
git clone https://github.com/yumorishita/LiCSBAS2.git
```

Then,

```bash
source <your_LiCSBAS_path>/LiCSBAS2/bashrc_LiCSBAS.sh
```

You may add the line above to your ~/.bashrc or ~/.bash_profile.

## 1.3. Check Install

To check if the install is OK or not, run:

```bash
LiCSBAS_check_install.py
```

If `LiCSBAS install is OK` is displayed at the bottom line, the install is OK.