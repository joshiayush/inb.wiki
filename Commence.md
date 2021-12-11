# Commence

To get a local copy up and running follow the steps below.

## Prerequisites

You must have a `Python 3.7.x` version or higher. We recommend setting up a virtual environment using `virtualenv`.

### Ubuntu

**Step 1: Install Virtualenv**

First, we will update our `apt`, then we will install the **virtualenv** module.

```shell
sudo apt update
sudo apt install python-virtualenv
```

**Step 2: Create a Virtual Environment & Install Python 3**

Virtualenv works by creating a folder that houses the necessary Python executables in the bin directory. In this instance, we are
installing `Python 3.7.12` while setting up the virtual environment in the project's directory.

```shell
virtualenv -p /usr/bin/python3 .
```

<p align="right"><a href="#virtualenv_imp_note">Important note!</a></p>

**Step 3: Activate Your Virtual Environment**

From the project's root directory execute the following command.

```shell
source bin/activate
```

<p align="right"><a href="#virtualenv_imp_note">Important note!</a></p>

<div id="virtualenv_imp_note">
  <strong>Note: Virtual environment setup and activation step should be done after cloning the repository.</strong>
</div>

<!-- @TODO(@): Add installation steps for Windows and MacOS. -->

## Installation

Clone the repository.

```shell
git clone https://github.com/joshiayush/inb.git
```

Next step is to install all the dependencies required for project **inb** listed in the `requirements.txt` file.

```shell
python3 -m pip install [-r] requirements.txt
```

<div align="right">
  <a href="#top">
  
  ![Back to top][back_to_top]
  
  </a>
</div>

<!-- Definitions -->
	
[back_to_top]: https://img.shields.io/badge/-Back%20to%20top-lightgrey