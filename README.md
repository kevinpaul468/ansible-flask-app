# Deploy Flask app

The project is a ansible playbook that can be used to deploy / redeploy a hello world app in flask with a nginx reverse proxy
- customizable
- supports ssl
- idempotent

## Prerequisites:
- Clone this repository
```git
git clone https://github.com/kevinpaul468/ansible-flask-app.git --depth 1
```
- Install ansible using python and pip
```bash
python3 -m venv .venv
source .venv/bin/activate # for windows its .venv\Scripts\activate
pip install ansible
```
- Upload your public key to the target VM
```bash
ssh-keygen -t rsa
ssh-copy-id user@hostname # credentials of your target machine
```

## Configuration
- inventory.ini
replace 127.0.0.1 with your target ip address <br>
enter your username for ansible_user

```ini
[hosts]
<your_ip_here>

[hosts:vars]
ansible_user=<your_username_here>
```
- you can configure global variables at [group_vars/all.yml](group_vars/all.yml)
```yaml
flask_server_port: "8080" # you app port number
flask_server_host: "0.0.0.0" # your app ip address use 0.0.0.0 to listen on all
```

- for Nginx specific Configuration reffer to [configure nginx](./roles/nginx/README.md)
- for flask app specific Configuration reffer to [configure flask app](./roles/flaskapp/README.md)

## Execution
```bash
ansible-playbook -i inventory.ini playbook.yml 
```

# Rollowing the above instructions will yield the following output
![success](./assets/success.png) 
![verify](./assets/verify.png) 



## AI Usage Disclosure:

> I Declare that i have used LLMs for the following taks in the project
- formatting of the nginx config template, i tried using djlint but it wasnt considering the nginx code style, so i used chatgpt to format it so that its acceptable both as j2 and nginx
- ansible roles were new to me, i took help of docs and gpt to get more info on themm and how to use them
- writing a service file was somewhat hard, even after copying an existing service file from my system i had to take ai help to write a flask service file
- The venv part was very tricky i could do it in bash but came to know ansible has support for venv so i used ai to write venv specific code
- I used gemini cli to review my codebase to find improvements, and improve code quality

> Note: I made a mistake while reading the requrements I implemented both http and https when only http was asked for, this script can handle that aswell so, i hope you dont see that as a problem
