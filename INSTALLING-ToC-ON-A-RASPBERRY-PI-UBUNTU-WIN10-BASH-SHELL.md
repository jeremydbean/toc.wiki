### PRE-INSTALL APP REQUIREMENTS:

Open terminal (Ctrl + Alt + T) and do the following: <br> <br>
> `sudo apt update` <br>
> `sudo apt upgrade -y` <br>
> `sudo apt-get update -y` <br>
> `sudo apt install csh -y` <br>
> `sudo apt-get install build-essential -y` <br>
> `sudo apt-get install telnet -y` <br>
> `sudo apt-get install git -y` <br>
> `sudo apt-get install lnav -y` <br>
> `sudo apt-get install libcurl4-openssl-dev -y` <br>
> `sudo apt-get install libcurl4-dev -y` <br>

### COPYING OVER TOC FROM GITHUB:

* NOTE:  Before beginning, ToC is on a private Githib, you have to create a github.com account, and request from j@jeremybean.com access, or the login portion of the **git clone** command below will not work.

Open terminal<br> <br>
`cd ~` <br>
`sudo git clone http://www.github.com/jeremydbean/toc.git`<br>
`cd toc`<br>
`sudo git config credential.helper store` <br>
`sudo git pull` <br>
* NOTES: 
     - Login is your GitHub account: username is email.<br>
     - You should only be prompted once for login and password due to credential.helper.  After that, you can use all git commands without having to re-enter your Github credentials.<p>



### STARTING THE MUD:

`cd ~` <br>
`sudo chown -R username:password toc` <br>
`sudo chmod -R 755 toc` <br>
`cd toc` <br>
`cd src` <br>
`rm *.o` <br>
`make` <br>
`cp merc ../area` <br>
`cd ../area` <br>
`./merc 9000 &` <br>
   - NOTE: Don't forget the  **&** at the end of the command above, or the MUD will shut down if you log off! <p><p>


### TESTING THE MUD:

Open a new terminal window <br>
`telnet localhost 9000`



### WAYS TO MAKE MUD OPEN EASILY:

`sudo nano ~/.bashrc`
* Scroll all the way to the bottom, hit enter a couple times, and add the following line:
`cd /home/pi/ToC/area`
* Hit: Ctrl + X, Y, ENTER

* Every time you open a terminal window, you will be in the areas directory.
Simply type **./merc 9000 &** (or, hit the "Up" key and it's usually the last command used), and hit ENTER.<p><p>

NOTE: To both view the MUD log on the terminal, AND log to file, add the following command to the ~/.bashsrc file:

cd area
./merc 9000 2>&1 | tee -a ../log/logfile_$(date '+%Y-%m-%d-%H').txt



### OTHER COMMANDS:

* ps ux : views all running processes. First number listed after pi is the 'Process ID' last line is the description.<p> 

* If you need to force kill the MUD,<br>
     Type:<br> 
`         ps ux`
<p>

**The MUD looks something like:**


<table border="1" cellpadding="0">
    <tr>
        <td><font size="2"><b><u>USER</u></b><b> </b></font></td>
        <td><font size="2"><b><u>PID</u></b><b> </b></font></td>
        <td><font size="2"><b><u>%CPU</u></b><b> </b></font></td>
        <td><font size="2"><b><u>%MEM</u></b><b> </b></font></td>
        <td><font size="2"><b><u>VSZ</u></b><b> </b></font></td>
        <td><font size="2"><b><u>RSS</u></b><b> </b></font></td>
        <td><font size="2"><b><u>TTY</u></b><b> </b></font></td>
        <td><font size="2"><b><u>STAT</u></b><b> </b></font></td>
        <td><font size="2"><b><u>START</u></b><b> </b></font></td>
        <td><font size="2"><b><u>TIME</u></b><b> </b></font></td>
        <td><font size="2"><b><u>COMMAND</u></b><b> </b></font></td>
    <tr>
        <td><font size="2">pi</font></td>
        <td><font size="2"><b>1652</b></font></td>
        <td><font size="2">.07</font></td>
        <td><font size="2">1.0</font></td>
        <td><font size="2">12528</font></td>
        <td><font size="2">10024</font></td>
        <td><font size="2">pts/0</font></td>
        <td><font size="2">S</font></td>
        <td><font size="2">11:21</font></td>
        <td><font size="2">0:02</font></td>
        <td><font size="2">./merc 9000</font></td>
    </tr>
</table><p>

* Find the **PID** (the 1652 number in the example) for **COMMAND**  "./merc 9000"
     * Type: 
         `kill 1652`
     * _NOTE: The PID will be different each time, so be sure to ps ux to ensure it's the MUD you kill._