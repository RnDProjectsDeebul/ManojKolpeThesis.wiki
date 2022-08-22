Welcome to the ManojKolpeThesis wiki!

## Project Timeline

![Screenshot from 2022-06-14 09-26-49](https://user-images.githubusercontent.com/15636057/173519705-84cc6b35-e744-4ccb-a913-b363eff94c40.png)

* [How to do research](https://www.slideshare.net/iivanoo/20162017-research-in-software-engineering)

Potential paper topics

* Literature review on temporal fusion
* Efficient semantic segmentation with temporal fusion

Literature papers
* Deep multimodal fusion for semantic image segmentation: A survey - https://www.sciencedirect.com/science/article/abs/pii/S0262885620301748

Semantic segmentation dataset
* Cityscapes Dataset - https://github.com/mcordts/cityscapesScripts
* http://www.scan-net.org/
* Mammography dataset 
* NYUv2

The dataset should contain the world, vehicle, and camera coordinates in case of data related to road. But in most cases, the world coordinate is not given.
https://www.mathworks.com/help/driving/ug/coordinate-systems.html

Semantic segmentation dataset with camera poses

* https://rll.berkeley.edu/bigbird/access.html
* Create your own labelled dataset https://towardsdatascience.com/custom-instance-segmentation-training-with-7-lines-of-code-ff340851e99b
* https://www.apeer.com/home/
* https://neptune.ai/blog/image-segmentation

Semantic segmentation dataset with sequence data
* Cityscapes Dataset - https://github.com/mcordts/cityscapesScripts
* ScanNet - https://github.com/ScanNet/ScanNet
* Stanford-2D-3D-Semantic dataset - http://buildingparser.stanford.edu/dataset.html
* Create your own dataset

Semantic segmentation dataset RGBD benchmark
* https://github.com/Yangzhangcst/RGBD-semantic-segmentation

Encoder decoder based semantic segmentation model with pretrained weights
* https://github.com/orsic/swiftnet

Accuracy metric for semantic segmentation
* Class accuracy
* Pixel Accuracy (PA)
* Mean Pixel Accuracy (MPA)
* Mean Intersection over Union (MIoU)
* Frequency Weighted Intersection over Union (FWIoU)

![Screenshot 2022-06-03 at 01 04 51](https://user-images.githubusercontent.com/15636057/172735249-37078940-147d-4445-8abf-2e5e8af0270f.png)
![Screenshot from 2022-07-04 09-43-47](https://user-images.githubusercontent.com/15636057/177107357-749fe561-96d5-415d-b8c3-584b0427bbda.png)

![image](https://user-images.githubusercontent.com/15636057/172735329-b2891c1a-883c-439c-be75-72fd9893b9f1.png)

### Paper+implementation - https://github.com/DeepSceneSeg/SSMA
![Screenshot 2022-06-09 at 01 40 43](https://user-images.githubusercontent.com/15636057/172735362-d056520a-c820-42eb-a2b1-f20e6a1b9430.png)


## Gaussian process
- https://www.cs.ubc.ca/~nando/540-2013/lectures.html
- https://www.youtube.com/watch?v=4vGiHC35j9s&list=PLE6Wd9FR--EdyJ5lbFl8UuGjecvVw66F6&index=8

Test output $k^*$is nothing but the input itself where we want to get the updated values

![image](https://user-images.githubusercontent.com/15636057/178146006-df5f36ea-22cc-47a0-859a-f712203092ba.png)
![image](https://user-images.githubusercontent.com/15636057/178146027-556fedce-b3fa-4919-aeae-d3691757dd5b.png)
![image](https://user-images.githubusercontent.com/15636057/178146070-8a5570a7-c6bb-4ac1-9962-d6a88d9c8b1e.png)

As per the original equation, the mean of the noisy Gaussian regression is given by
 
![image](https://user-images.githubusercontent.com/15636057/178146090-208732f5-1376-4b47-967b-f8f2644df39d.png)

where k star transpose is the test point kernel and x star is the test point, however, in our case, the test point is the input point itself. So we multiply the kernel K by the below equation
![image](https://user-images.githubusercontent.com/15636057/178146229-e381f793-dd84-4eb0-9ded-df13adc88862.png)

The above equation can be solved by framing it as AX=B where B = y and A = (K+sigma2*I)

High-Resolution Image Synthesis with Latent Diffusion Models

1Ludwig Maximilian University of Munich & IWR, Heidelberg University, Germany Runway ML
https://github.com/CompVis/latent-diffusion