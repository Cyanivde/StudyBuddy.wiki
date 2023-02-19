Welcome to StudyBuddy!

This documentation is designed to help anybody interested in making the first steps towards contributing to the project.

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

## How does StudyBuddy work?
StudyBuddy is a [Flask](https://en.wikipedia.org/wiki/Flask_(web_framework)) app. If you're unfamiliar with the framework, don't worry, it's really simple!

Requests are served according to routes defined in the [routes.py](https://github.com/Cyanivde/StudyBuddy/blob/main/app/routes.py) file. For example, try to follow the code flow after a client browses to the registration page. You will see that it eventually leads to a `render_template` call that specifies the HTML page to be served.

If you have an idea and want to implement it, feel free to reach out in the [Whatsapp chat](https://chat.whatsapp.com/LwsSaYejPtBJIIvH3RqgEP) – even if you're new to Flask!

## Adding a new course to StudyBuddy
Is as simple as editing the [courses.csv](https://github.com/Cyanivde/StudyBuddy/blob/main/courses.csv) file. If you do so, feel free to send a ping in our [Whatsapp chat](https://chat.whatsapp.com/LwsSaYejPtBJIIvH3RqgEP).