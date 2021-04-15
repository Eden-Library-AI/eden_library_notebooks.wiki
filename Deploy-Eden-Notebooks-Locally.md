### Deploy Eden Notebooks Locally
In order to deploy the notebook locally on your machine, please follow the instructions below:

#### Instructions:
1. Clone the repository.

2. Download the necessary datasets from Eden Repository:
    * Black nightsade-22/MAY/2019-v1\
    * Tomato-24/MAY/2019-v1\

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

If you find any issues while executing the notebook, don't hesitate to open an issue on Github; we will reply as soon as possible.