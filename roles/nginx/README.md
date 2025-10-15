# Role Name

This role installs and setsup nginx to proxy a service listening on {{ flask_server_port }}

## Role Variables

flask_server_name: The domain name to which the server should accept requests

flask_server_secure:  is https or not
ssl_certificate_path: path to your ssl certificate
ssl_certificate_key_path: patch to ssl private key

