
![simplifiedArchitecture drawio](https://user-images.githubusercontent.com/100924950/235742289-21a89823-e059-41e9-8db6-10132c750f74.png)


* The user accesses the website, which is hosted on Server 1.
* The website is served other a reverse proxy of your choosing (httpd / nginx / nginx reverse proxy manager).
* The reverse proxy generates automatically a valid certificate via let's encrypt service.
* The backend of the website is lucky.
* The website has a login screen for users and a guest entrance.
* The website has a queue where users are preferred.
* The website keeps track of all instances of the workers.
* The workers have a simple API.
* Every worker has an IP and a port. (for example 127.0.0.1:8080)
* The workers validate jobs via password.
* Every worker runs as a docker container.
* The webserver is a docker container.
* Webserver and worker comunicate via http, if on localhost, and via https over the reverse proxy when on different networks.
* Every worker, which is not on localhost, has its own fqdn.
* The reverse proxy forwards the request of the webserver to the workers. 