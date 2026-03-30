# Orders Data Cleaning

## Project Description

This project is designed to clean and preprocess order data effectively. The focus is on ensuring data quality and preparing the dataset for further analysis or machine learning applications.

## Setup Instructions

1. **Requirements**
   - Java 11
   - Python 3.11.0

2. **Create and Activate Virtual Environment**
   - Navigate to the project directory:

     ```bash
     cd /path/to/your/project
     ```

   - Create a virtual environment:

     ```bash
     python3.11 -m venv venv
     ```

   - Activate the virtual environment:
     - On Windows:

       ```bash
       venv\Scripts\activate
       ```

     - On macOS/Linux:

       ```bash
       source venv/bin/activate
       ```

3. **Install Dependencies**
   - Use the following command to install the required packages:

     ```bash
     pip install -r requirements.txt
     ```

4. **Run Jupyter Notebook**
   - Start Jupyter Notebook:

   - When creating a new notebook, select the 'Python 3.11.0' kernel.

## Troubleshooting

If you encounter issues with the kernel, run the following command:

```bash
python -m ipykernel install --user --name=pyspark311 --display-name "Python 3.11 (PySpark)"
