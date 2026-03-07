**Guide Questions (Student Reflection & Explanation)**
---
Students must answer the following:

**Dataset Preparation**
- How did you organize your dataset in Google Drive?    **Answer: I made ImageDataset the upper folder and the Plants classification is subset of ImageDataset**
- Why is folder structure important for TensorFlow image loading? **It Identify the paths of images**

**Model Training**
- What is the role of convolutional layers in image classification? **Answer: It makes that the identification is via folder plant classification**
- Why do we split data into training and validation sets? **Answer: because it must train first so that it can learn and validation is to verify if the subject is accurate upon classification**

**Performance Analysis**
- What accuracy did your model achieve? **Answer: Validation Accuracy: 0.8311036825180054**
- How did the number of images affect the model’s performance? **it made the classification fairly accurate**

**Critical Thinking**
- What challenges did you encounter while using your own dataset? **Answer: It takes time to train epoch and it sometimes misclassified fairly similar plants**
- How can data augmentation improve your model? **Answer : It makes the system to identify fairly in classification of plants and make the data far more enhance**

**Application**
- Suggest a real-world application for your trained model. **Answer : An Application that detects rootcrops that are edible**
- How can this system be integrated into a mobile or web application? **Answer: Via using web development software**

----

**Guide Questions (Student Explanation & Reflection)**

Students must answer:
---

**Visualization & Overfitting**

- What signs indicated overfitting in your first model? **answer: its shows the training and validation accuracy goes up in reasonable percentage**
- How did data augmentation affect validation accuracy? **answer: It affects quite significantly it increase the validity of data in the model**

**Model Improvement**
- What is the purpose of dropout layers? **answer: Dropout layers randomly deactivate some neurons during training to prevent overfitting and help the model learn more general features.**
- Why does data augmentation improve generalization? **answer:Data augmentation creates varied versions of training images (rotate, flip, zoom), which helps the model learn patterns from more diverse data and perform better on unseen images.**

**Performance Comparison**

- Compare accuracy before and after improvements.
**Accuracy increases after improvements because techniques like dropout and data augmentation reduce overfitting and help the model learn more reliable patterns.**

- Which technique contributed most to improvement?
**Data augmentation usually contributes the most because it effectively increases dataset diversity, improving model generalization.**


**Deployment & Application**

- Why is saving the model important?
**Saving the model allows it to be reused later for predictions without retraining, saving time and computational resources.**

- How can this model be deployed in a real-world system?
**The model can be deployed through a web or mobile application API where users upload an image, the server processes it with the trained model, and returns the prediction result.**

**GDRIVE Trained Model**
(https://colab.research.google.com/drive/1WTQ4vua7DUNP5sp4k2fW4zylYeWg1sey?usp=sharing)

**PPT** 
https://drive.google.com/file/d/1X3GGNkI6jNPhrjtRDEkYq6rsB8hSDYyL/view?usp=sharing

