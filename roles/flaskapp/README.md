# flaskapp

The role installs and setups a python venv to run a flask application using gunicorn, the role also sets this application as a system service

## Role Variables

flaskapp_user: This variable is used to specify the flask app user, the applications file permissions are given to him and not the root or ansible user for safety <br>
flask_app_location: The location where the application should be copied to eg: /srv/http, /home/kevin/flaskapp etc <br>
flaskapp_venv_dir: This is where the venv which contains all the python libs and scripts are present in, generally preffered as a hidden directory in the same folder as the project <br>
flaskapp_workers: Number of workers gunicorn should run, generally $(nproc)* 2 + 1 <br>
