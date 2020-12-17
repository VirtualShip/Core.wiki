# For Mac OS
The preferred method to install VirtualShip on Mac OS is using the script method. However, it is till in its alpha stages, so if this method doesn't work, try manually installing it. Here is an overview of what the script does:
* Installs HomeBrew
* Installs Python (python 3, pip, and ssl)
* Installs Gdown
* Installs Git
* Uninstalls HomeBrew
* Installs VirtualShip

You may notice that we make use of HomeBrew, another package installer, to install these dependencies. In the future, we may release a major release to remove the python and gdown dependencies (see News for more info). Alright, so simply type the following code into the terminal to install:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/VirtualShip/Core/install/install.sh)"
```
And you're done!
## Install Dependencies
First things first, we must install dependencies. Since VirtualShip is still in its pre-production stages, many of the following stocks have not been created. Below is a list of all the dependencies that must be created, and then we will go into much more detail:
* Python 3
* pip
* ssl
* gdown
* git
### Python 3
First, we need to install python 3. There are a number of ways to achieve this, but until we come up with a formula for Python, we recommend Homebrew for this task (isn't it ironic, using a package manager to install dependencies for another package manager). Run the following:
```
brew install python
```
This should install the latest version of Python 3. However, there is another way. You can navigate to: https://www.python.org/downloads/mac-osx/, and then download the installer for Mac OS. Follow the instructions on the installer, and you should be good. To test if it is correctly installed, run:
```
python3 --version
```
### pip
If you have installed python 3, you should already have pip. To check, run the following:
```
pip3 --version
```
If for some reason you don't have pip, try the following steps to install pip3. First, we must download the ```get-pip.py``` python script, which will install pip on Mac OS. Run the following:
```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
```
Then, we will need to run the python script:
```
python3 get-pip.py
```
Finally, check the version of pip3, and you should be good with pip.

### ssl
Again, ssl comes packaged with python. If you installed with Homebrew (which is recommended), you will need to try to reinstall it:
```
brew reinstall python
```
And it should work. This is really the only solution to this problem, since you need ssl to connect to the web through code. If you didn't use homebrew, try reinstalling it through the installer on the python website.

### gdown
Gdown relies on python 3, pip, and ssl to get it working. If you don't have gdown already, you can install it with the following command:
```
pip3 install gdown
```
Otherwise, you can check your version of gdown:
```
gdown --version
```

### git
Finally, the last dependency you must install is git. Git is the CLI for Github (the website you're on right now), and VirtualShip needs it to clone repositories, read information, etc. Many systems already have it installed; check with:
```
git --version
```
If that fails, it means you don't have git. Use Homebrew for this task:
```
brew install git
```
Then, check the version again, and you should be good, and all the dependencies are now installed.

## Create Folders
The next step is to create the folders, in which VirtualShip will operate in. We will need to create two folders: ```Warehouse``` and ```Garage```. All three of these folders will be created in the ```/usr/local``` directory.
### Warehouse
First, we need to create the Warehouse location. Navigate to ```/usr/local`` with the following:
```
cd /usr/local
```
Next, we will need to create the Warehouse folder. The Warehouse folder is the location where all the code in this repository is stored, so we will create this folder first. Run the following (it will ask for a password):
```
sudo mkdir Warehouse
```
Note: the below folder commands assume you stay in the ```/usr/local``` directory.
### Garage
The Garage folder is where VirtualShip will store the actual package you want to download. Do the same thing that we did for Warehouse:
```
sudo mkdir Garage
```
### Permissions
And all the folders should be created now. The next step is to modify the permissions of these three folders using the ```chmod``` command. Run the following commands below (it may ask for your password):
```
sudo chmod -R 777 Warehouse
sudo chmod -R 777 Garage
```
Note: The above commands assume you are in the directory ```/usr/local```

## Edit PATH
After you create all of these folders, you must update the PATH variable to match. The PATH is what the system looks for when you run a command. If these folders are not in the PATH variable, the shell will return a ```command not found``` error, which no one wants. We will need to add:
```
/usr/local/Warehouse
/usr/local/Garage
/usr/local/Garage/bin
```
to the path. In order to do this, we must run the following command:
```
export PATH="/usr/local/Warehouse:/usr/local/Garage:/usr/local/Garage/bin:$PATH"
```
And it should work. To check if it updated correctly, run this command:
```
echo $PATH
```
It should return something like the following:
```
/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/Warehouse:/usr/local/Garage:/usr/local/Garage/bin:/usr/local/:/Library/Apple/usr/bin
```

## Install code
Finally, after all of the above steps are completed, you can actually install the code for VirtualShip. You can technically use the GUI for this (it might be easier for some), but we've condensed all the steps into shell code. First we will need to navigate to the correct directory:
```
cd /usr/local
```
Next, we will need to download all the code from all branches in this repository, then move it into the Warehouse folder, then extract the correct files. In order to do this, we must run a series of commands (it might ask for your password):
```
sudo git clone https://github.com/VirtualShip/Core
sudo mv Core /usr/local/Warehouse
cd /usr/local/Warehouse
mv /usr/local/Warehouse/Core* /usr/local/Warehouse
sudo rm -rf -d Core
```
Now that you've extracted all the code, we will need to make the ```ship``` file executable. To do this, run the following:
```
sudo chmod +x ship
```
And you've successfully installed VirtualShip!
