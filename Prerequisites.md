RocketCat Prerequisites
==========================================

This guide outlines the required Python libraries and modules to run RocketCat successfully.

If you don't already have Python installed on your computer, please follow this guide: 

https://wiki.python.org/moin/BeginnersGuide/Download

Dependencies
------------

RocketCat requires the following Python packages:

Enter the commands "pip install ___" into the windows command prompt to install each package. 

1. Pandas
   A powerful data analysis and manipulation tool, ideal for working with structured data such as tables and time series.
   Installation:

   pip install pandas

2. NumPy
   A fundamental package for numerical computations in Python. It provides support for large, multi-dimensional arrays and matrices.
   Installation:

   pip install numpy

3. Matplotlib
   A comprehensive library for creating static, animated, and interactive visualizations.
   Installation:

   pip install matplotlib

4. Kivy
   An open-source Python framework for developing multitouch applications with a natural user interface. RocketCat uses Kivy for its GUI.
   Installation:

   pip install kivy

Install All at Once
-------------------

To install all required dependencies in one go:

pip install pandas numpy matplotlib kivy

Tips
----

- It's recommended to use a virtual environment to avoid conflicts between dependencies:

  python -m venv rocketcat-env

  source rocketcat-env/bin/activate  # On Windows: rocketcat-env\Scripts\activate

- Ensure you are using Python 3.7+ for compatibility, especially with Kivy.

Once all dependencies are installed, you're ready to run RocketCat! 🚀
If you run into issues, check your Python and pip versions, or consult the Kivy installation documentation.