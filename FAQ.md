When you are trying to compile esp-open-sdk or build your firmware, you may face some errors as below.

* configure: error: missing required tool: makeinfo
Install texinfo by running the following commond to fix it:
```c
sudo apt-get install texinfo
```
* cannot create autom4te.cache
This is a permission problem, change the permission of directory esp-open-sdk/ to 777. Input the following commond on terminal:
```c
sudo chmod 777 -R /opt/esp-open-sdk
```
* configure: error: could not find GNU awk
```c
sudo apt-get install gawk
```
* configure: error: could not find GNU libtool >= 1.5.26
```c
sudo apt-get install libtool
```
If it dosen't work, install libtool-bin:
```c
sudo apt-get install libtool-bin
```
* configure: error: could not find curses header, required for the kconfig frontends
```c
sudo apt-get install libncurses5-dev
```
* configure: error: expat is missing or unusable
```c
sudo apt-get install libexpat1-dev
```
* configure: error: could not find GNU automake >= 1.10
```c
sudo apt-get install automake
```
* When you compile the esp-open-sdk, occurs some errors like the following screenshot:

![](https://camo.githubusercontent.com/07b03c8c3cc241f7de55643b0e33503de7be004e/687474703a2f2f7777332e73696e61696d672e636e2f6d773639302f39393962616265336a773166326b6b3269377365646a323070323065313736692e6a7067)

ust ignore it, execute make STANDALONE=y again, it will be ok then.