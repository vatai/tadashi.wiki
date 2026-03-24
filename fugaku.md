# Fugaku specific instructions

## Miniconda

### Installing

`PREFIX` is the target directory where miniconda will be installed.

```sh
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
bash Miniconda3-latest-Linux-aarch64.sh -b -u -p $PREFIX
```

The installer will mess with your `.bashrc` and you'll probably have to add that
to submission scripts too.

### Create a conda the environment

```
conda create -p .venv pip
```

The `-p` stands for `--prefix`, i.e. this create the directory `.venv` (in
contrast to `-n`, `--name`, which creates the environment where miniconda was
installed).

### Activate a conda the environment

```sh
conda activate ./.venv # must start with `./`
```

If `.venv` was created with `-p` (i.e., `--prefix`), then the environment name
MUST start with `./`.

## Tadashi

### Building `third_party`

Just submit `third_party/fsub_install.sh`. This will build PET and ISL and
install them to `third_party/opt`. This probably needs to be only once.

### Building and installing tadashi

First make sure the **conda environment is activated**!

After building PET and ISL as described above, you can just run `pip install .`
in the root of the Tadashi repo, but that takes some time, and if you want to
update often, you probably want to do an **editable install**.

For an **editable install**, you need run `pip install -e .` instead. This means
that edited python files are updated automatically (because they are actually
linked), and to update the cython binary files you need to do a `./setup
build_ext -i` in the repo root (for this to work, you need to run `pip install
-r requirements-dev.txt`).

## MPI4Py

### Installing

```sh
env MPICC=mpifcc pip install mpi4py --no-cache-dir --no-binary mpi4py
```

### Running

```sh
conda activate ./.venv
export LD_PRELOAD=/usr/lib/FJSVtcs/ple/lib64/libpmix.so
mpirun -n 1 python mpi_mini.py
```

where `mpi_mini.py` is

```python
#!/bin/env python

from mpi4py.futures import MPIPoolExecutor, as_completed
import socket
import os

def main():
    print(socket.gethostname())
    max_workers = int(os.environ["PJM_NODE"]) - 1
    with MPIPoolExecutor(max_workers=max_workers) as executor:
        futures = [executor.submit(socket.gethostname) for i in range(3)]
    for f in as_completed(futures):
        print(f"{f=} {f.result(5)=}")

if __name__ == "__main__":
    main()
```

## LLVM

### Sourcing (activating)

```sh
source /home/apps/oss/llvm-v19.1.4/init.sh
```

### Deactivating: a workaround

It is not possible to deactivate, but you can go "one shell deeper" (i.e. just
run `bash` or whatever shell you're using) and source LLVM there. When you don't
need it, you can just exit the shell. You can check how "deep" you are in nested
shell launches by checking `echo $SHLVL` (`1` means your in the top shell, `2`
means your in a nested shell).

Alternatively, you could launch stuff a bash script which starts by sourcing LLVM.

## Example submission script

```sh
cat fsub_mpi_mini.sh
#!/bin/bash
#PJM -g ra000012
#PJM -x PJM_LLIO_GFSCACHE=/vol0004
#PJM -N mpi_mini
#PJM -L rscgrp=small
#PJM -L elapse=00:01:00
#PJM -L node=4
# #PJM --llio localtmp-size=40Gi
#PJM -j -S

# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
MINICONDA_PREFIX=/home/u10039/vatai/opt/miniconda
__conda_setup="$('$MINICONDA_PREFIX/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "$MINICONDA_PREFIX/etc/profile.d/conda.sh" ]; then
        . "$MINICONDA_PREFIX/etc/profile.d/conda.sh"
    else
        export PATH="$MINICONDA_PREFIX/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
conda activate ./.venv
export LD_PRELOAD=/usr/lib/FJSVtcs/ple/lib64/libpmix.so
source /home/apps/oss/llvm-v19.1.4/init.sh
mpirun -n 1 mpi_mini.py
```
