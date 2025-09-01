# **Object Detection for Autonomous Driving**

This project is a Jupyter Notebook (Object-detection-for-Autonomous-Driving.ipynb) that demonstrates a car detection application using a pre-trained YOLOv5s model. It includes functions for processing images, running inference, and visualizing the detected cars.

## **Key Features**

* **YOLOv5 Integration**: Utilizes a pre-trained yolov5s model from PyTorch Hub for efficient object detection.  
* **Image Pre-processing**: Includes functions for preparing images for the model.  
* **Post-processing**: Implements core computer vision techniques to refine model predictions:  
  * **YOLO Filter Boxes**: Filters bounding boxes based on a confidence threshold.  
  * **Intersection over Union (IoU)**: A helper function to calculate the overlap between two bounding boxes.  
  * **Non-Max Suppression (NMS)**: Eliminates redundant and overlapping bounding boxes to ensure a single detection per object.  
* **Visualization**: Displays the input image with the final detected bounding boxes and class labels.

## **Prerequisites**

To run this notebook, you will need the following dependencies. You can install them using pip:

* **torch**: The core deep learning framework.  
* **numpy**: For numerical operations.  
* **h5py**: To handle HDF5 files.  
* **matplotlib**: For plotting and visualization.  
* **Pillow (PIL)**: For image processing.  
* **scipy**: For scientific computing utilities.  
* **torchvision**: Provides popular datasets, model architectures, and image transformations.  
* **yolo\_utils.py**: A custom utility file is required for this notebook. It contains functions like read\_classes, read\_anchors, draw\_boxes, etc.

## **How to Use**

1. **Clone the repository**:  
   git clone \[your-repository-url\]  
   cd \[your-repository-name\]

2. **Ensure you have the required files**:  
   * Object-detection-for-Autonomous-Driving.ipynb  
   * yolo\_utils.py (a utility file with helper functions)  
   * A model\_data folder containing:  
     * coco\_classes.txt (list of class names)  
     * yolo\_anchors.txt (anchor box configurations)  
   * An images folder containing the images you want to analyze (e.g., test.jpg).  
3. Run the notebook:  
   Open the Object-detection-for-Autonomous-Driving.ipynb file in a Jupyter environment and run the cells sequentially. The final cells will execute the prediction pipeline on a sample image and display the results.
