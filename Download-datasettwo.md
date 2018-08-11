[imod]: https://bio3d.colorado.edu/imod/
[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[3dmodguide]: https://bio3d.colorado.edu/imod/doc/3dmodguide.html
[drawingtoolsvideo]: https://www.youtube.com/watch?v=BsNSVLIQ-cE
[cygwin]: http://www.cygwin.com/
[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[tif]: https://en.wikipedia.org/wiki/TIFF

**A.** Download the [ZIP][zip] file entitled **[datasettwo.zip](https://github.com/CRBS/cdeep3m/wiki/data/datasettwo.zip)** from: 

https://github.com/CRBS/cdeep3m/wiki/data/datasettwo.zip

**B.** Unzip the contents to an easily accessible location:

 * **For Windows 7/8/10:** Unzip the file into a new folder in your home directory. If you used the [IMOD][imod] [cygwin][cygwin] install, the home directory will be **C:\Users\\<username\>** (for windows 10 it may be **C:\cygwin\home\\<username\>**) 

From the [cygwin][cygwin] terminal this can be done with this command (_$HOMEPATH_ is an environment variable in Windows set to the user's home directory):

```Bash
cd ~
unzip $HOMEPATH/Downloads/datasettwo.zip
```

![Terminal showing unzip of datasettwo.zip file](images/tutorial2/download2.png)

 * **For Mac:** Unzip the file into a new folder (e.g. **/Users/\<username\>/datasettwo**).

 * **For Linux:** Unzip the file into a new folder (e.g. **/home/\<username\>/datasettwo**).

**C.** If not already open already, open your terminal program

**D.** Navigate to the directory to which you unzipped the dataset, using the `cd` command in the terminal:

```Bash
cd ~/datasettwo
```

**E.** List the directory's contents using the `ls` command. you should see one directory, **_train_** Below is a screenshot of example output with additional `ls` commands to display contents of **_train/images_** and **_train/labels_** directories.

![Terminal showing contents of datasettwo.zip file](images/tutorial2/download3.png)

[Click here to continue with Tutorial 2](Tutorial-2-Launch-and-train-CDeep3M#step-3-upload-train-directory-to-cdeep3m-instance)