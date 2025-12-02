First make sure that your .bashrc is updated:
```bash
# .bashrc

# User specific aliases and functions

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

alias rm='rm -i'
alias mv='mv -i'
alias cp='cp -i'
alias lh='ls -l -h'
alias ll='ls -l '
alias compilenode="srun --partition=general --constraint=ib --mem=80gb --nodes=1     --ntasks-per-node=1 --cpus-per-task=4 --time=3:00:00 --pty /bin/bash"
module load gcc/13.3.0-xp3epyt
module load openmpi/5.0.5-ib
export PATH=.:$HOME/.local/bin:$PATH
```
If needed `source ~/.bashrc`
Start by login to a compilenode
```
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
```
```
bash Miniforge3-$(uname)-$(uname -m).sh
```
Enter `yes`, then `opt-d2/miniconda`, then `no`

```
source ~/opt-d2/miniconda/bin/activate
```
```
conda env config vars set OMP_NUM_THREADS=1
conda env config vars set NUMEXPR_MAX_THREADS=1
```
```
which python3
which pip3
```
```
pip3 install numpy==1.26.0
```
```
cd ~/opt-d2
```
```
wget http://www.fftw.org/fftw-3.3.10.tar.gz
tar xzvf fftw-3.3.10.tar.gz
cd fftw-3.3.10
```
```
./configure --prefix=$HOME/opt-d2/local CC=mpicc CXX=mpicxx F77=mpif90 MPICC=mpicc MPICXX=mpicxx --enable-shared --enable-mpi --enable-openmp --enable-threads
```
```
make
make install
```
```
cd ..
wget --content-disposition --no-check-certificate https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.12/hdf5-1.12.1/src/hdf5-1.12.1.tar.bz2
tar xvf hdf5-1.12.1.tar.bz2
cd hdf5-1.12.1/
```
```
./configure --prefix=$HOME/opt-d2/local CC=mpicc CXX=mpicxx F77=mpif90 MPICC=mpicc MPICXX=mpicxx --enable-shared --enable-parallel
```
```
make
make install
```
```
cd ..
git clone https://github.com/h5py/h5py.git
cd h5py
```
```
export CC=mpicc
export HDF5_MPI="ON"
export HDF5_DIR=$HOME/opt-d2/local
export LD_LIBRARY_PATH=$HOME/opt-d2/local/:$LD_LIBRARY_PATH
export FFTW_PATH=$HOME/opt-d2/local
export MPI_PATH=/gpfs1/sw/rh9/pkgs/stacks/gcc/13.3.0/openmpi/5.0.5-ib/
CC=mpicc pip3 install mpi4py==3.1.6
```
```
pip3 install --no-binary=h5py h5py
```
```
CC=mpicc pip3 install --no-cache http://github.com/dedalusproject/dedalus/zipball/v2_master/
```

```bash
#!/bin/bash
#SBATCH --partition=general
#SBATCH --constraint=ib
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=64
#SBATCH --time=3:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --job-name=KolmoOB
#SBATCH --output=output.dat
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ydubief@uvm.edu

source ~/.bashrc
source ~/opt-d2/miniconda/bin/activate

cd /gpfs1/home/y/d/ydubief/Simulations/dedalus/2D/Kolmo/Oldroyd-B
mpirun python3 drive_kolmogorov2D.py
```