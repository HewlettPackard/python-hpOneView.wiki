python-hpOneView Windows Setup Guide
====================================

The MIT License (MIT)

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be included
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

HP OneView Python Scripting
===========================

Objectives
----------

This setup guide is designed to provide you with a basic understanding
to utilize the python-hpOneView Python library and example scripts to
configure and support basic scripting of HP OneView.

Description
-----------

In this lab, you will install the necessary components to utilize the HP
OneView Appliance with the OneView Python libraries.

Prerequisites
-------------

It is expected that the following setup has been performed in the proof
of concept lab environment. Please see Appendix A in this Lab guide for
additional information.

Exercise 1: Install the Required Components
===========================================

Description
-----------

This lab will validate the correct version of Python is installed and in
the system and that the HP OneView appliance is installed and ready for
use.

Task 1. Install version 3.4.x of the Python Interpreter
-------------------------------------------------------

1. Download the Windows Python 64-bit installer and run it to start the installation

    [https://www.python.org/ftp/python/3.4.3/python-3.4.3.amd64.msi](https://www.python.org/ftp/python/3.4.3/python-3.4.3.amd64.msi)

2. During the installation accept all of the defaults until the following screen comes up. Make sure to install the “Add python.exe to Path” feature.

![Windows Python Setup Screen](https://github.com/troyhebe/python-hpOneView-wiki-images/blob/master/windows_install/python_3.4.3_setup.png)

Task 2. Download and install the latest version of the Python library for HP OneVew.
------------------------------------------------------------------------------------