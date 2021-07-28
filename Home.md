# TASK:
- use infrastructure as code (ansible, terraform) to

create CLI command(s) that deploy load balancer and a

compute instance behind it in any public cloud (e.g. AWS,

GCP, Azure);


- deploy web server in a docker container on the compute

instance that serves a “hello world” page (index.html -

'<h1>Hello World</h1>');

- only official images from Docker Hub should be used;

- image should be based on Alpine-Linux;

- web server should be python (e.g. flask, gunicorn);

- docker Container for web server should not be pre-built

- Install on the server web server (e.g. apache, nginx)

which proxies HTTP (HTTPS would be a plus) to the

application container;

- CLI Returns a URL to “hello world” page;
