# Computer Vision and AI — ITAI 1378

This course portfolio follows my progression from image fundamentals to modern computer vision models. It includes all completed assignments supplied for the portfolio, with descriptive file names, original notebook outputs, separate result images, written reflections, and documentation for each project.

Assignments 01 and 02 are written research and reflection artifacts. Labs 03 through 08 are computational projects with executable notebooks and saved outputs. The Gnasher Group midterm is a completed proposal; the completed final implementation is linked separately. Its existing folder name is retained to preserve links.

## Course Topics

- Pixels, image matrices, RGB/HSV color models, and grayscale conversion
- Point, neighborhood, histogram, and geometric image operations
- HOG and LBP feature extraction
- SVM and Random Forest classification
- Neural networks and convolutional neural networks with PyTorch
- YOLO11 object detection, instance segmentation, and SAM 2
- Vision Transformers, vision-language models, prompt design, alt text, and reliability audits
- Model evaluation, overfitting, bias, privacy, and safe deployment

## Assignment Index

| # | Assignment | Primary artifact | Focus |
| --- | --- | --- | --- |
| 00 | [GitHub and Colab Foundations](00-GitHub-and-Colab-Foundations/) | Notebook | Markdown, Python cells, Colab, and GitHub workflow |
| 01 | [Computer Vision Applications](01-Computer-Vision-Applications/) | Report | Autonomous security patrol robots |
| 02 | [Pixels and Color Models](02-Pixels-and-Color-Models/) | Reflection | Image matrices, RGB, HSV, and visual storytelling |
| 03 | [Image Processing Fundamentals](03-Image-Processing-Fundamentals/) | Notebook + reflection | OpenCV, Pillow, NumPy, filtering, histograms, and transforms |
| 04 | [Classical ML Face Recognition](04-Classical-ML-Face-Recognition/) | Notebook | HOG/LBP features, SVM, Random Forest, and overfitting |
| 05 | [Neural Network Image Classifier](05-Neural-Network-Image-Classifier/) | Notebook + reflection | Dense-network baseline for Chihuahua vs. Muffin |
| 06 | [CNN: Chihuahua vs. Muffin](06-CNN-Chihuahua-vs-Muffin/) | Notebook + reflection | PyTorch convolution, pooling, training, and evaluation |
| 07 | [Object Detection and Segmentation](07-Object-Detection-and-Segmentation/) | Notebook | YOLO11, YOLO11-seg, SAM 2, IoU, precision, recall, and mAP |
| Lab 08 | [Vision Transformers and VLMs](08-Vision-Transformers-and-VLMs/) | Notebook + embedded reflections | SmolVLM, image patches, visual questions, chart reading, and reliability auditing |
| Midterm | [Gnasher Group Midterm](08-Gnasher-Group-Midterm/) | Completed proposal | EfficientNet-B0 dog-group classifier blueprint |
| Final | [Gnasher Group final implementation](https://github.com/IreneAlexRamos/itai1378-project) | [Notebook](https://github.com/IreneAlexRamos/itai1378-project/blob/main/notebooks/Gnasher_Group_Inference.ipynb), [PDF](https://github.com/IreneAlexRamos/itai1378-project/blob/main/docs/FP_Ramos_Irene_ITAI1378.pdf), [demo](https://drive.google.com/file/d/1uvPSsSBXHVt16BdtcpJZZ5wPZEB4tkhF/view?usp=drive_link) | V2 90.19% top-1 vs. V1 97.14% on 1,050 shared test images; V2 abstained 23 vs. V1 42 |

## Suggested Review Path

For a quick review, begin with the classical ML notebook, continue to the CNN classifier, then review object detection and segmentation, and finish with Lab 08's vision-language model audit. Together they show the clearest progression from hand-designed visual features to learned features and modern pretrained vision models.
