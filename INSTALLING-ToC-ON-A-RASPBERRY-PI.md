## RASPBERRY PI PREREQUIREMENTS:

Open terminal and do the following:
* sudo apt install csh
* sudo apt-get install build-essential
* sudo apt-get install telnet
* sudo apt update
* sudo apt upgrade


## COPYING OVER TOC FROM GITHUB:

* Open terminal
> - cd ~
> - sudo git clone http://www.github.com/jeremydbean/ToC.git
> - cd ToC
> - sudo git config credential.helper store
> - sudo git pull [Login is your GitHub account: username is email.)
* Should only be prompted once for login and password due to credential.helper


## STARTING THE MUD:

> - cd ~
> - sudo chown -R pi:pi ToC
> - sudo chmod -R 755 ToC
> - cd ToC
> - cd src
> - rm *.o
> - make
> - cp merc ../area
> - cd ../area
> - ./merc 9000 &
>      - [Don't forget the & above, or the MUD will shut down if you log off)


## TESTING THE MUD:

* open a new terminal window
> * telnet localhost 9000
> * Level 70 IMP login is:
>     * login: Pimmortal
>     * password: toc8131010


## WAYS TO MAKE MUD OPEN EASILY:

> - sudo nano ~/.bashrc
* Add the following line to the bottom
> - cd /home/pi/ToC/area
* Ctrl + X, Y, ENTER

* Every time you open a terminal window, you will be in the areas directory.
Simply type ./merc 9000 & (or, hit the "Up" key and it's usually the last command used), and hit ENTER.
OTHER COMMANDS:

* ps ux : views all running processes. First number listed after pi is the 'Process ID' last line is the description. 
* The MUD looks something like: 
***
USER       PID   %CPU %MEM  VSZ  RSS    TTY    STAT  START   TIME   COMMAND <br>
pi         #####  0.7  1.0  12528 10024 pts/0    S    11:21   0:02 ./merc 9000<br>
***
* If you need to force kill the MUD, type 'ps ux' 
* Find the process ID (the #### number in the example) for > './merc 9000'
     * Type > 'kill #####'