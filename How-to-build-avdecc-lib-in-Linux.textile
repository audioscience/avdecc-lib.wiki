Assume the contents of this repository are in a folder named avdecc-lib.
In: avdecc-lib/jdksavdecc-c/
Do
cmake .
make -f Makefile
Do
aptitude install libpcap-dev
aptitude install libreadline-dev
You may also need to install libedit and gcc as listed in the Linux prerequisites on the main page, but I didn't have to in Ubuntu 18.04.1 "Bionic Beaver" since I already had them.
In: avdecc-lib/
 -Which contains the controller and jdksavdecc-c folders and LICENSE file, etc.
Do
cmake .
make -f Makefile
