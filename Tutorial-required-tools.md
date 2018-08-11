[firefox]: https://www.mozilla.org
[chrome]: https://www.google.com/chrome/browser/
[imod]: https://bio3d.colorado.edu/imod/

The following tools are required to run through the tutorial.

### 1. A web browser (e.g. [Firefox][firefox], [Chrome][chrome])

### 2. The [IMOD][imod] software package, a set of image processing and visualization tools for microscopic data.

 * [Click here for Windows installation instructions](Windows-IMOD-install-instructions)

 * [Click here for Mac installation instructions](Mac-IMOD-install-instructions)

 * [Click here for Linux installation instructions](Linux-IMOD-install-instructions)

### 3. An SSH client

 * For Windows: The Cygwin client that was installed with [IMOD][imod] is sufficient.
 * For Mac/Linux: The default Terminal app is sufficient.

### 4. A public SSH Key (If you haven't already generated one)

 * For Windows:
   1. Open Cygwin by double-clicking the desktop icon and, at the Cygwin command line, type:
      ```Bash
      ssh-keygen -f ~/.ssh/id_rsa
      ```
      and hit enter. Follow instructions and enter a unique password.

   1. In the same command line window type:           
      ```Bash
      cd ~/.ssh
      ```
      
      to change to the **_.ssh_** directory where the key files should exit.

      The **_id_rsa_** file is your private and should be kept safe. NEVER SHARE THIS FILE.

      The **_id_rsa.pub_** file is the public key that we will be importing into as a keypair into AWS to enable access to CDeep3M instances.

   1. Type (be sure to type the period):        
      ```Bash               
      explorer .
      ```
      to see the files in a browser. 

      The public key is circled in red below.

      ![Terminal showing ssh key generation and explorer window showing public key](images/windows_sshkey.png)

 * For Mac:
   1. Open the Terminal app. This can be done by pressing both the 'command' key (it is left of space bar with ⌘ on it) and the space bar to open the 'Spotlight Search'.

      ![Spotlight search](images/spotlightsearch.png)
      
      In the 'Spotlight Search' type:
      ```Bash 
      terminal
      ```
      and hit enter/return     
      http://www.wikihow.com/Open-a-Terminal-Window-in-Mac

   1. In the terminal just opened type:
      ```Bash       
      ssh-keygen
      ```
      Follow instructions and enter a unique password.

   1. In the same terminal type:      
      ```Bash
      cd ~/.ssh
      ls
      ```
      to see a listing of files.

      The **_id_rsa_** file is your private key and should be kept safe. NEVER SHARE THIS FILE.

      The **_id_rsa.pub_** file is the public key we will be importing into as a keypair into AWS to enable access to CDeep3M instances. To find this directory open 'Spotlight Search', type:   
      ```Bash
      ~/.ssh
      ```
      and hit enter.

 * For Linux:
   1. Open a terminal and at the command line type:    
      ```Bash
      ssh-keygen
      ```
      Follow instructions and enter a unique password.

   1. In the terminal type:     
      ```Bash
      cd ~/.ssh
      ls
      ```
      to see a listing of files.

      The **_id_rsa_** file is your private key and should be kept safe. NEVER SHARE THIS FILE.

      The **_id_rsa.pub_** file is the public key we will be importing into as a keypair into AWS to enable access to CDeep3M instances.