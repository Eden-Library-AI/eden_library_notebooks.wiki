In order to deploy the notebook locally on your machine, please follow the instructions below:

#### Instructions
1. [Clone the repository.](https://docs.github.com/en/github/getting-started-with-github/about-remote-repositories#cloning-with-https-urls)

2. Download the datasets specified in each notebook from [Eden Library](https://edenlibrary.ai/datasets) to your local system.
<br>e.g. `Black nightsade-220519-Weed-zz-V1-20210225102034.zip` & `Broccoli-080919-Healthy-zz-V1-20210225102111.zip`

3. Extract the zip files into a folder named `eden_data`. You may now delete the zip files from your system.

4. The resulting directory structure should be similar to:
    ```
Eden-Library-AI
|-- eden_library_notebooks
|   |-- auto_ml
|   |   |--  autosklearn-environment.yml 
|   |   |--  weeds_identification-AutoML-1.ipynb 
|   |   `--  weeds_identification-AutoML-2.ipynb 
|   |-- image_classification
|   |   `-- ...
|   |-- image_preprocessing
|   |   `-- ...
|   |-- object_detection
|   |   `-- ...
|   |-- .gitignore
|   `-- README.md
`-- eden_library_datasets
    |-- Black nightsade-220519-Weed-zz-V1-20210225102034
    |   |-- DSC_0500.JPG
    |   |-- DSC_0501.JPG
    |   `-- ...
    |-- Broccoli-011120-Plasmodiophora brassicae (clubroot)-zz-V1-20210225102059
    |   `-- ...
    |-- Broccoli-080919-Healthy-zz-V1-20210225102111
    |   `-- ...
    `-- ...
 
    ```
5. Install notebook dependencies by running `conda env create -f eden_transfer_learning.yml`. 
<br>This requires that Anaconda is installed on the system, and should be run in the folder containing the YML file.

6. Open the notebook with your viewer of choice, we recommend [JupyterLab](https://jupyter.org/).

7. You are now ready to run the notebook!