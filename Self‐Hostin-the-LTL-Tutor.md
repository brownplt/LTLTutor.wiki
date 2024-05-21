While the LTL Tutor is available at `ltltutor.com`, you can deploy and host your own version of the tutor.


# LTL Tutor App

The LTL Tutor app can be run as a [Docker image](https://docs.docker.com/get-docker/) as follows:

1. Clone the LTL Tutor Git repository
```
git clone https://github.com/brownplt/LTLTutor
cd LTLTutor
```

2. Within the cloned directory, build the Docker image:
```
docker build -t ltltutor:latest .
```

3. You can now run the container as follows, making the tutor available on poreet 5000 on your local network 
```
docker run --rm -it -p 5000:5000 ltltutor
```

This container can be deployed in any production environment using a variety of tools, including [Docker Compose](https://docs.docker.com/compose/production/), [Kubernetes](https://docs.docker.com/get-started/kube-deploy/), or [Heroku](https://devcenter.heroku.com/categories/deploying-with-docker).


# Where are logs stored?

By default, the 