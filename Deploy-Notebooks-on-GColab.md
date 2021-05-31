In order to deploy the notebooks on the GColab platform, please follow the instructions below:

### Instructions
1. On [Google Colab](https://colab.research.google.com/notebooks/intro.ipynb) click `File > Open` and in the GitHub section paste `https://github.com/Eden-Library-AI/eden_library_notebooks`, then select the notebook of your interest.

2. Download the datasets specified in each notebook from [Eden Library](https://edenlibrary.ai/datasets) to your local system.
<br>e.g. `Tomato-240519-Healthy-zz-V1-20210225103740.zip`

3. Upload the zip files to a folder named `eden_library_datasets` in your Google Drive account. You may now delete the zip files from your system.

4. Add the following piece of code to the top of the GColab notebook in a new cell:
```
from google.colab import drive
drive.mount('/drive/')
!mkdir '/eden_library_datasets/'
```
Run the cell and click on the URL that appears to connect to your Google Drive account. Copy and paste the displayed authorization code to the dialogue box in the GColab cell.

5. In another new cell add the following line for each of the datasets specified in the Eden notebook, changing the zipfile & dataset names as needed:
```
!unzip -q '/drive/MyDrive/eden_library_datasets/Tomato-240519-Healthy-zz-V1-20210225103740.zip' -d '/eden_library_datasets/Tomato-240519-Healthy-zz-V1-20210225103740'
```

6. After the unzipping process has completed, you are ready to run the notebook!

### Attention
- If you receive any `ModuleNotFound` errors when importing the libraries, you can solve most of them by running `!pip install` for each missing library and rerunning the library import cell.
<br>e.g. `!pip install -q xgboost==0.4a30` to install a specific version of the XGBoost library.
- As this notebook is loaded from GitHub, in order to save any changes you will need to make a copy of it in Google Drive.