### Deploy Eden Notebooks Locally
In order to deploy the notebook locally on your machine, please follow the instructions below:

#### Instructions
1. [Clone the repository.](https://docs.github.com/en/github/getting-started-with-github/about-remote-repositories#cloning-with-https-urls)

2. Download the necessary datasets from [Eden Library](https://edenlibrary.ai/datasets):
    * `Black nightsade-22/MAY/2019-v1\`
    * `Tomato-24/MAY/2019-v1\`

3. Unzip the dataset files and delete the zip files.

4. Create a folder named 'eden_data' and move the unzipped datasets into this folder.

5. The resulting directory structure should be something similar to:
    ```
    * eden_library_notebooks/images_classification/
       * weeds_identification-transfer_learning-1.ipynb
       * eden_data/
           * Tomato-240519-Healthy-zz-V1-...
           * Black nightsade-220519-Weed-zz-V1-...
    ```

6. Install notebook dependencies by running:
     `conda env create -f eden_transfer_learning.yml`

7. Open the notebook with your viewer of choice, we recommend Jupyter Notebook.

8. You are now ready to run the notebook.