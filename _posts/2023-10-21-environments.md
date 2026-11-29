---
layout: post
title: "Python: How to do environments"
description: Environments with Conda and with pip
date: 2023-10-21
tags: resources
---

I am a MATLAB person. I did everything in MATLAB for many years. But now, because of image processing and open-source software like [napari](https://napari.org/) in Python, I need to do more in Python.

One big difference is packages. In MATLAB, you never install anything unless you really need an add-on. In Python, you have to import packages all the time, because even basic things are not built in. Matrix multiplication, MATLAB just does it, but in Python you need numpy. The same goes for reading images and making plots.

I am all for it now; open-source software is the way to go. What confused me was virtual environments and Conda. Everybody keeps saying "just make an environment", and I was like, what environment? How? So I wanted to learn it properly. These notes are for me, or for anybody who wants to know about the two kinds of environments.

An environment is a separate place where you install the packages for one project, so that different projects with different package versions don't mess with each other. Conda manages both the environments and the packages. pip only installs Python packages, and you use it together with `venv` to make the environment. I am on Windows.

**With Conda**

1. **Create an environment:**

   ```bash
   conda create --name myenv python=3.8
   ```

   Or, if you already have a file listing all the packages, `environment.yml`:

   ```yaml
   name: mycondaenv  # Name of the Conda environment
   channels:         # Where to get the packages from
     - defaults
     - conda-forge

   dependencies:     # List of packages
     - python=3.9    # Python version
     - numpy=1.21.1
     - pandas=1.3.1
     - scikit-learn=0.24.2
     - jupyter=1.0.0
     - matplotlib
     - requests
   ```

   ```bash
   conda env create -f environment.yml
   ```

2. **Activate it:**

   ```bash
   conda activate myenv
   ```

   The terminal now shows the environment name at the start of the line.

3. **Install packages** into the active environment:

   ```bash
   conda install pandas
   ```

   This only affects this environment, not the others.

4. **List the installed packages:**

   ```bash
   conda list
   ```

5. **Deactivate it** and go back to the base environment:

   ```bash
   conda deactivate
   ```

6. **Export the environment to a file**, to share it or recreate it later:

   ```bash
   conda env export > environment.yml
   ```

   Then anyone can recreate it with `conda env create -f environment.yml`.

**Deleting a Conda environment**

1. See which environments you have:

   ```bash
   conda env list
   ```

2. If the one you want to delete is active, deactivate it first with `conda deactivate`.

3. Delete it:

   ```bash
   conda env remove --name myenv
   ```

   Or, if it was created in a specific folder:

   ```bash
   conda env remove --prefix /path/to/environment
   ```

   This is permanent, so make sure you don't need it anymore.

**Without Conda**

Create a virtual environment with `venv`:

```bash
python -m venv myenv
```

And activate it:

```bash
.\myenv\Scripts\activate
```

Of course things will not work your way! You might get an error:

`because running scripts is disabled on this system. For more information, see about_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.`

How to fix this:
- Open PowerShell as an admin.
- Check your policy with `Get-ExecutionPolicy`. It will say `Restricted`.
- Change it with `Set-ExecutionPolicy RemoteSigned` and press `Y`. `RemoteSigned` lets you run scripts created on your own computer, while scripts downloaded from the internet still need to be signed by a trusted publisher.
- Now the activation command should work.
- If you want, you can set the policy back to `Restricted` when you are done.

To deactivate the environment:

```bash
deactivate
```

To delete it, deactivate it first, and then delete the folder:

```powershell
Remove-Item -Path .\myenv -Recurse
```

**A requirements file, like environment.yml but for pip**

With pip, the list of packages goes in a `requirements.txt` file:

```plaintext
# Lines starting with # are comments

numpy>=1.18.5   # at least this version
pandas==1.0.1   # exactly this version
requests>=2.22.0
matplotlib>=3.2.0
scikit-learn    # any version
```

You can use `==` for an exact version, `>=` for a minimum and `<=` for a maximum. Without a version, pip installs the latest compatible one.

To make a new environment from this file:

```bash
python -m venv myenv
.\myenv\Scripts\activate
pip install -r requirements.txt
```

You can keep adding packages with pip, for example:

```bash
pip install requests beautifulsoup4
```

And to save the current state of the environment, including everything you added:

```bash
pip freeze > requirements.txt
```

This [video on Conda environments](https://www.youtube.com/watch?v=1VVCd0eSkYc) explains the basics really well.
