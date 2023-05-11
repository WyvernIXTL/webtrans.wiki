
![simplifiedArchitecture_v2 0](https://github.com/WyvernIXTL/webtrans/assets/100924950/af2a095d-0d2b-403f-bb41-bbd3ae43cb15)


* The user accesses the website, which is hosted on Server 1.
* The website is served other a reverse proxy of your choosing (httpd / nginx / nginx reverse proxy manager).
* The reverse proxy generates automatically a valid certificate via let's encrypt service.
* The backend of the website is lucky.
* The website has a login screen for users and a guest entrance.
* The website has a queue where users are preferred.
* The website keeps track of all instances of the workers.
* The lucky server backend executes background instances of the transcoder.