# Jupyter presentation

I had a Raspberry Pi Zero 2 W with a 128GB sd card to play with.  I burned the card with the latest Raspberry Pi OS.

Step 1:  install Jupyter/JupyterLab on Rasperry Pi OS
on my distro, python3-pip was already installed

sudo pip3 install setuptools

sudo apt install libffi-dev

sudo pip3 install cffi

pip3 install jupyterlab

  * lots of stuff gets downloaded, go have  a coffee

after that's done:

  jupyter lab

on my distro, a web page opens up automatically: localhost:8888/lab

Jupyter's name comes from an amalgamation of Julia + Python + R

It was built to do data science work

I pulled some data to work with from here:

  https://services.pacificclimate.org/met-data-portal-pcds/app/

I chose a station in Langford that does semi-daily temperature measurements, and downloaded the dataset as a csv.

CSV's are easy to make, ie your esp32 can send BME280 data to your Raspberry Pi, then you save the incoming data in a comma separated file.

We'll also use some more Python libraries:

pip3 install matplotlib, pandas

Pandas helps us deal with data sets (listing, cleaning, formatting) while matplotlib helps us plot the data

Numpy is required by pandas but it gets installed automatically.

https://jupyterlab.readthedocs.io/en/stable/user/commands.html (good information here)

https://www.w3schools.com/python/pandas/pandas_plotting.asp (good pandas tutorial)

## Set up github to accept ''git push''

**From Laptop**
cd ~/.ssh
 * generate ssh key

`ssh-keygen -t rsa -b 4096 -C "ldpalmer@shaw.ca"`

`exec ssh-agent bash`
 * add private key to ssh-agent

`ssh-add ~/.ssh/id_rsa`
