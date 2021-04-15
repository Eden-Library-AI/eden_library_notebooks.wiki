* ### Deploy Eden Notebooks on Google Colaboratory
 In order to deploy the notebooks on Google Colab platform follow the instructions below:
#### **Instructions :** 

1. On Google Colab click File > Open > and on the GitHub section paste the Eden Library repository link. Choose the notebook of your interest and open it. This will open the notebook directly from github. You could also directly upload the .ipynb notebook on the google colab.

2. Download the desired dataset from the [Eden Library](https://edenlibrary.ai/datasets).

3. Upload the dataset to your Google Drive account.

4. Run the following script on Google Colab

   ```
    from google.colab import drive
    drive.mount('/content/drive/')
    !mkdir '/content/eden_data/'
    !cp /content/drive/MyDrive/PATH_TO_THE_DATASET_YOU_WANT_TO_IMPORT
    !unzip -q '/content/drive/MyDrive/PATH_TO_THE_DATASET_YOU_WANT_TO_IMPORT' -d '/content/eden_data/Tomato'
    ```

 /content/eden_data/Tomato above is an example , name the last part of the  directory as is suitable for each dataset. Tomato for tomato dataset , Broccoli for brocolli dataset etc .. 

5. Make sure that you provide the right paths to the above commands. By running the command drive.mount() a link will appear, click on it and connect to your google drive account. A window appears containing an authorization code. Copy and paste this code on the dialogue box that had appeared on google colab. Wait for the commands to finish unziping 
 
6. You are ready, run the code in the notebook and enjoy yourself.