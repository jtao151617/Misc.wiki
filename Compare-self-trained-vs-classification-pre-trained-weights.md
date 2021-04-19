According to paper _Rethinking Pre-training and Self-training_, pre-train benefits diminish with stronger data augmentation and more labeled data, but self-train still can help.

### Experiment setup
ResNet50 backbone trained on ImageNet
* Pytorch pre-train 
* Bowlar-twin self-trained ([here](https://github.com/facebookresearch/barlowtwins)) (epoch=1000, bz=1024)

Dataset

```
```