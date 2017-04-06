# 1.	TensorFlow Programming:  
### Write a TensorFlow program for the following Task.  
### a.	Retrain Inception Model final layer for Image Dataset that is not covered in class. Report accuracy etc.
### b.	Visualizations (Tensor Board): training, loss, weights etc. and validation
### c.	Report Confusion Matrix for training and validation/testing. 
### In the Wiki Page, include a brief description of your dataset and your approach/results for this task. 

Accuracy result 93.7%:
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-40-59.png)

Confusion matrix:
Using one picture prediction result (we can tell the picture is a rose):
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-39-15.png)

Tensorboard graph result:
Accuracy:
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-44-28.png)

Graph:
![](https://github.com/nancyynx88/lab10/blob/master/png)

Cross-entropy:
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-44-40.png)

Activation and final_training oops:
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-46-42.png)

![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-48-39.png)

Histogram of Activation and final_training oops:
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-49-10.png)

Distribution of Activation and final_training oops:
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2022-49-21.png)

The first phase analyzes all the images on disk and calculates the bottleneck values for each of them. What's a bottleneck?
For this problem, the model is training only the last layer; the previous layers retain their already-trained state.
A 'Bottleneck,' then, is an informal term we often use for the layer just before the final output layer that actually does the classification.

Every image is reused multiple times during training.
Calculating the layers behind the bottleneck for each image takes a significant amount of time.
By caching the outputs of the lower layers on disk, they don't have to be repeatedly recalculated.


The training accuracy shows the percentage of the images used in the current training batch that were labeled with the correct class.
Validation accuracy: The validation accuracy is the precision (percentage of correctly-labelled images) on a randomly-selected group of images from a different set.
Cross entropy is a loss function that gives a glimpse into how well the learning process is progressing. (Lower numbers are better here.)

# 2.	Develop a Web-based Application for Visual Question Answering that is relevant to your own project including the following features
### a.	Web application for Visual Question answering 
### b.	Connect the web application to TensorFlow API 

I got this problem working with the help of TA during the tutorial class. However, when I got home, it's not working again. The terminal is showing:
![](https://github.com/nancyynx88/lab10/blob/master/Screenshot%20from%202017-04-05%2023-25-31.png)
Usage: python -m flask run [OPTIONS]

Error: The file/path provided (label_image.py) does not appear to exist.  Please verify the path is correct.  If app is not on PYTHONPATH, ensure the extension is .py

![](https://github.com/nancyynx88/lab10/blob/master/lab10.JPG)

The result I was getting:
![](https://github.com/nancyynx88/lab10/blob/master/2zxo3td.jpg.png)