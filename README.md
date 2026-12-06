markdown
# Image Classification with Pre-Trained ResNet50

A Python and TensorFlow project that uses a pre-trained **ResNet50** Convolutional Neural Network (CNN) to automatically classify batches of local images across 1,000 ImageNet object categories.

## Features
* **Transfer Learning:** Uses Keras's built-in `ResNet50` model pre-trained on the ImageNet dataset.
* **Batch Processing:** Automatically scans a target directory for image files using `glob`.
* **Visual & Text Output:** Displays each processed image inline alongside its top 3 predicted labels and confidence percentages.

## Prerequisites
* Python 3.8+
* Jupyter Notebook
* TensorFlow, NumPy, Matplotlib, Pillow

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd resnet50-image-classifier
   ```

2. **Install required dependencies:**
   ```bash
   pip install tensorflow numpy matplotlib pillow notebook
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

## Usage
1. Open the Jupyter Notebook file (`.ipynb`).
2. Create a folder named `images` in the same directory as the notebook and place your `.jpg` images inside it (or update `folder_path` in Cell 3 to point to your local image directory):
   ```python
   folder_path = "images"
   ```
3. Run all cells (`Run` > `Run All Cells`) to view the classification results.

## Example Output
```text
Image: sample_dog.jpg
golden_retriever: 88.45%
Labrador_retriever: 9.12%
cocker_spaniel: 1.04%
-------------------------
```
