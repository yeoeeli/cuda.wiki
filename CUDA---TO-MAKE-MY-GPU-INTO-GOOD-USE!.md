### CUDA - TO MAKE MY GPU INTO GOOD USE!

Painful lesson learnt
  - ensure **hardware and software is ready** before even trying to install it!

What did i ran
  - [BERTopic](https://github.com/yeoeeli/nlp_topic_modelling/wiki/2.4_Implementation-(BERTopic))

Hardware (existing computer was kinda noisy while the script was running)
  - a decent GPU VRAM - tried with a GTX1060 6GB and almost vomit blood becoz the GPU temp was ranging at 81-84 degree, but VRAM seems to be good level tho it throws an badstallocation error (ie memory error) lol .
  - a decent RAM - tried with a 16gb 1600mhz. lol lol lol. 
  - a ample amount of SSD storage space - tried it with a 256gb (with only 50gb available for use), lol lol lol. 
  - a decent CPU - current on i5 Xeon

Software
  - Windows 11 
  - Cuda toolkit
    - **PLEASE INSTALL THE 11.8 VERSION**, because [RAPIDS](https://docs.rapids.ai/install) only supports up to 11.8 
  - Ubuntu via WSL2 - this requires around 40gb of SSD space
    - pls refer below to see how to install! 

