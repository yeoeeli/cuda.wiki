### CUDA - TO MAKE MY GPU INTO GOOD USE!

Painful lesson learnt
  - ensure **hardware and software is ready** before even trying to install it!

What did i ran
  - [BERTopic](https://github.com/yeoeeli/nlp_topic_modelling/wiki/2.4_Implementation-(BERTopic))

Hardware (existing computer was kinda noisy while the script was running)
  - a decent Nvidia GPU VRAM - tried with a GTX1060 6GB and almost vomit blood becoz the GPU temp was ranging at 81-84 degree, but VRAM seems to be good level tho it throws an badstallocation error (ie memory error) lol .
  - a decent RAM - tried with a 16gb 1600mhz. lol lol lol. 
  - a ample amount of SSD storage space - tried it with a 256gb (with only 50gb available for use), lol lol lol. 
  - a decent CPU - current on i5 Xeon

Software 
  - Windows 11 (i was on Windows 10 enterprise lol)
  - [CUDA toolkit](https://developer.nvidia.com/cuda-11-8-0-download-archive)
    - **PLEASE INSTALL THE 11.8 VERSION UNLESS YOU WANT TO RUN TENSORFLOW ON CUDA THEN USE 11.2 VERSION**, because [RAPIDS](https://docs.rapids.ai/install) only supports up to 11.8. ONLY INSTALL IT ON THE HOST WINDOWS NOT ON THE UBUNTU!!!!
    - Check [here](https://developer.nvidia.com/cuda-gpus) to see if the GPU is compatible 
    - [CUDA 11.8](https://developer.nvidia.com/cuda-11-8-0-download-archive) with **Driver 520.61.05 or newer**
  - [Ubuntu via WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) - this requires around 40gb of SSD space, and abit complicated. **follow step by step**
    1. run `wsl --install -d Ubuntu-22.04` on windows command line. this will install Ubuntu v22.04
    2. install [miniconda](https://docs.rapids.ai/install#conda) environment in Ubuntu
        - run cmd line: `wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`
        - run cmd line: `bash Miniconda3-latest-Linux-x86_64.sh`
        - use the terminal window to finish installation. Note, we **recommend enabling conda-init**
        - start conda: open a new terminal window, which should now show Conda initialized.
    3. install RAPIDS via Conda, using the [RAPIDS Release Selector](https://docs.rapids.ai/install#selector).
        - BE CAREFUL HERE! - **IF WANNA USE TENSORFLOW, CUDA NEED TO BE IN V11.2**
        - `conda create -n rapids-23.02 -c rapidsai -c conda-forge -c nvidia rapids=23.02 python=3.10 cudatoolkit=11.8 dask-sql jupyterlab`
    4. run RAPIDS via Conda, and deep learning with GPU starts here! :)
        - run in cmd: conda activate rapids-23.02
        - run in cmd: `jupyter lab` OR `jupyter notebook`
        - run in jupyter: import cuda - if no errors, means it is likely that installation is successful :)

Useful commands
  - nvidia-smi - to check how is it going with the GPU card



