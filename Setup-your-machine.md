This page explains how to install Python and an editor for 'jupyter notebooks'
- Where a notebook is a collection of code and presentation material

You have two options:

0. Do not install anything, and use Google colab (the _google doc for python_)
1. __Install the open source free and standalone desktop application by Microsoft: Visual Studio Code [SUGGESTED]__


## Do not install anything, use Google Colab (Option 0)
> You don't need any installation if you only use Colab<br/>
> Used Jupyter notebooks will be made available with suitable links 
> - [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/notebooks/intro.ipynb)

## Install Visual Studio Code (Option 1 - SUGGESTED)
1. Visit the download page of Visual Studio Code https://code.visualstudio.com/Download
1. Download and install the right distribution
1. Open Visual Studio Code, 
   1. Click on Extensions (the for squares in the picture), write `@recommended:languages` (with no spaces before and after) 
      - ![Install python and jupyter support](https://github.com/EMbeDS-education/IProML-GSSI-20232024/raw/main/InstallVisualStudioCode.png)
   1. Install both Python and Jupyter
   1. You should now be good to go
   1. You may also want to install
      - GitHub Copilot
      - GitHub Copilot chat
      - This will make your editor integrated with Microsoft Copilot to
        - Generate code based on comments
        - Explain code
        - Debug and clean code, etc
        - __[Read here for further details](https://code.visualstudio.com/docs/copilot/overview)__
   1. If you are a chatgpt user, you may also want to install Codex
      - It is like the copilot above, but more powerful and based on chatgpt

   1. _[Optional] It is convenient to install ipykernel and to add a new _kernel_ for this course. This will help you maintaining a clean Python installation_ _You can do it in an easier way, or in a more complex/advanced way_
      - _EASIER WAY_
         - Click on Select Kernel in the top right of Visual Studio Code. Pick Select Another Kernel, Python Environments, Create Python Environment, Venv .... 
         - Now pick the suggested Python installation. A virtual environment .venv should be installed. Now you can select it by clicking again in Select Another Kernel, Select a Python Environment, and pick .venv
      - _ADVANCED more complex WAY_ 
         - _At the bottom of Visual Studio Code you should find a menu with POBLEMS, OUTPUT, DEBUG CONSOL, TERMINAL..._ 
         - _Click on the tab terminal. Navigate to a directory where you want to store configurations for this course (__not the code__, but any library installed): `cd the/directory/path`_
         - _Create a new virtual environment: `python -m venv  env_py4fin_2025`_
         - _Then activate it:_
            -	_Linux/Mac: `source env_py4fin_2025/bin/activate`_
            -	_Windows: `env_py4fin_2025\Scripts\activate`_
         - _Install ipykernel: `python -m pip install ipykernel`_
         - _Install a new kernel `python -m ipykernel install --user --name=env_py4fin_2025`_
         - _Deactivate the virtual environment:_
            -	_Linux/Mac: `deactivate`_
            -	_Windows: `env_py4fin_2025\Scripts\deactivate.bat`_ 
         - _Now, click on Select Kernel in the top right of Visual Studio Code. Pick Select Another Kernel, Jupyter Kernel. Click on the refresh arrow, and the newly created kernel should appear_


### Test your system - Case Visual Studio Code
1. Open Visual Studio Code, 
2. Click on `New File`, and select `Jupyter Notebook`. This will create a new file `.ipynb`
   - ![A screenshot of VSC](https://raw.githubusercontent.com/EMbeDS-education/OCP_Python4Finance2025/main/vsc.png)

2. Write `print('Hello, World!')` in the first cell of the notebook as shown in the screenshot below.
3. Click on the _play_ triangle on the left of the cell, and select `Select Another Kernel`, and then `Python environments` and pick one from the obtained list (e.g., Python 3.x.yy)
4. The python command will be executed printing `Hello, World` after the cell  
   - ![A screenshot of VSC after execution](https://raw.githubusercontent.com/EMbeDS-education/OCP_Python4Finance2025/main/vscExecuted2.png)












