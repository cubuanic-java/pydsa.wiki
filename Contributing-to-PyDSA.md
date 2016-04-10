# How to contribute to PyDSA

Contents

* [Create your environment](#create-your-environment)
* [Install git](#install-git)
* [Install other software](#install-other-software)
* [Fork and clone PyDSA](#fork-and-clone-pydsa)
* [Basic git settings](#basic-git-settings)
* [How to send a Pull Request](#how-to-send-a-pull-request)


### Create your environment

Creating of environment is once-only.

#### Install git

To install `git` in Linux-like systems you can do it via your native package management system: ::

```
$ yum install git
```

or

```
$ sudo apt-get install git
```

In Windows systems, first of all, install Python from:

http://python.org/download/

After Downloading the "Python 3.5 Windows installer" and running it, do not forget to add Python to the $PATH environment.

On Windows and Mac OS X, the easiest way to get git is to download GitHub's software, which will install git, and also provide a nice GUI (this tutorial will be based on the command line interface). Note, you may need to go into
the GitHub preferences and choose the "Install Command Line Tools" option to get git installed into the terminal.

If you do decide to use the GitHub GUI, you should make sure that any "sync does rebase" option is disabled in the settings.

#### Install other software

PyDSA requires py.test for testing. You can install py.test from `pip`.

```
pip install -U pytest # or
```

```
easy_install -U pytest
```

#### Fork and clone PyDSA

1. To Fork the PyDSA repository into your github account, simply go to https://github.com/pydsa/pydsa and click on the Fork button on the top right corner of the page.

2. To clone your repository into your computer locally:

```
git clone https://github.com/YOUR_USERNAME/pydsa.git
```

#### Basic git settings

Git tracks who makes each commit by checking the user’s name and email. In addition, we use this info to associate your commits with your GitHub account.

To set these, enter the code below, replacing the name and email with your own (`--global` is optional).::

```
$ git config --global user.name "Firstname Lastname"
$ git config --global user.email "your_email@youremail.com"
```

The name should be your actual name, not your GitHub username.

## How to send a Pull Request

There are a few ways to create and send a patch.

The best way is to send a GitHub pull request against the `pydsa/pydsa`_ repository. We'll review it and push it in.
The GitHub pull request is the preferred method, because it makes it easy for us to review and push the code in.

The basic work-flow for sending a PR is a follows:

* Create your environment, if it was not created earlier. Initialise your git repository if it was not done already.

* Create a new branch. The new branch can be created by the command-
````
     $ git checkout -b my-feature
````
and start making changes to the code. Never work in the master branch!

* Work on your code on the computer. Be sure to add tests for the code you write.

* Be sure that all tests of PyDSA pass, To check run (`py.test`)

* After you are done,you have to add your changes to git.Do:
```
$ git add modified_files
```
Make sure to check if your files are added to Git using ```git status``.

* Now add a commit message for your code changes.To commit, use the command-
```
$ git commit 
```
Write an appropriate commit message for the code changes which reflects the code changes you made in the Pull Request.

* Create a Pull Request from GitHub by clicking on the Green Make a Pull Request Button. Make sure to add a reference link to the issue which is being fixed and a small gist on the code changes which are made in the Pull Request in the message box before sending the Pull Request like-

```
Added code and tests for Geometry. Fixes #12
```  

If you have any questions you can ask them on the [Gitter Channel](https://gitter.im/pydsa/pydsa)