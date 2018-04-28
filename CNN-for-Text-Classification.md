## Auther 
Abdoh Jabbari

## Introduction
In deep learning CNN is models has inputs of layers to start the processing to outputs layers. In between those two steps there are also hidden layers that are convolutional layers such as pooling and fully connected layers. In this lab we are using Convolution Neural Networks CNN for text file classification. 
## Objectives
In this lab we are going to use TensorFlow with CNN model to analyze text file. This method is helpful to use in Natural Language Processing NLP to analyze sentences to come up good results. Our objective is to use multiclass datasets to analysis the sentences in that file to get to higher accuracy and less loss.   	   
## Approaches/Methods
The approach used in this lab is using TensorFlow with CNN model. The method is using multiclass with word embedding.     
### * loading the datasets 
### * Read the datasets and analyze it.
### * Determining the number of features, and classes on the datasets.
### * Defining variables and placeholders. 
### * Setting the parameters of the model. 
### * Training and testing the model.
### * Optimizing to minimize the loss or error 
### * Optimizing to increase the accuracy 
## Datasets
The dataset used in this project is Kaggle Consumer Finance Complaints. The datasets are multiclass data 
It has the following columns:
 
### * date_received - date the complaint was received
### * product
### * sub_product
### * issue
### * sub_issue
### * consumer_complaint_narrative
### * company_public_response
### * company
### * state
### * zipcode
### * tags
### * consumer_consent_provided
### * submitted_via
### * date_sent_to_company
### * company_response_to_consumer
### * timely_response
### * consumer_disputed
### * complaint_id

The data are very large that made my computer to crash multiple time, therefore I had to delete some of the data to allow the CNN model to analysis the datasets without crashing my system. Now, it takes around 15 minutes to finish the analysis. 

## Workflow
 The workflow of this CNN model in steps:
* Input
* placeholders
* Setup the parameters 
* Embedding layers 
* Conv and MaxPo Layers
* Dropout 
* Output 
* Loss and accuracy 
## Parameters

## Evaluation & Discussion
First results after deleting more than ¾ of the datasets to allow my system to run loss 0.783131, accuracy 0.7

Second results are losses 0.29969, accuracy 0.89

The third trial we get to run through 1600 steps, to get to losses 0, accuracy 1

## Conclusion
After multiple trials, we get to good accuracy, the large file and the model to analysis text in the file. At first it took more than half hour without finishing the analysis, then I stopped the code from executing. Then, after reducing the datasets the system was ok to handle the code execution to run the model with CPU reaching 99% utilization.   

