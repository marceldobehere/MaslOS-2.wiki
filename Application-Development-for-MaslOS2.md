Here are the most important things to start developing a program for MaslOS2.

## Basics
MaslOS2 is written in mostly C++. 
Most programs are therefore also in C++.

The code for programs and modules is located in the `programs` and `modules` folders respectively.

Programs are normal userspace programs and modules run in kernel-space. Modules are meant for drivers and important things.
Most applications should be programs! (Also the modules are not very fleshed out yet)


## Creating your first program
* Firstly, create a folder in the `programs` folder.
  * NOTE: The folder name will also be the application name.
* Create or copy over the `GNUmakefile` from any other program essentially. 
  * It should only consist of one line, it being `include ../program.mk`.
  * You can change it of course, but for most programs it should be fine.
* Create a `main.cpp` file. (Can also be a .c file if you want)
* Add your main function `int main(int argc, char** argv) {}`
* Enter your shell and run the `./CRUN.sh` file. (Or `./CRUN_KVM.sh` if you have kvm enabled, which is much faster)
* Hopefully the OS should compile just fine and you should be able to find your application in the `programs` folder in the explorer, which you can launch with F10.

## Other basics
To compile the os you can use `./CRUN.sh` or `./CRUN_KVM.sh`.

This should be used when you compile it initially and if you have any major changes. 

Otherwise you can just use `./RUN.sh` or `./CUN_KVM.sh` respectively. They don't recompile the entire OS every time, which makes it much faster!



## Stdio

## Memory Management

## IPC

## File IO

## Syscalls

## Window Stuff

## GUI Stuff

## Dialogs

## Other imporant things

## Libm (the std lib)

## Sound
There is no Sound-API for MaslOS2 yet.

## Networking
There is no Networking in MaslOS2 yet. :(
