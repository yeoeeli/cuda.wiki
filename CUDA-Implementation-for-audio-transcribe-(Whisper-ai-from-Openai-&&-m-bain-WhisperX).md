### Perform audio transcribe using openai Whisper ai to transcribe audio to text

**Installation required (in this sequence)**
  - Python 3.10
  - Chocolatey package manager (run powershell.exe as adminstrator)
    - https://chocolatey.org/install
    - Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
    - `choco install ffmpeg` (ffmpeg is used for audio and video files)
  - CUDA toolkit 11.8 https://developer.nvidia.com/cuda-11-8-0-download-archive
  - pytorch (ensure the version is compatible with the CUDA toolkit that is installed) https://pytorch.org/get-started/locally/
    - ![image](https://github.com/yeoeeli/cuda/assets/129024049/849ce5e4-a8ad-4fa8-89f7-0842d2c84154)


**Reference**
  - installation of whisper ai https://www.youtube.com/watch?v=ABFqbY_rmEk&t=516s
  - how to use whisper ai using CUDA https://www.youtube.com/watch?v=q8Q8CCDdSKo
  - debugging tips if cannot detect cuda https://github.com/openai/whisper/discussions/47

**How to use**

![image](https://github.com/yeoeeli/cuda/assets/129024049/f1081981-d568-4924-b23a-a92210d4b4f2)


# Using WhisperX for speaker diarization
Installation
  - ensure lightning-fabric 2.0.2 is installed 
  - ensure cmd is ran as administrator (becoz they need to write in the speechbrain models into .cache folder in Users (under Admin) directory

Sample code command in cmd
  - `whisperx few_good_men.wav --language en --model large-v2 --device cuda --diarize --hf_token 'tokenstring'`

![image](https://github.com/yeoeeli/cuda/assets/129024049/3ead269a-097a-4b56-9326-1eb5a3574e7a)
![image](https://github.com/yeoeeli/cuda/assets/129024049/c1f6a4bd-1252-4be3-82a1-ec4a726fd9a4)

