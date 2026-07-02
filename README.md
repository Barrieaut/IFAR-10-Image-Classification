# CIFAR-10 Image Classification

This project uses a simple neural network to sort images into 10 different categories. We built and trained this model using TensorFlow and Keras.

## Dataset
We use the CIFAR-10 dataset from this link: [https://toronto.edu](https://toronto.edu)
* **Images:** 60,000 small colour photos.
* **Size:** 32x32 pixels.
* **Categories:** 10 types (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck).

## Code Steps
1. **Load Data:** Downloads the dataset using TensorFlow.
2. **Visualize:** Shows 10 sample photos to understand the dataset.
3. **Preprocess:** Changes pixel numbers to a 0-1 scale so the model learns faster.
4. **Train:** Trains a basic model and a larger, improved model for 10 epochs.
5. **Evaluate:** Creates a graph of the results, a scoring report, and a confusion matrix.

## Required Python Libraries
To run the code, you need these tools installed:
```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn
```

## How to Run

### In Google Colab (Easiest)
1. Open [Google Colab](https://google.com).
2. Create a new notebook.
3. Copy and paste the Python code into a cell.
4. Press the **Play** button to run the code.

### On Your Computer
1. Clone this repository to your computer.
2. Run the main script file using your terminal:
```bash
python main.py
```

## Output Files
The code saves three pictures to your project folder:
* `sample_images.png` - Examples of the photos.
* `performance_curves.png` - Line charts showing accuracy and loss during training.
* `confusion_matrix.png` - A grid showing which classes the model gets confused on.
