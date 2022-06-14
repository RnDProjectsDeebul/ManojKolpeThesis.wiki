# Implementation of the U-Net for semantic segmentation

[Colab link](https://drive.google.com/file/d/1NbP_hM5x3R4WuGLG-Hxkg4NH7ya1l99k/view?usp=sharing)

* Implemented the U-Net
* The architecture of U-Net is as below

![image](https://user-images.githubusercontent.com/15636057/173555821-b6c44cb9-238c-4e06-9c7d-bd840bbf0a8e.png)


* The model is trained on the cityscape dataset.
* batch_size = 16
* epochs = 10
* lr = 0.01
* Adam optimizer
* CrossEntropyLoss()

Step loss and epoch losses

![image](https://user-images.githubusercontent.com/15636057/173555177-f284b23b-c187-4c38-a178-1f54ea2b8803.png)

![image](https://user-images.githubusercontent.com/15636057/173555348-551b4150-a02f-413d-be41-f10de93fc2c6.png)

Implemented the Gaussian process in the middle to accommodate the temporal camera pose data

![image](https://user-images.githubusercontent.com/15636057/173556205-9b41e2ca-5c3e-4f12-898c-bb238f7d3c54.png)

