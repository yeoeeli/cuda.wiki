Welcome to the cuda wiki!

### Check if CUDA is available
`import torch
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(device)`

### Verify CUDA is enabled via cmd
`python -c "import torch; print(\"CUDA enabled:\", torch.cuda.is_available());"`
