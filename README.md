Project Overview

This project explores the Lottery Ticket Hypothesis, the idea that large neural networks contain sparse subnetworks capable of training to full accuracy when retrained from their original initialization. The study evaluates how pruning ratios affect performance, how winning tickets compare against randomly pruned subnetworks, and whether sparse subnetworks retain meaningful structure. The accompanying report and figures provide a complete analysis of accuracy trends, sparsity patterns, and convergence behaviour.

2. Objectives of the Project

The goals of this project are:

To identify winning ticket subnetworks using iterative magnitude pruning.

To compare pruned subnetworks with randomly masked subnetworks of identical sparsity.

To measure accuracy at multiple pruning ratios, ranging from no pruning to extreme sparsity.

To visualise the structure of sparse masks formed during pruning.

To discuss theoretical insights into why these subnetworks train effectively.

3. Dataset Used

The experiments use the MNIST handwritten digits dataset, consisting of 60,000 training images and 10,000 test images across ten digit classes. Its simplicity, moderate difficulty, and widespread adoption make it an ideal dataset for pruning studies and for analysing how sparse subnetworks behave without computational overhead. All images are normalised prior to training to ensure consistency.

4. Repository Structure

The repository contains the following components:

A comprehensive written report explaining the Lottery Ticket Hypothesis, experimental procedure, results, and conclusions.

A Jupyter notebook that performs all experiments described in the report.

A folder that stores all generated figures, including accuracy–pruning plots and visualisations of sparsity masks.

This README document, which provides an overview of the project and instructions for reproducing the results.

5. Figures Included in the Project

The project includes several figures that appear in the written report. These include:

A plot showing how test accuracy changes as pruning ratios increase, comparing winning tickets and random subnetworks.

A visualisation of the sparsity mask in the first network layer after pruning, showing retained and removed weights.

These figures support the analysis and interpretation sections of the report.

6. How to Reproduce the Results

To reproduce all findings, open the provided Jupyter notebook and execute it in order. The notebook performs training, pruning, rewinding, retraining, and evaluation. All resulting figures are automatically stored in the figures folder for use in the report.

7. Accessibility Considerations

The report and figures follow accessibility guidelines.
Figures use high-contrast, colour-blind-friendly palettes.
Alt-text descriptions accompany all images.
Headings are structured to ensure compatibility with screen readers.

8. License

The project is released under the MIT License. Users are free to reuse, modify, and redistribute the work provided proper attribution is given.
