**GOS-ASM** is distributed as standalone Python package with the help of [PyPI](https://pypi.python.org/pypi) platform or [Anaconda Cloud](https://anaconda.org). Installation process is thus very simple and is supported on all major platform, where Python language interpreter is available. 

GOS-ASM installation add an executable script `gos-asm.py` to your `PATH`, and shall be used to run **GOS-ASM**. For more on usage please refer to the corresponding [Usage wiki page]().

 > Note: only Linux and Mac OS were tested with respect to the installation process. If you are considering using GOS-ASM on windows -- please let us know, so we can use your help in testing it out and making available for everyone else.

GOS-ASM supports both Python 2 (2.7) and Python3 (3.5+) out of the box.

Simplest way to install GOs-ASM is by using either `pip` or `conda` package managers. While `pip` comes with you python interpreter, `conda` requires a separate install ([more info on `conda` installation](https://conda.io/docs/)).

### Virtual environment installation
#### Using `pip`
##### Python2.7
```bash
    pip install virtualenv
    virtualenv gos-asm-env
    source gos-asm-env/bin/activate
    pip install gos-asm 
```
##### Python3
```bash
    python -m venv gos-asm-env
    source gos-asm-env/bin/activate
    pip install gos-asm
```

#### Using `conda`
```bash
    conda create -n gos-asm-env
    source activate gos-asm-env
    conda install -c aganezov gos-asm
```

### (GOS-ASM-)MGRA installation
GOS-ASM provides integration with MGRA ancestral genome reconstruction software. For this integration to work, a special version of MGRA has to be installed on you machine. GOS-ASM input configuration files allow to specify MGRA program path in it, but it may be beneficial to have installed MGRA executable added into you `PATH`.
```bash
    git clone --single-branch -b gos-asm https://github.com/compbiol/mgra.git
    cd mgra
    mkdir build && cd build
    cmake ../
    make
```
this will create a `src/mgra/` directory within a newly created `build` directory, with a **`indel_mgra`** executable located in it.

Either copy this executable to any of directories that are already in you `PATH` by simply using the `cp` command, or make sure to provide a full qualifying path to **`indel_mgra`** in the configuration files for GOS-ASM runs.