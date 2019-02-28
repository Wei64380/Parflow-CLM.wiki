# use sbatch to submit the job, here is an example of the job script
1. #!/bin/bash
1. #SBATCH -J Wei_Parflow
1. #SBATCH -n 2
1. #SBATCH --time=24:00:00
1. #SBATCH --export=ALL
1. #SBATCH --mem-per-cpu=1950

1. module purge
1. module load gcc/4.9.4 openmpi/gcc/4.0.0/4.9.4
1. export PARFLOW_DIR=/home/hz48lozy/wqu/parflow2
1. export PATH=$PATH:/home/hz48lozy/wqu/parflow2/bin
1. export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/hz48lozy/wqu/parflow2/lib

1. mpiexec -n 2 $PARFLOW_DIR/bin/parflow LW
