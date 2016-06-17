So you really want to get your hands dirty with MineMeld code ! That's great !

This page will guide you thru the procedure to set up a development environment
for MineMeld. But first things first, before starting please read the
[overview of the MineMeld architecture](Architecture) and the
[contribution guidelines](Contributing-to-MineMeld).

# A tale of 2 devel environments

A MineMeld development environment is actually composed by 2 different devel
environments:

* a **core** devel environment living inside an Ubuntu VM. This is for working
  on the core of MineMeld, i.e. adding new nodes or adding new prototypes.
* a **WebUI** devel environment living on the host (your laptop typically).
  This is for working on the MineMeld WebUI.

![2 devel environments](images/devel-schema.png)

# Procedure

## Overview

1. [Fork the repos](#forking-the-repos)
1. [Build the core VM](#building-the-core-VM)
1. [Build the WebUI](#building-the-webui)
1. [BAM!](#bam-)

## Forking the repos

As a first step you have to fork the MineMeld repositories you are interested in.
The code of MineMeld is split over 3 repos:

* [minemeld-core](https://github.com/PaloAltoNetworks/minemeld-core) contains
  the code for the engine and the API
* [minemeld-webui](https://github.com/PaloAltoNetworks/minemeld-webui) contains
  the code for the WebUI
* [minemeld-node-prototypes](https://github.com/PaloAltoNetworks/minemeld-node-prototypes)
  contains the library of node prototypes

Just go to the repo webpage on GitHub and press the **Fork** button.

## Building the core VM

You can easily build a MineMeld core VM launching an [Ansible](https://www.ansible.com)
playbook on an Ubuntu 14.04 LTS Server VM.

1. Create an [Ubuntu 14.04 LTS Server VM](http://releases.ubuntu.com/14.04/)
1. Install on the VM the packages needed for building the code:

   ````
   $ sudo su -
   # apt-get update && apt-get upgrade
   # apt-get install gcc git python2.7-dev libffi-dev libssl-dev
   # wget https://bootstrap.pypa.io/get-pip.py
   # python get-pip.py
   # pip install ansible
   ````

1. Clone the Ansible playbook from [minemeld-ansible repo](https://github.com/PaloAltoNetworks/minemeld-ansible)
   on the VM. Login on the VM and run the following commands:

   ````
   $ sudo su -
   # git clone https://github.com/PaloAltoNetworks/minemeld-ansible.git
   ````

1. If you have forked the ``minemeld-core`` or ``minemeld-node-prototypes``
   repos, change the variables in the ``minemeld-ansible\local.yml`` file
   to point to your forks. Example:

   ````yaml
   # mind the indentation !
   - 
     name: minemeld playbook
     hosts: 127.0.0.1
     connection: local
     sudo: yes
   
     # forks under github.com/enzobearzot82
     vars:
       core_repo: "https://github.com/enzobearzot82/minemeld-core.git"
       prototype_repo: "https://github.com/enzobearzot82/minemeld-node-prototypes.git"
     
     roles:
       - infrastructure
       - minemeld_devel
   ````

1. Execute the playbook on the VM:

   ````
   $ sudo su -
   # cd minemeld-ansible
   # ansible-playbook -i localhost, local.yml
   ````

1. Add your VM user to the ``minemeld`` group:

   ````
   $ sudo usermod -a -G minemeld <your VM user>
   ````

1. Start the minemeld services:

   ````
   $ sudo service minemeld start
   ````

1. Check if the services are running:

   ````
   $ sudo -u minemeld /opt/minemeld/engine/current/bin/supervisorctl -c /opt/minemeld/local/supervisor/config/supervisord.conf status
   minemeld-engine                  RUNNING   pid 60201, uptime 0:00:31
   minemeld-traced                  RUNNING   pid 60202, uptime 0:00:31
   minemeld-web                     RUNNING   pid 60203, uptime 0:00:31
   ````

1. Note down the IP address of the VM, you'll need it for the WebUI

1. Done !

## Building the WebUI

The WebUI code is compiled into a set of static files using [nodejs](https://nodejs.org).
Instead of copying the WebUI compiled files to the VM, [gulp](https://github.com/gulpjs/gulp)
can spin up a simple local web server for you on the fly and automatically track the changes
of the WebUI code while you are developing.

1. Install [nodeenv](https://github.com/ekalinin/nodeenv):

   ````
   $ sudo pip install nodeenv
   ````

1. Create a new node virtual environment and activate it:

   ````
   $ nodeenv -v -n 0.12.2 --npm=2.14.7 --prebuilt -c venv
   $ . ./venv/bin/activate
   ````

1. Clone the original ``minemeld-webui`` repo or your fork:

   ````
   $ git clone -b develop https://github.com/PaloAltoNetworks/minemeld-webui.git
   ````

1. Install [npm](https://www.npmjs.com/), [bower](https://bower.io) and
[typings](https://github.com/typings/typings) components:

   ````
   $ cd minemeld-webui
   $ npm install
   $ export PATH=$(npm bin):$PATH
   $ bower install
   $ typings install
   ````

1. Launch ``gulp`` to serve the WebUI files:

   ````
   $ gulp serve --url https://<IP of the core VM>
   ````

1. Login on the MineMeld WebUI using the default credentials *admin* / *minemeld*

1. Done !

## BAM !

Congratulations ! You are now the owner of a complete MineMeld development environment !

# Structure of the core VM

On the MineMeld core VM, the components are installed in a dedicated directory tree.
All the directories are under the common, dedicated root directory ``/opt/minemeld``:

``/opt/minemeld/engine/core``
    this is the clone of ``minemeld-core`` repo. Code can be directly edited in
    this directory.

``/opt/minemeld/engine/current``
    this is the virtualenv used to run supervisord and the 3 MineMeld services

``/opt/minemeld/www``
    empty in the devel environment, could contain the WebUI static files

``/opt/minemeld/prototypes``
    contains the clone of ``minemeld-node-prototypes``

All the configuration files and local data are stored in a completely separated
directory tree, ``/opt/minemeld/local``, with the following layout:

``/opt/minemeld/local/config``
    contains the MineMeld engine, MineMeld API and MineMeld log service configuration
    files

``/opt/minemeld/local/prototypes``
    contains the libraries of locally defined prototypes

``/opt/minemeld/local/library``
    reserved for future use

``/opt/minemeld/local/data``
    contains the databases of indicators

``/opt/minemeld/local/trace``
    contains the MineMeld engine logs

``/opt/minemeld/local/supervisor``
    contains the configuration file for the *supervisord* watchdog service, responsible
    for keeping the MineMeld engine services up and running

All the transient logs of the MineMeld components are stored in a separate
directory, called ``/opt/minemeld/log``. These logs are automatically rotated and
purged by *supervisord*.
