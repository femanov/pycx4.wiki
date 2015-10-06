
<h2>Introduction</h2>
cda is channel acsess C library for CX control system software.
This library is binded with Cython to provide python interface.
It'is assumed that reader has basic knowledge in Linux, Python, and CXv4.
<a href="CXv4 beginer's guide">Read this to get started with CX</a>

<h3>Required environment:</h3>
<ul>
<li>modern version of cx4, compiled for you machine.
<li>Python 2.6+/ 3.x (2.7 - will work, 2.6.x need some tests, 3.x - will work)
<li>numpy 1.7+ (Vector channels use it. Tested with numpy 1.9)
<li>Cython 0.15+ should work (tested with 0.17, 0.23)
<li>Qt4 + PyQt4 for binding to PyQt apps (was tested and working
  with Qt5 + PyQt5, but required to build Qcxscheduler with Qt5)
</ul>

<h2>1. Installation</h2>
Module can be build with Python's distutils:<br>
<ul>
    <li>Edit setup.py: set correct value to 'cxdir' variable in the begining of file</li>
    <li>use 'python setup.py build_ext -i' to build extensions</li>
</ul>
