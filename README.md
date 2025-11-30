# Animal-Classification-
1. Introduction
The goal of this project was to develop a robust neural network model to classify images into 18 animal classes:
•	Beaver
•	Butterfly
•	Cougar
•	Crab
•	Crayfish
•	Crocodile
•	Dolphin
•	Dragonfly
•	Elephant
•	Flamingo
•	Kangaroo
•	Leopard
•	Llama
•	Lobster
•	Octopus
•	Pigeon
•	Rhino
•	Scorpion
The dataset posed several challenges, including:
•	Class Imbalances: Significant disparities in the number of images per class.
•	Small Dataset Size: Limited availability of training data.
•	Unseen Test Data: The test dataset comprised unseen images, further complicating the task.

2. Preprocessing
To ensure optimal input for the models, a series of preprocessing steps were applied:
2.1 Image Resizing and Padding
•	Resize with Aspect Ratio: Initially, images were resized while maintaining their aspect ratio.
•	Padding: Images were padded to create square dimensions.
•	Final Resize: The padded images were resized to 224×224×3 to meet the input size requirements of most deep learning architectures.
2.2 Data Augmentation
To increase dataset diversity and improve model generalization, the following augmentation techniques were applied:
•	Horizontal Flip
•	Resize
•	Random Zooming
•	Scaling
2.3 Train-Validation Split
The training dataset was split into training and validation subsets to ensure that models were functioning correctly and to monitor performance during experimentation.
2.4 Addressing Class Imbalances
Several approaches were employed to mitigate the effects of class imbalances:
•	Class Weights: Different equations were used to calculate class weights tailored to the architecture of each model. This approach assigned higher importance to underrepresented classes.
•	Focal Loss: Focal loss was tested as an alternative method for addressing class imbalances. However, the difference in performance compared to class weights was minimal.
•	Resampling: Resampling the dataset to balance the number of samples per class was attempted but led to a decrease in accuracy and was subsequently abandoned.
3. Models and Architectures

General Note on Model Implementation
All architectures were implemented from scratch, with pretrained weights loaded to enhance accuracy and improve convergence.
The number of epochs was chosen based on extensive trials, selecting a value that avoided overfitting while ensuring optimal performance.


3.1 MobileNetV3 Large
•	Description: MobileNetV3 is a lightweight convolutional neural network designed for mobile and edge devices. It combines depthwise separable convolutions, squeeze-and-excitation modules, and hard-swish activation for efficiency.
•	Key Layers:
o	Depthwise Separable Convolutions: Reduces the number of parameters and computational cost.
o	Squeeze-and-Excitation Modules: Improves feature representation by recalibrating channel-wise feature responses.
o	Hard-Swish Activation: Combines efficiency and non-linearity for better performance.
•	Pros: Lightweight, fast, and computationally efficient.
•	Cons: Lower capacity for complex datasets.
•	Results: Using Adam optimizer, StepLR scheduler, and focal loss, after 7 Epochs:
o	Training Accuracy: 93%
o	Validation Accuracy: 91%
 
 
3.2 ResNet18
•	Description: ResNet18 is a residual network with 18 layers, leveraging skip connections to mitigate vanishing gradient issues.
•	Key Layers:
o	Residual Blocks: Consist of identity mapping and shortcut connections to preserve gradients during backpropagation.
o	Batch Normalization: Improves convergence and reduces sensitivity to initialization.
•	Pros: Simple, effective, and well-suited for small datasets.
•	Cons: Limited depth reduces its capacity for highly complex datasets.
•	Results: Using SGD optimizer, StepLR scheduler, class weights, and cross-entropy loss , after 10 Epochs:
o	Training Accuracy: 91%
o	Validation Accuracy: 89.9%
 

3.3 ResNet50
•	Description: ResNet50 is a deeper version of ResNet with 50 layers, providing greater representational power.
•	Key Layers:
o	Bottleneck Residual Blocks: Includes 1x1 convolutions for dimensionality reduction, making deeper networks computationally efficient.
o	Global Average Pooling: Reduces the feature map to a single vector, preventing overfitting.
•	Pros: High capacity for complex datasets, stable training.
•	Cons: Increased computational cost.
•	Results: Using SGD optimizer, StepLR scheduler, and focal loss, after 15 Epochs:
o	Training Accuracy: 92%
o	Validation Accuracy: 91%



3.4 VGG19
•	Description: VGG19 is a convolutional network with 19 layers, known for its simple and uniform architecture.
•	Key Layers:
o	Stacked Convolutional Layers: Uses multiple small filters (3x3) to capture detailed features.
o	Fully Connected Layers: Provides high representational power for classification tasks.
•	Pros: Easy to implement and analyze.
•	Cons: Large number of parameters leads to slower training.
•	Results: Using SGD optimizer, StepLR scheduler, logarithmic scaling for class weights, and cross-entropy loss, after 10 Epochs:
o	Training Accuracy: 93%
o	Validation Accuracy: 91%
 

 
3.5 Vision Transformer (ViT)
•	Description: ViT is a transformer-based model designed for image classification. It divides images into patches and processes them as sequences using self-attention mechanisms.
•	Key Layers:
o	Patch Embedding: Converts image patches into token embeddings.
o	Multi-Head Self-Attention: Captures global dependencies and relationships between patches.
o	Position Embedding: Adds spatial information to patch embeddings.
•	Pros: Excellent for large datasets, leverages global relationships.
•	Cons: Requires significant computational resources and large datasets for pretraining.
•	Results: Using CosineAnnealingLR scheduler, AdamW optimizer, and cross-entropy loss, after 12 Epochs:
o	Training Accuracy: 96%
o	Validation Accuracy: 95%

 

3.6 DeiT (Data-efficient Image Transformer)
•	Description: DeiT is a transformer model optimized for efficiency, utilizing a distilled training approach to improve performance on small datasets.
•	Key Layers:
o	Distillation Token: Incorporates knowledge distillation directly into training to boost performance.
o	Efficient Multi-Head Self-Attention: Optimized for smaller datasets.
•	Pros: Efficient, strong performance even on smaller datasets.
•	Cons: Requires careful tuning of hyperparameters.
•	Results: Using AdamW optimizer, CosineAnnealingLR scheduler, and cross-entropy loss, after 2 Epochs:
o	Training Accuracy: 99%
o	Validation Accuracy: 97%
 




4. Insights
•	Training Duration: The average number of epochs required for training most models was around 10 epochs. However, the complexity of the architecture influenced the duration.
o	ResNet50 required 15 epochs due to its deeper and more complex structure, which is expected for such architectures.
o	DeiT achieved high performance in just 2 epochs, leveraging its efficient and optimized transformer-based design.
•	Class Imbalance Handling: Class weights and focal loss showed similar improvements in addressing class imbalances, while resampling negatively impacted accuracy.
•	Architectural Efficiency: Lightweight models like MobileNetV3 were faster to train but had slightly lower accuracy, while transformer-based models (ViT and DeiT) delivered superior performance with efficient training strategies.
•	Hyperparameter Tuning: The choice of optimizer and learning rate scheduler significantly impacted model performance. AdamW with CosineAnnealingLR proved particularly effective for transformer models, while SGD with StepLR worked well for convolutional architectures.
•	Pretrained Weights: Loading pretrained weights consistently improved convergence and final accuracy, emphasizing the importance of transfer learning for small datasets.









5. Comparison of Results

Model	Training Accuracy	Validation Accuracy
MobileNetV3 Large	93%	91%
ResNet18	91%	89.9%
ResNet50	92%	91%
VGG19	93%	91%
Vision Transformer (ViT)	96%	95%
DeiT (Transformer)	99%	97%
Weighted Soft Voting Ensemble	100%	98%















6. Conclusion
The Animal Kingdom Classification project provided valuable insights into the performance of various deep learning architectures and techniques:
•	Architectural Comparison: Transformer-based models, especially DeiT, outperformed traditional CNNs like ResNet and VGG in terms of accuracy and training efficiency.
•	Training Duration: The average number of epochs required for most models was around 10. DeiT achieved its best results in just 2 epochs, showcasing its efficiency, while ResNet50 required 15 epochs due to its complexity.
•	Handling Class Imbalance: Both class weights and focal loss effectively addressed class imbalances without significant differences in outcomes. Resampling, however, negatively impacted accuracy and was not used in the final models.
•	Pretrained Weights: Leveraging pretrained weights was critical for improving convergence and accuracy, particularly for transformer models.
•	Ensemble Learning: Combining ViT and DeiT using a weighted soft voting ensemble led to the best overall performance, achieving 100% training accuracy and 98% validation accuracy.

Overall, the project demonstrated the potential of modern transformer-based architectures in achieving state-of-the-art performance, even with limited data. Future work could involve:
•	Exploring additional ensemble combinations.
•	Fine-tuning models further on augmented or expanded datasets.






