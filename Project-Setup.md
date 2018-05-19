To conduct data analysis using sonification techniques, you will need to have a suite of requisite tools installed. Below is a brief overview of how to acquire the tools that you will need.

## Python Setup

Programming in this project will be carried out via Python -- a general-purpose programming language that has an extensive data science ecosystem. To make sure that you have Python as well as most of the common data science libraries, I recommend installing the [Anaconda Distribution](https://www.anaconda.com/distribution/). 

If prompted to choose a version of Python, make sure that you are installing some version of Python 3 (preferable Python 3.6 or higher). This is because Python 2 has an end-of-life date of 2020, after which it will no longer be supported.

After you have the Anaconda installed, you should have access to:
* **[Python 3](https://en.wikipedia.org/wiki/Python_(programming_language))** - The programming language we will be working with.
* **[Jupyter Notebooks](https://en.wikipedia.org/wiki/Project_Jupyter)** - A notebook interface that allows us to write and execute code in an interactive manner, while incorporating best practices of literate programming.
* **Common numerical computing packages for Python** - Such as [NumPy](https://en.wikipedia.org/wiki/NumPy), [pandas](https://en.wikipedia.org/wiki/Pandas_(software)), etc.

## Sonic Pi Setup

Sonic Pi is an environment for live-coding music. We will be using it to make music! 

The [Sonic Pi](https://sonic-pi.net/) website has instructions on how to install it for Windows and Mac. If you use Linux, take follow the instructions on the [Codelectron tutorial](http://codelectron.com/play-music-with-python-and-sonic-pi/).

You will need the Python package `python-sonic` to interact with Sonic Pi via Python. To do so, open up your command terminal and execute:
```
conda install python-sonic
```
If you didn't install Python via the Anaconda distribution, try installing this Python package by executing:
```
pip install python-sonic
```
