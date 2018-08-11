[imod]: https://bio3d.colorado.edu/imod/
[cuda]: https://developer.nvidia.com/cuda-zone

## Windows [IMOD][imod] install instructions

1. Download the appropriate 'Cygwin Installer' from:
   http://bio3d.colorado.edu/imod/download.html#Cygwin

   Run the downloaded '.exe' file and follow installation directions that appear

   **NOTE:** "When running Cygwin setup you MUST change the selection from "Default" to "Install" in the Select Packages dialog. A note about this will be displayed during installation as well.

1. Download the appropriate [IMOD][imod] 'clickable installer' from:
   http://bio3d.colorado.edu/imod/download.html#Latest-Windows

   **NOTE:** If you don't know your [CUDA][cuda] version just pick the installer for 'Windows 64-bit with CUDA 3.0'
   
   Run the downloaded '.exe' file and choose to install [IMOD][imod] with the default options.

1. Verify that you can open the [IMOD][imod] GUI, `3dmod`. Open Cygwin by double-clicking the desktop icon and, at the Cygwin command line, type:
   ```Bash
   3dmod
   ```
   and hit enter. You should see the following pop up:

   ![3dmod startup window when no arguments are passed to it](images/3dmod_window.png)
