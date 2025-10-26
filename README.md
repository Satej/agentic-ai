Set up your local environment for the ungraded labs

If you’d like to try the ungraded labs on your own machine, follow these steps:

    💡 Note: When you download an ungraded lab to run locally, don’t forget to also download all the files it depends on (such as helper scripts, config files, or data files).
    To do this, use the “Open in Jupyter Notebook” option within the course, then download the notebook and any related files to your local machine.

    Make sure you have Python 3.10+ installed.

    (Recommended) Create and activate a virtual environment:

    python -m venv venv

    source venv/bin/activate     # On Windows: venv\Scripts\activate

    Create a new file named requirements.txt and copy the code provided at the end of this section.

    Install all required libraries:

    pip install -r requirements.txt

    (Optional) Link this environment to your IDE or Jupyter notebook:

    python -m ipykernel install --user --name=venv

After that, you’ll be ready to explore the ungraded labs locally 🚀