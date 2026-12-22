# vagrant-rabbitmq
Simple Vagrantfile for setting up RabbitMQ and the management plugin.  Forwards localhost:5672 and localhost:15672 to the vm.

Requires Vagrant installed
https://www.vagrantup.com/docs/installation/

### Getting setup

    git clone https://github.com/gweinhold/vagrant-rabbitmq.git
    cd vagrant-rabbitmq
    RABBITMQ_USER=myadmin RABBITMQ_PASS='<strong-password>' vagrant up

If `RABBITMQ_PASS` is not provided, provisioning generates a random password and prints it once to stdout (the default `guest` account remains restricted to guest loopback).

Open browser to http://127.0.0.1:15672 and sign in with your configured user.

AMQP is up and running at amqp://127.0.0.1:5672