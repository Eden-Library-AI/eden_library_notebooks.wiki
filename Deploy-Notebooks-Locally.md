In order to deploy the notebook locally on your machine, please follow the instructions below:

#### Instructions
1. [Clone the repository.](https://docs.github.com/en/github/getting-started-with-github/about-remote-repositories#cloning-with-https-urls)

2. Download the datasets specified in each notebook from [Eden Library](https://edenlibrary.ai/datasets) to your local system.
<br>e.g. `Black nightsade-220519-Weed-zz-V1-20210225102034.zip` & `Broccoli-080919-Healthy-zz-V1-20210225102111.zip`

3. Extract the zip files into a folder named `eden_library_datasets`. You may now delete the zip files from your system.

4. The resulting directory structure should be similar to:

```
Eden-Library-AI
|
|-- eden_library_notebooks
    |
    |-- eden_library_datasets
    |   |-- Black nightsade-220519-Weed-zz-V1-20210225102034
    |   |    |-- DSC_0500.JPG
    |   |    |-- DSC_0501.JPG
    |   `-- Tomato-240519-Healthy-zz-V1-20210225103740
    |        |--SC_0187.JPG
    |        `-- ...
    |-- auto_ml
    |   |--  autosklearn-environment.yml 
    |   |--  weeds_identification-AutoML-1.ipynb 
    |   `--  weeds_identification-AutoML-2.ipynb 
    |-- image_classification
    |   `-- ...
    |-- image_preprocessing
    |   `-- ...
    |-- object_detection
    |   `-- ...
    |-- .gitignore
    `-- README.md
```
5. Install notebook dependencies by running `conda env create -f XXX.yml` in a terminal, where `XXX.yml` is the YAML file contained in the folder of the notebooks you want to deploy.
<br>This requires that Anaconda is installed on the system, and should be run in the folder containing the YML file. Different notebooks accross our repo require different dependencies.

6. Open the notebook with your IDE of choice; we recommend [JupyterLab](https://jupyter.org/).
<br>Before using JupyterLab, please run the following commands in the terminal, where XXX the name of the environment/YAML file:

```
conda activate XXX
conda install -c anaconda ipykernel
python -m ipykernel install --user --name XXX
```
7. You are now ready to run the notebook!
<br>Make sure you select the kernel corresponding to the newly created environment in JupyterLab.