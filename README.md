# Benchmarking YOLO-based deep learning models for automated detection of root nodules in common bean (Phaseolus vulgaris L.) var. ICA Quimbaya

This project implements convolutional neural network (CNN)-based object detection models from the YOLO family for the automated detection and 
counting of root nodules in the ICA Quimbaya hybrid common bean variety. The study evaluates and compares three YOLO architectures: YOLOv8n, 
YOLO11n, and YOLO26n, considering their detection accuracy, computational efficiency, and inference performance. The objective is to assess 
their suitability for automated root nodule phenotyping and real-time object detection applications in agricultural systems.

<img width="1609" height="1051" alt="image" src="https://github.com/user-attachments/assets/27ba4750-5d69-4429-a15a-e7ee12c8a6a4" />
<img width="1500" height="973" alt="image" src="https://github.com/user-attachments/assets/93ca1e02-704f-4b60-9fc6-1b41b334d2d3" />
<img width="1499" height="914" alt="image" src="https://github.com/user-attachments/assets/dd057d2d-7713-4997-a657-eaccde601327" />


### Figure 1. Network architectures of (A) YOLOv8n, (B) YOLO11n, and (C) YOLO26n.


### Table 1. Taxonomy of architectural innovations in YOLOv8, YOLOv11n, YOLO26n.

<img width="1421" height="730" alt="image" src="https://github.com/user-attachments/assets/01fdcf2d-a8b9-4286-ada1-51cc020b5ea8" />


## Model Training (YOLOv8n, YOLO11n, YOLO26n)

Following image acquisition, the dataset was compiled and prepared for model development and evaluation. Blurred images and images of roots without visible nodules were excluded from the training and validation subsets, in accordance with the study's objective of detecting and locating root nodules. However, images without visible nodules were retained in the independent test subset to assess false-positive detections. The training and validation subsets comprised 897 images (718 and 179, respectively), distributed using an approximate 80:20 image-level split without grouping by plant or root identity. Consequently, images from the same plant or root could potentially occur in both subsets. In contrast, the test subset was independently established through plant-level splitting, considering the experimental treatments, ensuring that all images from a given plant were exclusively assigned to the test subset. Manual annotation was performed using Roboflow (version 1.4.1), with individual nodules delineated using circular regions of interest to exclude surrounding root tissue. 
Model development and training were conducted in Google Colab using Python (version 3.13.18) and the Ultralytics framework (version 8.4.251). YOLOv8n, YOLO11n, and YOLO26n were trained for 80 epochs using the same predefined hyperparameter configuration (Table 2) and AdamW optimizer. Training and validation loss curves were monitored to assess convergence and potential overfitting. No systematic hyperparameter search or architecture-specific optimization was performed, allowing the three architectures to be compared under standardized training conditions.


### Table 2. Training configuration of the YOLOv8, YOLO11n, and YOLO26n models.

<img width="1424" height="801" alt="image" src="https://github.com/user-attachments/assets/ac19e493-d016-4579-916e-289929b8c5af" />

Table 3 provides a comparative overview of the YOLOv8n, YOLO11n, and YOLO26 architectures in terms of input image size, network depth (number of layers), number of parameters, and computational complexity (GFLOPs). These metrics characterize the structural complexity and computational requirements of each model, providing a basis for assessing their relative efficiency and suitability for image-based root nodule detection.

### Table 3. Computational complexity of the YOLOv8n, YOLO11n, and YOLO26 models.

<img width="1424" height="269" alt="image" src="https://github.com/user-attachments/assets/60777db7-5429-484b-bc5b-d0a79f01427a" />

The comparative performance of the evaluated architectures was assessed using the validation dataset. The analysis included metrics related to detection accuracy, computational efficiency, and inference performance, allowing a comprehensive assessment of YOLOv8n, YOLO11n, and YOLO26n for root nodule identification in the ICA Quimbaya hybrid variety.

### Table 4. YOLOv8n, YOLO11n, and YOLO26n performance on the validation set.

<img width="1422" height="278" alt="image" src="https://github.com/user-attachments/assets/c88f5169-e302-4f33-8d86-cd18d49bc934" />

The models’ inferences presented in Figure 2 provide a qualitative comparison of the evaluated detection performance under varying visual conditions. They illustrate how well the models identify root nodules across images that differ in object density, spatial distribution, morphology, and background complexity. Qualitative inspection of these examples indicates that the proposed architecture maintains consistent localization of densely clustered nodules, whereas baseline detectors tend to merge adjacent instances or miss smaller nodules located near the root periphery.

<img width="1308" height="608" alt="image" src="https://github.com/user-attachments/assets/095c4a64-5461-478d-9182-8d86ab4dc6d0" />

### Figure 6. Inference results obtained using images from the validation set for (A) YOLOv8n. (B) YOLO11n and (C) YOLO26n Models.















