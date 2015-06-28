## Download and Install CodeSourcery ARM Toolchain (Compiler)

Download the compiler from <a href="https://sourcery.mentor.com/sgpp/lite/arm/portal/package9740/public/arm-none-eabi/arm-2011.09-69-arm-none-eabi-i686-pc-linux-gnu.tar.bz2">here</a>.

Then extract the compiler software into /opt/CodeSourcery directory.
```
root@linux:/home/user/Downloads$ mkdir /opt/CodeSourcery
root@linux:/home/user/Downloads$ cd /opt/CodeSourcery
root@linux:/opt/CodeSourcery$ tar xvf /home/user/Downloads/arm-2011.09-69-arm-none-eabi-i686-pc-linux-gnu.tar.bz2
```

Afterwards, set environment variables and verify that you have the correct arm-none-eabi-gcc in your system. If you do not set environment variables for the binaries, you will have to specify the toolchain path in CMakeLists.txt before compiling.
```
root@linux:/opt/CodeSourcery$ echo PATH=\"$PATH:/opt/CodeSourcery/arm-2011.09/bin\" >> /etc/environment
root@linux:/opt/CodeSourcery$ source /etc/environment
root@linux:/opt/CodeSourcery$ arm-none-eabi-gcc --version
arm-none-eabi-gcc (Sourcery CodeBench Lite 2011.09-69) 4.6.1
Copyright (C) 2011 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

## Download and Install STLink Flash Programmer Software
Create a directory named src and clone stlink software there. 
```
user@linux:~$ mkdir src
user@linux:~$ cd src
user@linux:~/src$ git clone git://github.com/texane/stlink.git
```

Go to the stlink directory and compile the software.
```
user@linux:~/src$ cd stlink
user@linux:~/src/stlink$ ./autogen.sh
user@linux:~/src/stlink$ ./configure
user@linux:~/src/stlink$ make
```

Create an stlink directory in /opt/, copy stlink executables there, and set necessary environment variables.
```
root@linux:~$ mkdir /opt/stlink
root@linux:~$ cd /opt/stlink
root@linux:/opt/stlink$ cp /home/user/src/stlink/flash/flash ./st-flash
root@linux:/opt/stlink$ cp /home/user/src/stlink/gdbserver/st-util .
root@linux:/opt/stlink$ echo PATH=\"$PATH:/opt/stlink\" >> /etc/environment
root@linux:/opt/stlink$ source /etc/environment
```