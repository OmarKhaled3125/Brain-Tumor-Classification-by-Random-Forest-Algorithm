# Brain Tumor Classification - Machine Learning Project

This project uses a Random Forest Classifier to classify brain tumor MRI images into four categories: glioma, meningioma, notumor, and pituitary.

## Project Structure

```
brain_tumor_predictions.xlsx
Machine Learning project 2025 - Brain Tumor Classification.pdf
Machine Learning project 2025 - Brain Tumor Classification.pptx
ML project.ipynb
Brain Tumor MRI Dataset/
    Testing/
        brain_tumor_predictions.xlsx
        glioma/
        meningioma/
        notumor/
        pituitary/
        randomtest/
    Training/
        glioma/
        meningioma/
        notumor/
        pituitary/
```

## Requirements

- Python 3.7+
- OpenCV (`cv2`)
- NumPy
- Pandas
- Matplotlib
- scikit-learn

Install dependencies with:

```sh
pip install opencv-python numpy pandas matplotlib scikit-learn
```

## How to Run

1. **Dataset Preparation**  
   Place your MRI images in the appropriate folders under `Brain Tumor MRI Dataset/Training/` and `Brain Tumor MRI Dataset/Testing/randomtest/`.

2. **Run the Notebook**  
   Open [`ML project.ipynb`](ML%20project.ipynb) in Jupyter Notebook or VS Code.

3. **Train and Predict**  
   - The notebook reads and processes training images.
   - Trains a Random Forest model.
   - Predicts tumor types for images in `Testing/randomtest/`.
   - Shows predictions and saves results to an Excel file.

4. **Results**  
   - Predictions are saved in [`Brain Tumor MRI Dataset/Testing/brain_tumor_predictions.xlsx`](Brain%20Tumor%20MRI%20Dataset/Testing/brain_tumor_predictions.xlsx).

## Notes

- Make sure the image folders and paths match those in the notebook.
- The notebook visualizes each test image with its predicted label.
- The output Excel file contains the filename and predicted tumor type for each test image.

## License

For academic use only.
