# Nginx™ Plus® Wiki Pages

Welcome to the Nginx™ Plus® wiki!

Here some information about this project.


## Why this project?

This project has as goal to define a specific Nginx™ Plus® docker image, useful to test features of the software without DevOps charges. To scale containers and test cnfigurations without linking or connection NAS to the delivery environment. This container is easy to plug in all modern orchestration frameworks.


## What does this project provide?

Here some outcome of the project:
1. Docker image files
2. Customisable configuration
3. Push URL, to upload your configuration into the container
4. Almost all Nginx™ Plus® dunamic modules installed (both official and community ones)


## How can you achieve easily goals?

Use one of the accelerators:

1. Build the image and use volumes or the URL to define configuration (accordingly to orchestration level you are using)
2. Alternatively you can download directly the docker image from [Image Docker Hub](https://hub.docker.com/r/hellgate75/nginx-plus/) and follow upstanding suggestions.

To download our built image you can run following command :
> docker pull hellgate75/nginx-plus


If you need more information about our Docker Image configuration, please refer to [GitHub Repository Landing Page](https://github.com/hellgate75/nginx-plus)


## What are you allowed to do with this docker image?

There are not limitation except the software provider ones. Please visit [product page](https://www.nginx.com/products/) and check yourself about limitations.


## Our Philosophy

Our philosophy is to define out of the box essential artefacts, useful to bake and test specific dockerised application scenarios. In this project we have defined a very resilient Nginx™ Plus®, with  bare dockerisation and a dynamic configuration option. This is image allows many custom configuration, such as the availability of code designed to plug your own license files and rebuild the apt-get repository, change configuration files, conf.d core files, certificates and replace html static code, for the landing pages. 
Now, we try to focus on this product : Nginx™ Plus® provides many new features for Proxying, Balancing, Health Checking application urls, and many others you can find on the Nginx™ site : [Nginx™ Plus® product site](https://www.nginx.com/products/) and into the [Administration Guide](https://www.nginx.com/resources/admin-guide/). It has been re-designed specifically to serve Microservices and suite entire delivery process phases. We are still evaluating this solution, so, right now, no feedback provided. 


Best Regards,

[Fabrizio Torelli](https://www.linkedin.com/in/fabriziotorelli/)