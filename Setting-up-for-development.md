## Install Vagrant and VirtualBox

Vagrant is a tool to help manage development environments that are more complex than an editor and compiler.
For this project we need to setup Python, Node, and PostgreSQL.
To help simplify this process, we will use Vagrant.

1. Download and install Vagrant from https://www.vagrantup.com/downloads.html
2. Download and install VirtualBox from https://www.virtualbox.org/wiki/Downloads

Test your configuration by launching the terminal and running:

```
vagrant init hashicorp/precise64
vagrant up
```

If this commands complete with error, you should be good to go.
Terminate the vagrant session by running:

`vagrant halt`

These steps, and more, are described in detail in the Vagrant documentation (https://www.vagrantup.com/docs/getting-started/).

## Install a SSH client

When doing development, the servers will be running inside Vagrant, which is running a Linux Virtual Machine.
The easiest way to access this machine is by using Secure-SHell (SSH).
To use SSH, you need a SSH client.
You can use:

* Putty (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* TerraTERM (https://ttssh2.osdn.jp/index.html.en)

Or any other shell of your choice.
I would suggest putty; it is easy to use.

## Get the source code

The source code is available on Github, and is attached to this wiki.
Clone it to your machine using a Git tool, either the Github app (https://desktop.github.com/) or the official Git client (https://git-scm.com/downloads).
This article assumes you are using the official Git client.

Get the code:
```
git clone https://github.com/chuck211991/voy_cyrodati.git
```


```
