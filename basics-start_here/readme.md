# Welcome 
## Lets use a package manager :)

### What is a packages manager, why would you even use it? 

Uhh.. Google or AI should be a better explainer for this, but, you should be using a package manager. Trust me, it's a required thing. ASK AI why you need this. 
Right, please familer yourself with the concept of package manager, virtual environments and why you should be using them. and also , a bit terminal. if not, I think you should learn these first before going any further. you will need them all the time if you come to this profession. 
<b>YOU MUST LEARN TERMINAL USAGE.</b>

Now, for this this, lets use UV package manager, Please follow this link to install UV package manager on your system. 
[UV Package Manager Installation Guide](https://docs.astral.sh/uv/getting-started/installation/#standalone-installer)

## setting up your environment using UV package manager

Once you have installed UV package manager, you can create a new environment for this specialization. Open your terminal and run the following commands:
### first, go to the folder you want to create your codes or project, and lets create your project, example use 
### uv init your-project-name
```bash
uv init ml-ds-specialization
```

### Now, you can install the required packages for this specialization. Run the following command to install numpy, pandas, matplotlib, and jupyter:

Lets install jupiter notebook for now, and run it. ah! don't forget to open the folder you created first. and open your terminal in that folder. If you don't know how to open terminal in a folder, please google it. 
```bash
uv add jupyter
uv run jupyter notebook
```
I know I know, how TF you remember it's always "uv run jupyter notebook", right? it's very hard to remember thins , right? Oh boy. I know this is hard. but don't worry, here is the way you remember it, 


So, we will use f**** make file for this. Ah! what is make file you ask? Google it, or AI it.

Create a file named `Makefile` in your project directory and add the following content:
```Makefile
jupyter-notebook:
    uv run jupyter notebook
sync:
    uv sync
# make sure, the space are tab, if not, you might get something like "missing separator" error.
```

What is sync? uv sync will look into the packages you have installed in your environment and create a file named `uv.yaml` which contains all the packages you have installed. so that you can share this file with others or use it later to recreate the same environment.

Another thing, To run make, you need to install make, how do you install it, Ah! Google it or AI it.

now just run the following command to start jupyter notebook
```bash
make run jupyter-notebook
```

Now you will always remember this command, if not, just look into the make file. and you can always add more commands to the make file.

Right, if you are on windows, you might need to install WSL to use make file. Google it or AI it. or chocolatey package manager will help you install make on windows. can AI on this as well. 

Thats all for envirnment lol. but hope this helps you set up your environment using UV package manager.