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

# Procedure overview

1. [Fork the repos](#forking-the-repos)
1. [Build the core VM](#building-the-core-VM)
1. [Build the WebUI](#building-the-webui)
1. [BAM!](#bam-)

# Forking the repos

As a first step you have to fork the MineMeld repositories you are interested in.
The code of MineMeld is split over 3 repos:

* [minemeld-core](https://github.com/PaloAltoNetworks/minemeld-core) contains
  the code for the engine and the API
* [minemeld-webui](https://github.com/PaloAltoNetworks/minemeld-webui) contains
  the code for the WebUI
* [minemeld-node-prototypes](https://github.com/PaloAltoNetworks/minemeld-node-prototypes)
  contains the library of node prototypes

Just go to the repo webpage on GitHub and press the **Fork** button.

# Building the core VM

You can easily build a MineMeld core VM launching an [Ansible](https://www.ansible.com)
playbook on an Ubuntu 14.04 LTS VM.

1. Create an [Ubuntu 14.04 LTS VM](http://releases.ubuntu.com/14.04/)
1. Execute the Ansible playbook from [minemeld-ansible repo](https://github.com/PaloAltoNetworks/minemeld-ansible)

       ciao

3. Start the minemeld service
1. Done !

# Building the WebUI

XXX

# BAM !

XXX
