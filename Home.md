Welcome to the sensehatProject wiki!
### Main program files and their interaction

* **example02.py**  Python script that gathers and sense temperature and relative humidity data from sensehat.  It is necessary to calibrate your sensehat.

* **comfort.sh**  Gnuplot script that plots the relative humidity (%) and temperature (deg C) data in a 2x1 subplot.  The resulting plot is a pdf that has the date in it's file name.

![Example plot](https://github.com/dnaneet/sensehatProject/blob/master/Selection_039.png)
The example plot shows the relative humidity (%) and temperature (deg C) plotted at 5 minute intervals, every day.  This plot is updated every 5 minutes.  There are 288 "5 minute steps" in a day and hence the time axis (X-axis) has a range of [ 0 : 287 ] for gnuplot.

* **process_data.sh**  Bash script that performs the following tasks:

  --Calls example02.py to gather data

  --Calls comfort.sh to plot data

  --Backs up data to dropbox using [dropbox-uploader](https://github.com/andreafabrizi/Dropbox-Uploader).  Dropbox-uploader is a script you will need to install to use the files in this repo.  Feel free to implement your own dropbox uploading script and update the programs in this repo accordingly.   