In order to deploy the notebooks on the GColab platform, please follow the instructions below:

#### Instructions
1. On [Google Colab](https://colab.research.google.com/notebooks/intro.ipynb) click `File > Open` and on the GitHub section paste the [Eden Library repository](https://github.com/Eden-Library-AI/eden_library_notebooks) link. Choose the notebook of your interest and open it. This will open the notebook directly from GitHub. You could also directly upload the .ipynb notebook to GColab.

2. Download the datasets specified in each notebook from [Eden Library](https://edenlibrary.ai/datasets) to your local system.
<br>e.g. `Black nightsade-220519-Weed-zz-V1-20210225102034.zip` & `Tomato-240519-Healthy-zz-V1-20210225103740.zip`

3. Upload the zip files to a folder named `eden_data` in your Google Drive account. You may now delete the zip files from your system.

4. Add the following script to the top of the GColab notebook in a code cell and run:
   ```
    from google.colab import drive
    drive.mount('/content/drive/')
    !mkdir '/content/eden_data/'
    !unzip -q '/content/drive/MyDrive/eden_data/Tomato-231120-Liriomyza-zz-V1-20210225103735.zip' -d '/content/eden_data/Tomato-231120-Liriomyza-zz-V1-20210225103735'
    ```
    _Set `DATASET_NAME` as the imported Eden dataset name._
    _Please make sure that you provide the correct paths to the above commands._

5.  After the above `drive.mount()` command, click on the URL that appears and connect to your Google Drive account. Copy and paste the displayed authorization code to the dialogue box in the GColab cell. Wait for the unzipping process to complete.
 
6. You are now ready to run the notebook!