# Fugaku specific instructions

## Miniconda

### Installing

```
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
bash Miniconda3-latest-Linux-aarch64.sh -b -u -p $PREFIX
```

```
conda activate $TADASHI_REPO/.venv
```

## MPI4Py

### Installing

```
env MPICC=mpifcc pip install mpi4py --no-cache-dir --no-binary mpi4py
```

### Running

```
conda activate $TADASHI_REPO/.venv
export LD_PRELOAD=/usr/lib/FJSVtcs/ple/lib64/libpmix.so
mpirun -n 1 python mpi_mini.py
```

where `mpi_mini.py` is

```
#!/bin/env python

from mpi4py.futures import MPIPoolExecutor, as_completed
import socket

def main():
    print(socket.gethostname())
    with MPIPoolExecutor(max_workers=3) as executor:
        futures = [executor.submit(socket.gethostname) for i in range(3)]
    for f in as_completed(futures):
        print(f"{f=} {f.result(5)=}")

if __name__ == "__main__":
    main()
```
