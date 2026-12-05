
# A Few-Shot Point Cloud Classification Method Based on GH-Mamba

**The code will be released upon acceptance of the paper!**

## TODO

- ⏳ Release the model implementation.
- ⏳ Release the experimental configurations and dataset splits.

## Abstract
<p align="justify">
Point cloud object classification is a key technology in 3D visual perception, with widespread applications in autonomous driving, robotic perception, and military reconnaissance. In recent years, deep learning methods have emerged as important approaches to point cloud object classification owing to their strong feature learning capabilities. However, existing deep learning-based point cloud classification models typically rely on large amounts of training data, while point cloud samples of unseen classes are difficult to obtain in practical applications. Consequently, these models struggle to achieve accurate recognition using only a few samples, resulting in degraded classification performance. To address these challenges, this paper proposes a few-shot point cloud classification method based on GH-Mamba. The proposed method enhances point cloud feature representation through dual-branch geometric feature encoding and improves the stability of class prototype representations through hyperbolic prototype calibration, thereby improving classification performance in few-shot scenarios. Experimental results on the ModelNet40 and ScanObjectNN datasets demonstrate that the proposed method achieves competitive classification performance across multiple task settings, with improvements in classification accuracy over existing methods, demonstrating its effectiveness and generalization capability in few-shot point cloud classification tasks.
</p>
<p align="center">
  <img src="./Fig1.png" width="90%">
</p>

<p align="center">
  Overview of the proposed GH-Mamba framework.
</p>
