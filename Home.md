Welcome to the DocClassification wiki!

This is the documentation for **developers** working with document classification models.

## Creating a training pipeline

1. Click on **Training** tab
1. Create a new pipeline and **save** it
1. Click on the newly created pipeline
1. Click on **Link to SocioCortex workspace** button
1. Select **Amelie Workspace** from the dropdown list
1. Click on **Type** checkbox
1. Select Types: Check **Task**
1. Select attributes for mining: Check **Summary** and **Description**
1. Select an attribute for labeling: Check **design decision**
1. Select attribute values as labels: Check both **0** and **1**
1. Click on **update labels** button
1. Once the labels are created, select the classifier (for e.g., **LibSVM**)
1. Click on **Train documents** button

## Classifying documents
1. Select the pipeline
1. Input the text in the text area
1. Click on **Classify documents** button

It is also possible to send a request to the API endpoint directly: 
* Method: POST
* Endpoint: localhost:9000/pipeline/predict
* Body: 
```json
{ "pipelineName": "Decision detection", "textToClassify": "input text" } Response: { "status": "OK", "result": "label" }
```