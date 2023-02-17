Welcome to StudyBuddy!

This documentation is designed to help you make the first steps towards contributing to the project.

## Setup
First, you need to have [Python](https://www.anaconda.com/products/distribution) installed.

Then, clone the repository. If you don't know how to do that, follow [this guide](https://www.youtube.com/watch?v=Nl0J_tcnhQ4).

Finally, in the project's folder, create a virtual environment and install the requirements.

**If you're using Windows:**
```cmd
py -m pip install --user virtualenv
py -m venv env
.\env\Scripts\activate
py -m pip install -r requirements.txt
```

**If you're using Unix/macOS:**

```bash
python3 -m pip install --user virtualenv
python3 -m venv env
. env/bin/activate
python3 -m pip install -r requirements.txt
```