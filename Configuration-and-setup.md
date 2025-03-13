A yaml configuration file is needed to start the processing services and wrappers.

The minimum requirements of this are

```
rabbitmq_credentials: /path/to/rabbitmq/credentials
recipe_directory: /path/to/recipes
```

# RabbitMQ

The RabbitMQ credentials should have the following format

```
[rabbit]
host: <ip address>
port: <port of ip address>
base_url: <url of rabbitmq api>
username: <username>
password: <password>
vhost: zocalo
```

The RabbitMQ instance needs the following queues:
* processing_recipe
* motioncorr
* ctffind
* tomo_align
* denoise
* segmentation
* murfey_feedback

Optionally, images, ispyb_connector and node_creator queues can also be used if the corresponding services are run.

# Recipes

The recipe directory should point to the location of the files in the `recipes` folder of this repository, filled in with any specific values for your setup.