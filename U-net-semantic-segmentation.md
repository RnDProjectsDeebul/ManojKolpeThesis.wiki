# Implementation of the U-Net for semantic segmentation

[Colab link](https://drive.google.com/file/d/1NbP_hM5x3R4WuGLG-Hxkg4NH7ya1l99k/view?usp=sharing)

* Implemented the U-Net
* The architecture of U-Net is as below

`----------------------------------------------------------------`
        `Layer (type)               Output Shape         Param `
`================================================================`
            `Conv2d-1         [-1, 64, 256, 256]           1,792`
              `ReLU-2         [-1, 64, 256, 256]               0`
       `BatchNorm2d-3         [-1, 64, 256, 256]             128`
            `Conv2d-4         [-1, 64, 256, 256]          36,928`
              `ReLU-5         [-1, 64, 256, 256]               0`
       `BatchNorm2d-6         [-1, 64, 256, 256]             128`
         `MaxPool2d-7         [-1, 64, 128, 128]               0`
            `Conv2d-8        [-1, 128, 128, 128]          73,856`
              `ReLU-9        [-1, 128, 128, 128]               0`
      `BatchNorm2d-10        [-1, 128, 128, 128]             256`
           `Conv2d-11        [-1, 128, 128, 128]         147,584`
             `ReLU-12        [-1, 128, 128, 128]               0`
      `BatchNorm2d-13        [-1, 128, 128, 128]             256`
        `MaxPool2d-14          [-1, 128, 64, 64]               0`
           `Conv2d-15          [-1, 256, 64, 64]         295,168`
             `ReLU-16          [-1, 256, 64, 64]               0`
      `BatchNorm2d-17          [-1, 256, 64, 64]             512`
           `Conv2d-18          [-1, 256, 64, 64]         590,080`
             `ReLU-19          [-1, 256, 64, 64]               0`
      `BatchNorm2d-20          [-1, 256, 64, 64]             512`
        `MaxPool2d-21          [-1, 256, 32, 32]               0`
           `Conv2d-22          [-1, 512, 32, 32]       1,180,160`
             `ReLU-23          [-1, 512, 32, 32]               0`
      `BatchNorm2d-24          [-1, 512, 32, 32]           1,024`
           `Conv2d-25          [-1, 512, 32, 32]       2,359,808`
             `ReLU-26          [-1, 512, 32, 32]               0`
      `BatchNorm2d-27          [-1, 512, 32, 32]           1,024`
        `MaxPool2d-28          [-1, 512, 16, 16]               0`
           `Conv2d-29         [-1, 1024, 16, 16]       4,719,616`
             `ReLU-30         [-1, 1024, 16, 16]               0`
      `BatchNorm2d-31         [-1, 1024, 16, 16]           2,048`
           `Conv2d-32         [-1, 1024, 16, 16]       9,438,208`
             `ReLU-33         [-1, 1024, 16, 16]               0`
      `BatchNorm2d-34         [-1, 1024, 16, 16]           2,048`
  `ConvTranspose2d-35          [-1, 512, 32, 32]       4,719,104`
           `Conv2d-36          [-1, 512, 32, 32]       4,719,104`
             `ReLU-37          [-1, 512, 32, 32]               0`
      `BatchNorm2d-38          [-1, 512, 32, 32]           1,024`
           `Conv2d-39          [-1, 512, 32, 32]       2,359,808`
             `ReLU-40          [-1, 512, 32, 32]               0`
      `BatchNorm2d-41          [-1, 512, 32, 32]           1,024`
  `ConvTranspose2d-42          [-1, 256, 64, 64]       1,179,904`
           `Conv2d-43          [-1, 256, 64, 64]       1,179,904`
             `ReLU-44          [-1, 256, 64, 64]               0`
      `BatchNorm2d-45          [-1, 256, 64, 64]             512`
           `Conv2d-46          [-1, 256, 64, 64]         590,080`
             `ReLU-47          [-1, 256, 64, 64]               0`
      `BatchNorm2d-48          [-1, 256, 64, 64]             512`
  `ConvTranspose2d-49        [-1, 128, 128, 128]         295,040`
           `Conv2d-50        [-1, 128, 128, 128]         295,040`
             `ReLU-51        [-1, 128, 128, 128]               0`
      `BatchNorm2d-52        [-1, 128, 128, 128]             256`
           `Conv2d-53        [-1, 128, 128, 128]         147,584`
             `ReLU-54        [-1, 128, 128, 128]               0`
      `BatchNorm2d-55        [-1, 128, 128, 128]             256`
  `ConvTranspose2d-56         [-1, 64, 256, 256]          73,792`
           `Conv2d-57         [-1, 64, 256, 256]          73,792`
             `ReLU-58         [-1, 64, 256, 256]               0`
      `BatchNorm2d-59         [-1, 64, 256, 256]             128`
           `Conv2d-60         [-1, 64, 256, 256]          36,928`
             `ReLU-61         [-1, 64, 256, 256]               0`
      `BatchNorm2d-62         [-1, 64, 256, 256]             128`
           `Conv2d-63         [-1, 10, 256, 256]           5,770`
`================================================================`
`Total params: 34,530,826`
`Trainable params: 34,530,826`
`Non-trainable params: 0`
`----------------------------------------------------------------`
`Input size (MB): 0.75`
`Forward/backward pass size (MB): 812.00`
`Params size (MB): 131.72`
`Estimated Total Size (MB): 944.47`
`----------------------------------------------------------------`

The model is trained on the cityscape dataset.
batch_size = 16
epochs = 10
lr = 0.01
Adam optimizer
CrossEntropyLoss()

Step loss and epoch losses
![image](https://user-images.githubusercontent.com/15636057/173555177-f284b23b-c187-4c38-a178-1f54ea2b8803.png)

![image](https://user-images.githubusercontent.com/15636057/173555348-551b4150-a02f-413d-be41-f10de93fc2c6.png)
