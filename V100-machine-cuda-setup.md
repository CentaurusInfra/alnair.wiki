## Current software versions already installed on our setup
Nvidia driver: 510.39.01<br>
CUDA Toolkit: CUDA 11.4

## Per user setup
In order to use the CUDA toolkit, each user simply needs to add the following to his/her .profile or .bashrc:

>export CUDA_HOME=/usr/local/cuda<br>
PATH="$PATH:${CUDA_HOME}/bin"<br>
export LD_LIBRARY_PATH="${CUDA_HOME}/lib64"

