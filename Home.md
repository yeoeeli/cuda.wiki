Welcome to the cuda wiki!

### Check if CUDA is available
`import torch
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(device)`

### Verify CUDA is enabled via cmd
`python -c "import torch; print(\"CUDA enabled:\", torch.cuda.is_available());"`


### Check the utilization of the GPU via cmd or vscode
`nvidia-smi` via cmd OR `!nvidia-smi` in vscode

`nvcc -V` via cmd OR `!nvcc -V` in vscode

*it is OK, if the version displayed in `nvidia-smi` (eg 12.1) is higher than nvcc (eg 11.8). It will still work. nvcc, the CUDA compiler-driver tool that is installed with the CUDA toolkit, will always report the CUDA runtime version that it was built to recognize. It doesn't know anything about what driver version is installed, or even if a GPU driver is installed. 
![image](https://github.com/yeoeeli/cuda/assets/129024049/a1ce10ae-062d-4406-843e-ed6f3166af1a)


