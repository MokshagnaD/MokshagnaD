[← Profile](../README.md) · [Source code](https://github.com/MokshagnaD/3D-Skull-Reconstruction) · [Training history](https://github.com/MokshagnaD/3D-Skull-Reconstruction/blob/main/training_history.json)

# From CT volumes to a 3D skull mesh

I trained a 3D Attention U-Net to identify skull voxels in CT scans. The reconstruction step turns that predicted volume into a surface that can be opened in an STL viewer.

## How the reconstruction works

1. **Prepare the volume.** The [data loader](https://github.com/MokshagnaD/3D-Skull-Reconstruction/blob/main/dataset.py) resizes each scan and mask to 64 × 128 × 128 voxels. It uses linear interpolation for scan intensities and nearest-neighbor interpolation to preserve mask labels.
2. **Predict a mask.** The [network](https://github.com/MokshagnaD/3D-Skull-Reconstruction/blob/main/model.py) learns from neighboring slices together. Channel attention adjusts the weight of each feature map. A threshold of 0.5 converts the output into a binary mask.
3. **Build the mesh.** The [reconstruction script](https://github.com/MokshagnaD/3D-Skull-Reconstruction/blob/main/test.py) restores the original array dimensions, keeps the largest connected component and smooths the mask. Marching cubes extracts the surface for STL export.

## What changed during training

Dice measures how closely a predicted mask overlaps its reference mask. A score of 1 means a perfect match. The [training loop](https://github.com/MokshagnaD/3D-Skull-Reconstruction/blob/main/train.py) calculates it for each validation volume and averages the scores.

<img src="../assets/segmentation.svg" width="480" alt="Validation Dice rose quickly in the first few epochs, then stayed close to 0.95.">

| Epoch | Validation Dice |
| ---: | ---: |
| 1 | 0.8069 |
| 5 | 0.9257 |
| 10 | 0.9461 |
| 25 | 0.9514 |
| 49 | 0.9545 |
| 50 | 0.9524 |

Most of the improvement came in the first ten epochs. The highest score occurred at epoch 49, one epoch before training ended.

## What the score measures

The validation score measures overlap with weakly supervised masks before mesh cleanup. It leaves open how well the final surface preserves thin structures and physical dimensions. A separate comparison against expert-reviewed reference surfaces would be needed to evaluate those properties.
