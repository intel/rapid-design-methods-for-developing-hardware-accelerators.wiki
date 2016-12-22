##Environment setup##
We will need Python 3.x.x. The performance simulator requires GCC of version 4.8.2 or later. Our methodology relies on [COG](http://nedbatchelder.com/code/cog/), [SystemC](http://accellera.org/downloads/standards/systemc) and [Google Test](https://github.com/google/googletest). We will install these packages in the steps below. (See how to request access to the HLS tool in HLS section of the manual).

Here are the steps we recommend:

1) (you may skip this if you have root access to install new packages for your current Python installation) Using your Python installation, create a new Python environment, e.g.
   `pyvenv COG_ENV_DIR`

   This will create COG_ENV_DIR, where a local python installation area will reside. Activate the new Python environment (you need to do this every time you are in a new shell and you want to run cog)
   `source COG_ENV_DIR/bin/activate.csh`
   
2) Install cog app (you may need to set the proxy in your environment as it will require internet connection):
   `pip install cogapp`
   

3) If you want to use grip to render the wiki (doc/wiki), install it using:

   `pip install grip`

   See doc/CHEATSHEET how to use grip or use standard javascript rendering

4) Download SystemC 2.3.1 from http://accellera.org/images/downloads/standards/systemc/systemc-2.3.1.tgz. Install it using standard configure/make/make install sequence

5) Download and install the latest Google Test from https://github.com/google/googletest

6) Set environment variables:

* HLD_ROOT to point to the git root directory `hld_fpga-sysc`
* SC_DIR to point to the installation of SystemC ($(SC_DIR)/include should exists)
* GTEST_DIR to point to the installation of Google Test

7) You may want to edit $HLD_ROOT/common/Makefile.inc. 
