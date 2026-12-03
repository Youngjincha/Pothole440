# Pothole 440 Dataset

<p align="center">
    <img src="university-of-manitoba-logo.jpg" alt="University of Manitoba" width="320" style="border-radius: 16px; box-shadow: 0 4px 24px rgba(0,0,0,0.15); margin-bottom: 10px;"/>
</p>

<p align="center">
    <b>
        <span style="font-size:1.3em; color:#005DAA;">Department of Civil Engineering</span><br>
        <span style="font-size:1.1em; color:#333;">University of Manitoba</span>
    </b>
</p>

</p>

<p align="center">
    <a href="https://youngjincha.com">youngjincha.com</a>
</p>

---

## Overview

The **Pothole440** Dataset comprises 440 diverse pothole cases developed for simultaneous pixel-wise pothole segmentation and depth prediction from monocular images using 3DPredicNet or other advanced deep learning networks. The dataset contains 440 RGB images divided into training, validation, and test sets. Each RGB image input is accompanied by a corresponding pixel-wise segmentation label and a ground-truth depth map acquired using a high-definition 3D scanner. Further details about the dataset are provided in Ali, R., Saeed, Q. B., Buyukozturk, O., Lee, S., and Cha, Y. (2026), “Monocular Computer Vision-Based Simultaneous Pothole Segmentation and 3-D Volume Prediction Using 3DpredicNet,” IEEE Transactions on Industrial Informatics. **DOI: 10.1109/TII.2026.3706348**

---

## Features

- 🎯 **440 Images**: Captured under varied lighting, weather, and road conditions.
- 🏷️ **Annotations**: Includes **binary segmentation masks** for each pothole.
- 📏 **Depth Maps**: High-resolution depth images acquired using Go!SCAN 3D scanner.
- 📁 **Format**: All images in PNG format.
- 🧩 **Use Cases**: Object detection, semantic segmentation, 3D volume estimation, autonomous driving, and infrastructure monitoring.

---

## Dataset Split

| Split   | Images |
|---------|--------|
| Train   | 350    |
| Val     | 50     |
| Test    | 40     |
| **Total** | **440** |

---

## Dataset Structure

```text
Pothole-440-Dataset/
├── annotations/           # COCO and Pascal VOC annotation files
├── test/
│   ├── depth/             # Depth maps (Go!SCAN)
│   ├── mask/              # Binary masks
│   └── rgb/               # RGB images
├── train/
│   ├── depth/
│   ├── mask/
│   └── rgb/
├── val/
│   ├── depth/
│   ├── mask/
│   └── rgb/
└── README.md
```
Common Questions to the dataset:

1. How can the PNG values be converted into millimetres or centimetres? Is the conversion consistent across all images?

Ans: The 8-bit PNGs are normalized depth maps exported from the processed 3-D scans, so the grey values are relative rather than direct metric readings. They are converted to metric depth by rescaling with the scanned depth range. All images were captured and processed with the same setup (1.5 m camera height, 15° tilt, same scanner workflow), so the conversion is consistent across the dataset. Please also check Figure 12.

2. Do the values represent camera-to-surface distance or pothole depression relative to the pavement?

Ans: The values represent the pothole depression relative to the surrounding pavement surface, taken from the 3-D scan inside the reference frame. They are not camera-to-surface distances. This is why volume is computed as area × mean(depth × mask) in Eq. (16) of the paper.

3. How can measured regions be distinguished from background or filled regions?

Ans: Please use the binary mask. Scan data outside the frame was removed, and small gaps in the scans were filled using Poisson surface reconstruction. The released depth maps are the final filled versions, so filled areas are not flagged separately.

4. Are augmented images of the same original pothole distributed across the training, validation, and test sets?

Ans: Standard data augmentation techniques, including horizontal and vertical flipping, were applied. A total of 400 images were used for model development, with 350 images allocated to training and 50 to validation. All images were resized to 1200 × 800 pixels for both training and validation. An additional 40 images were reserved exclusively for testing.


---

## Getting Started

1. **Clone the repository:**
     ```bash
     git clone https://github.com/QasimBinSaeed1/Pothole-440-Dataset.git
     ```

2. **Explore the data:**
     - RGB images: `rgb/` subfolders in `train/`, `val/`, and `test/`
     - **Binary segmentation masks**: `mask/` subfolders
     - **Depth maps** (Go!SCAN): `depth/` subfolders
     - Annotation files: `annotations/` directory (COCO & Pascal VOC formats)

---

## Example Usage

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('train/rgb/img_001.png')
mask = cv2.imread('train/mask/img_001.png', 0)
depth = cv2.imread('train/depth/img_001.png', -1)

fig, axs = plt.subplots(1, 3, figsize=(15, 5))
axs[0].imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
axs[0].set_title('RGB Image')
axs[1].imshow(mask, cmap='gray')
axs[1].set_title('Binary Mask')
axs[2].imshow(depth, cmap='plasma')
axs[2].set_title('Depth Map')
for ax in axs: ax.axis('off')
plt.tight_layout()
plt.show()
```

---

## License

Permitted use

You may use and modify the code and data in this repository solely for non-commercial academic research. The same conditions apply to modified versions.

Required citation

If your research uses the code, data, or any modified version, you must cite the relevant original articles listed below in any resulting publications, preprints, reports, or presentations. If you use a modified version, identify it as an adaptation and credit the original authors.

Restrictions

Selling, reselling, and other commercial uses are prohibited.

Sharing, reposting, or otherwise redistributing the code or data, in whole or in part, is prohibited. This includes modified versions and is subject to the rights granted under GitHub’s Terms of Service.

Claiming authorship of the original code or data, or presenting an adaptation as entirely your own work, is prohibited.

Original articles to cite

---

## Citation

If you use this dataset in your research, please cite:

```bibtex
@ARTICLE{11599859,
  author={Rahmat Ali,  Qasim Bin Saeed, Oral Buyukozturk, SangHyun Lee, and YoungJin Cha},
  journal={IEEE Transactions on Industrial Informatics},
  title={Monocular Computer Vision-Based Simultaneous Pothole Segmentation and 3-D Volume Prediction Using 3DpredicNet},
  year={2026},
  volume={},
  number={},
  pages={1-12},
  keywords={Modeling;Training;Depth measurement;Modules (abstract algebra);Cameras;Convolution;Grounding;Pixel;Accuracy;Shadow mapping;3-D volume prediction;depth map;detection;monocular vision;pothole;quantification;segmentation},
  doi={10.1109/TII.2026.3706348}
}
```
### Related Research

Ali, R., Saeed, Q. B., Buyukozturk, O., Lee, S., & Cha, Y. (2026).**Monocular Computer Vision-Based Simultaneous Pothole Segmentation and 3-D Volume Prediction Using 3DpredicNet.** *IEEE Transactions on Industrial Informatics*, 1–12. [https://doi.org/10.1109/TII.2026.3706348](https://doi.org/10.1109/TII.2026.3706348)

## Contact

For questions or collaborations, please contact [Young.Cha@umanitoba.ca](mailto:Young.Cha@umanitoba.ca).

