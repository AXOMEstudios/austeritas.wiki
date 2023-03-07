# Setting up Austeritas

## Installation
### Requirements
* OS: Ubuntu (tested with LTS 22.04)
* Screen session running the server
* Opened port for Austeritas
* at least 128MB guaranteed RAM
* at least 256MB free storage left
* elevated privileges for installation
* Python version >3.8

### Doing the installation
1. Clone the repository into an empty folder on your server:
`git clone https://github.com/AXOMEstudios/austeritas.git .`
2. Initialize the directory by running these commands:\
`python3 -m venv venv`\
`source venv/bin/activate`\
`pip install -r requirements.txt`\
`python3 install.py confirm`\
`deactivate`
3. Open constants.py using an editor, a.E. nano:
`nano constants.py`
4. Change the value `False` for the variable `ALLOW_NEW_USERS` to `True`.
5. Adjust the `SCREEN_PROCESS_NAME` to whatever the screen session your bedrock server is running in is called.
6. **When running in production, make sure that `DEBUG` is set to `False`**!
7. Write the changes and exit.

You are all set! You do now have to run the server using the web server of your favour, a.E. gunicorn + nginx.\
You can install nginx using `sudo apt install nginx`.\
gunicorn is installed using `pip install gunicorn`.