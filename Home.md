Welcome to the PufferDrive wiki!

## Rendering On NYU's HPC

The easiest way to render on NYU's HPC is to run through a Singularity image which already has Xvfb installed (this way you don't have to figure out how to install it with conda or other means).

[This doc explains how to run through a singualrity image](https://github.com/Emerge-Lab/gpudrive/wiki/Guide-to-GPUDrive-setup-on-NYU-HPC)

The Singularity image _/scratch/work/public/singularity/cuda12.2.2-cudnn8.9.4-devel-ubuntu22.04.3.sif_ has Xvfb installed, so you can generate videos/gifs for rendering. 