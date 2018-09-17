Welcome and thank you for choosing AdvanceSyn Toolkit. We hope that you will have a pleasant journey with us.

Before we start, you will need to install AdvanceSyn Toolkit. There are 2 methods for installing AdvanceSyn Toolkit:

* [Installation by Forking](#Installation-by-Forking) - Preferred method as it is more thorough but it takes more steps.
* [Installation by Cloning](#Installation-by-Cloning) - Fewer steps but less thorough.


***

# <a name="Installation-by-Forking">Installation by Forking</a>

1. You will need to have a GitHub account, which can register for an account [here](https://github.com). You can learn more about Git and Git processes [here](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics).
1. Once you log in, click on discover repository and search for "AdvanceSyn Toolkit" or you can go directly to my [AdvanceSyn Toolkit](https://github.com/mauriceling/advancesyntoolkit) repository and click on **Fork** at the top right hand corner. This will fork AdvanceSyn Toolkit from my repository to yours. This will recreate a _linked_ replica of AdvanceSyn Toolkit from my repository (https://github.com/mauriceling/advancesyntoolkit) to yours (https://github.com/[your-GitHub-user-name]/advancesyntoolkit). This linking is important for updating purposes, and it is this linking that requires more steps.
1. You will need to download and install a Git client - there are many choices in this area. I recommend [SmartGit](https://www.syntevo.com/smartgit/download/) as a graphical-based Git client.
1. Then you need to clone AdvanceSyn Toolkit from your GitHub repository on the cloud / internet (https://github.com/XXXXX/advancesyntoolkit where XXXXX is your GitHub user name) into your local machine (usually, your laptop). If you are done with this step, the AdvanceSyn Toolkit will be linked to the AdvanceSyn Toolkit in your GitHub repository; which, in turn, is linked to AdvanceSyn Toolkit in my repository (https://github.com/mauriceling/advancesyntoolkit) - _This link is critical._
1. Next, you will need to install Python programming platform on your computer / laptop. You will need Python 3.x, which can be downloaded [here](https://www.python.org/downloads/). If you are using **Windows**, please remember to [set the path](https://www.tutorialspoint.com/python/python_environment.htm).
1. We come to the last installation. AdvanceSyn Toolkit uses [**fire**](https://pypi.org/project/fire/). To do so, please launch command line (DOS prompt in Windows or Terminal in Mac OSX) and run this command `pip install fire`. If this fails, try `pip3 install fire`. If this still fails, you may have to try other methods in [Python-Fire installation](https://github.com/google/python-fire#installation).

To test your installation:
1. Launch command line
1. Go to AdvanceSyn Toolkit folder within command line
1. Execute `python astools.py systemdata`. If you get an error suggesting that `fire` is not found, it is likely that you have 2 versions of Python in your computer (usually the case if you are using Mac OSX or other Linux-based systems); then, you will probably need to execute `python3 astools.py systemdata` instead.

If you don't see any errors, **CONGRATULATIONS and lets have a drink**.
***

# <a name="Installation-by-Cloning">Installation by Cloning</a>

1. You can download AdvanceSyn Toolkit from [here](https://github.com/mauriceling/advancesyntoolkit/archive/master.zip) and unzip it. It will produce a folder called _advancesyntoolkit-master_, which you can rename into _advancesyntoolkit_ if you like.
1. Next, you will need to install Python programming platform on your computer / laptop. You will need Python 3.x, which can be downloaded [here](https://www.python.org/downloads/). If you are using **Windows**, please remember to [set the path](https://www.tutorialspoint.com/python/python_environment.htm).
1. We come to the last installation. AdvanceSyn Toolkit uses [**fire**](https://pypi.org/project/fire/). To do so, please launch command line (DOS prompt in Windows or Terminal in Mac OSX) and run this command `pip install fire`. If this fails, try `pip3 install fire`. If this still fails, you may have to try other methods in [Python-Fire installation](https://github.com/google/python-fire#installation).

To test your installation:
1. Launch command line
1. Go to AdvanceSyn Toolkit folder within command line
1. Execute `python astools.py systemdata`. If you get an error suggesting that `fire` is not found, it is likely that you have 2 versions of Python in your computer (usually the case if you are using Mac OSX or other Linux-based systems); then, you will probably need to execute `python3 astools.py systemdata` instead.

If you don't see any errors, **CONGRATULATIONS and lets have a drink**.