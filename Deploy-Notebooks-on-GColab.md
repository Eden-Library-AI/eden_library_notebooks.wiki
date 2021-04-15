### Deploy Eden Notebooks on Google Colaboratory
In order to deploy the notebooks on the GColab platform, please follow the instructions below:

#### Instructions
1. On [Google Colab](https://colab.research.google.com/notebooks/intro.ipynb) click `File > Open` and on the GitHub section paste the [Eden Library repository](https://github.com/Eden-Library-AI/eden_library_notebooks) link. Choose the notebook of your interest and open it. This will open the notebook directly from GitHub. You could also directly upload the .ipynb notebook to GColab.

2. Download the desired dataset from [Eden Library](https://edenlibrary.ai/datasets).

3. Upload the dataset to your Google Drive account.

4. Add the following script to the top of the GColab notebook in a code cell and run:
   ```
    from google.colab import drive
    drive.mount('/content/drive/')
    !mkdir '/content/eden_data/'
    !cp /content/drive/MyDrive/PATH_TO_EDEN_DATASET_TO_IMPORT
    !unzip -q '/content/drive/MyDrive/PATH_TO_EDEN_DATASET_TO_IMPORT' -d '/content/eden_data/DATASET_NAME'
    ```
    _Set `DATASET_NAME` as the imported Eden dataset name._
    _Please make sure that you provide the correct paths to the above commands._

5.  After the above `drive.mount()` command, click on the link that appears and connect to your Google Drive account. Copy and paste the displayed authorization code to the dialogue box in the GColab cell. Wait for the unzipping process to complete.
 
6. You are now ready to run the notebook.