# Image Classification for a City Dog Show

## Project Overview

This project uses a pre-trained image classifier to identify whether an image contains a dog and, if so, determine its breed.

The project simulates a citywide dog show registration process where participants submit images of their dogs along with their registration information. Since some participants may attempt to register pets that are not dogs, an image classifier is used to verify the submitted images.

The main focus of this project is to develop Python programming skills by applying an existing image classifier rather than building a machine learning model from scratch.

## Project Objectives

- Use Python to process and classify a collection of images.
- Compare three pre-trained Convolutional Neural Network (CNN) architectures.
- Determine which architecture performs best at distinguishing dogs from non-dogs.
- Evaluate how accurately the best-performing architecture identifies dog breeds.
- Measure and compare the execution time of each classification algorithm.
- Analyse the trade-offs between classification accuracy and processing time.

## CNN Architectures

The project evaluates three pre-trained CNN architectures:

| Architecture | Description |
|---|---|
| AlexNet | A CNN architecture used for image recognition and classification. |
| VGG | A deep CNN architecture that uses multiple convolutional layers. |
| ResNet | A deep CNN architecture that uses residual connections. |

The classification function and pre-trained models are provided through `classifier.py`.

## Technologies Used

- Python
- Convolutional Neural Networks (CNNs)
- AlexNet
- VGG
- ResNet
- Python standard libraries

## Project Structure

```text
image-classification/
│
├── README.md
│
└── data/
    ├── classifier.py
    ├── test_classifier.py
    ├── check_images.py
    ├── get_input_args.py
    ├── get_pet_labels.py
    ├── classify_images.py
    ├── adjust_results4_isadog.py
    ├── calculates_results_stats.py
    ├── print_results.py
    ├── dognames.txt
    ├── pet_images/
    └── uploaded_images/
```

## How It Works

1. **Image Input:** The program reads images from the provided image directories.
2. **Image Classification:** Each image is passed to the pre-trained classifier.
3. **Dog Identification:** The program determines whether the image contains a dog.
4. **Breed Classification:** Images identified as dogs are evaluated for breed classification accuracy.
5. **Performance Evaluation:** The results from AlexNet, VGG and ResNet are compared.
6. **Execution Time:** The runtime of each architecture is measured to evaluate processing efficiency.

## Evaluation Criteria

The architectures are evaluated using three main criteria:

- **Dog Classification Accuracy:** How accurately each architecture distinguishes dogs from non-dogs.
- **Dog Breed Accuracy:** How accurately each architecture identifies the correct dog breed.
- **Runtime:** How long each architecture takes to classify the images.

The results help identify the most suitable architecture based on the balance between classification accuracy and processing time.

## Running the Project

Navigate to the project directory and run:

```bash
cd data
python check_images.py
```

## Key Learning Outcomes

Through this project, I gained practical experience with:

- Working with existing Python modules and functions.
- Importing and using pre-built classification tools.
- Processing files and directories using Python.
- Working with dictionaries, lists and string manipulation.
- Implementing conditional statements and loops.
- Measuring program execution time.
- Evaluating algorithm performance using accuracy metrics.
- Comparing different approaches to solving a programming problem.

## Acknowledgements

This project was completed as part of the Udacity AI Programming with Python coursework.

The image classification function and pre-trained CNN models were provided as part of the project. The focus was on applying Python programming concepts to use and evaluate the existing classifiers.
