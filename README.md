# Smart Waste Classifier

A final-year computer vision project that uses a frozen MobileNetV2 backbone and a trained classification head to recognize cardboard, glass, metal, paper, plastic, and trash.

## Reproduce the notebook

1. Open [Final_year_project.ipynb](Final_year_project.ipynb) in Google Colab.
2. Upload the garbage classification dataset archive used by the notebook. Its extraction cell expects `/content/archive 2.zip`. Update that path if your archive has a different name.
3. Confirm that the extracted directory contains the six class folders, then point `data_path` at it and run the training cells.
4. Inspect the accuracy and loss plots. Use the final prediction cells to try a sample image after setting its local path.

## Results and limitations

The original README reported approximately 99% training accuracy and 73% validation accuracy. The notebook uses a 20% validation split. The gap suggests overfitting, and validation results should be reported separately from performance on a held-out test set. A confusion matrix and per-class results would show where to focus the next iteration.

The notebook saves the trained model as `waste_classifier_cnn.h5` in the runtime after training.
