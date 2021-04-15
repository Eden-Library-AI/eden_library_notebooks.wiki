# The Eden Library Wiki
[<img src="https://user-images.githubusercontent.com/79705081/109483674-d3eea600-7a7f-11eb-9a25-58c50da4cde9.png">](http://edenlibrary.ai/)<p>
Welcome to the Eden Library wiki page!<p>
This page is currently under construction, and in a short while will contain guides on how to run our notebooks, ideas on how to extend them, as well as some troubleshooting/FAQ entries.<p>
We are excited to assist you in exploring and utilizing our datasets, so don't hesitate to contact us if you need any help or want to discuss any project ideas!<br>
You can find us at our [Website](https://edenlibrary.ai/), [LinkedIn](https://www.linkedin.com/company/edenlib/) page, or you can just [drop us a line](mailto:info@edenlibrary.com).

## Eden Notebook Deployment
* [On local machine](https://github.com/Eden-Library-AI/eden_library_notebooks/wiki/Deploy-Eden-Notebooks-Locally)
* [On Google Colaboratory](https://github.com/Eden-Library-AI/eden_library_notebooks/wiki/Deploy-Eden-Notebooks-on-Google-Colaboratory)

### Deploy locally
In order to deploy the notebook locally on your machine, please follow the instructions below:
#### Instructions:

1. Clone the repository.

2. Download the necessary datasets from Eden Repository:
    1. Black nightsade-22/MAY/2019-v1\
    2. Tomato-24/MAY/2019-v1\

3. Unzip dataset files and remove the zip files.

4. Create a folder called 'eden_data'.

5. Move the unzipped datasets into this folder.

6. The resulting directory structurea should be something similar to:
    * eden_library_notebooks/images_classification/
       * weeds_identification-transfer_learning-1.ipynb
       * eden_data/
           * Tomato-240519-Healthy-zz-V1-...
           * Black nightsade-220519-Weed-zz-V1-...

7. Install notebook dependencies by running:
     <pre><code>conda env create -f eden_transfer_learning.yml</code></pre>

8. Open the notebook: jupyter notebook

9. Run the code

**Note:** If you find any issues while executing the notebook, don't hesitate to open an issue on Github. We will reply you as soon as possible.
   
* ### Deploy on Google Colab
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

   
