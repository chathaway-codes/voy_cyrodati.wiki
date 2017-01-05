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

## Get the source code

The source code is available on Github, and is attached to this wiki.
Clone it to your machine using a Git tool, either the Github app (https://desktop.github.com/) or the official Git client (https://git-scm.com/downloads).
This article assumes you are using the official Git client.

** Note, if you install git Git client, you have the option to "Use Git and optional Unix tools from the Windows Command Prompt".
If you select this option, you can skip the step "Install an SSH client".
This is highly recommended.

If you just installed Git, make sure to run ``git config --global core.autocrlf false`` in the command line to prevent issues with line-endings.
Don't worry too much about what that means, unless it becomes a problem

Get the code:
```
git clone https://github.com/chuck211991/voy_cyrodati.git
```

Once the code is downloaded, launch vagrant by running:
```
cd voy_cyrodati
vagrant up
```

## Install a SSH client

When doing development, the servers will be running inside Vagrant, which is running a Linux Virtual Machine.
The easiest way to access this machine is by using Secure-SHell (SSH).
To use SSH, you need a SSH client.
You can use:

* Putty (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* TerraTERM (https://ttssh2.osdn.jp/index.html.en)

Or any other shell of your choice.
I would suggest putty; it is easy to use.
When you run ``vagrant ssh``, it will output instructions about how to connect using an external program.

### Using Putty

Make sure you have both Putty and PuttyGen installed from http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html.
First, make a note of where ``vagrant up`` stores the SSH key; e.i. ``Private key: C:/Users/Charles/.vagrant/machines/default/virtualbox/private_key``
Launch PuTTygen and click Conversions->Import Key, navigate to that file, select it, and click open.
Lastly, click 'Save private key' in the main window, and save it somewhere convenient.

In putty, fill in the information supplied by Vagrant, then on the left hand side go to Connection->SSH->Auth (click Auth).
There is a text box with the word 'Browse' next to it; locate the key you saved above.
If you click open, it should now open.
However, if you go   back 'Session' on the left side, type something into 'Saved Sessions', and click 'Save', you can easily reopen this box without going through all these steps.

## Connect and launch Django

This last step will be repeated often, so make sure you know what each step does.
We will ssh into the box, go to the directory that contains our source code, run a script which makes sure dependencies are up to date, run the test suite, migrate the database, and then launch the server.

```
ubuntu@ubuntu-xenial:~$ cd /vagrant/
ubuntu@ubuntu-xenial:/vagrant$ . ./activate.sh # installs latest packages; take a look at this script
ubuntu@ubuntu-xenial:/vagrant$ python manage.py test # Runs all tests
ubuntu@ubuntu-xenial:/vagrant$ python manage.py migrate # Migrates the database
ubuntu@ubuntu-xenial:/vagrant$ python manage.py runserver 0.0.0.0:8000 # Runs the development server
```

You should now be able to view the Voy Cyrodati homepage at http://127.0.0.1:8000/.
Congrats!

When you are done, hit Ctrl+C to exit.

## Actually developing

Now that you have the source code, and we know it works, let's break it.
Development follows something called "Gitflow", which is a pattern that describes how we organize projects so that other people can easily use it.
Without going into the details, before you do any development you should switch to the "develop" branch in Git; please take a look at Git documentation when you have time (https://git-scm.com/doc).
For now, just run these commands:

```
git fetch
git checkout -b develop
```

And then in the VM, make sure to refresh things

```
ubuntu@ubuntu-xenial:~$ cd /vagrant/
ubuntu@ubuntu-xenial:/vagrant$ . ./activate.sh # installs latest packages; take a look at this script
ubuntu@ubuntu-xenial:/vagrant$ python manage.py test # Runs all tests
ubuntu@ubuntu-xenial:/vagrant$ python manage.py migrate # Migrates the database
```

Good to go! Open the code in your favorite editor, and go at it.
For editors, I recommend Atom (https://atom.io/).

Happy coding!