# Jupyter presentation

## Intro

 * JupyterLab is a web-based environment for building and coding.  

Note:  Jupyter lab will run on a Raspberry Pi, but I found the performance was poor.

It is recommended to run Python in a virtual environment.  One big advantage in a multi user environment is that you don't need sudo access.  It can also mean that the setup is "portable", and that you can run different versions of packages without them interfering with each other.

mkdir ~/Jupyter

cd ~/Jupyter

python -m venv python_jupyter (you can call it anything you like)

source python_jupyter/bin/activate

Note:  type deactivate when you're done.

 ## Install JupyterLab, etc
Step 1:  install Jupyter/JupyterLab 
on my distro, python-pip was already installed

pip install jupyterlab

  * lots of stuff gets downloaded, go have  a coffee


on my distro, a web page opens up automatically: localhost:8888/lab

Jupyter's name comes from an amalgamation of Julia + Python + R

It was built to do data science work

I pulled some data to work with from here:

  https://services.pacificclimate.org/met-data-portal-pcds/app/

I chose a station in Langford that does semi-daily temperature measurements, and downloaded the dataset as a csv.

CSV's are easy to make, ie your esp32 can send BME280 data to your Raspberry Pi, then you save the incoming data in a comma separated file.

We'll also use some more Python libraries:

pip install matplotlib, pandas

Pandas helps us deal with data sets (listing, cleaning, formatting) while matplotlib helps us plot the data

Numpy is required by pandas but it gets installed automatically.

https://jupyterlab.readthedocs.io/en/stable/user/commands.html (good information here)

https://www.w3schools.com/python/pandas/pandas_plotting.asp (good pandas tutorial)

Time to start JupyterLab

  jupyter lab


## Set up github to accept ''git push''

**From Laptop**
cd ~/.ssh
 * generate ssh key

`ssh-keygen -t rsa -b 4096 -C "ldpalmer@shaw.ca"`

`exec ssh-agent bash`
 * add private key to ssh-agent

`ssh-add ~/.ssh/id_rsa`
