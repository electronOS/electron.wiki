# ABOUT

electron is a free and open-source kernel, which is also unlicensed. 

Run build.sh to build the latest kernel, after making tweaks.

The main kernel is in source/kernel.c and the boot file is in source/boot.asm. 

# CORE-UTILS

core-utils is a set of utilities for the electron kernel. By default, it includes the following commands. 

about - about info

shutdown - shutdown electron

clear - clear screen

# LICENSE

THIS KERNEL IS IN THE PUBLIC DOMAIN. YOU ARE NOT ALLOWED TO PUT IT UNDER ANY LICENSE IN ANY WAY. WARRANTIES HOWEVER, ARE ALLOWED. 

# DEVELOPERS

ANYONE CAN CONTRIBUTE TO ELECTRON. YOU ARE FREE TO DO WHAT YOU WISH WITH IT. IT IS RECOMMENDED TO SHARE YOUR CHANGES THROUGH THE OFFICIAL GITHUB, BUT THIS IS NOT REQUIRED. 

# WHO, WHAT, WHEN

electron was created by iH8Ra1n in 2018. It is a free and open source kernel, which is also unlicensed. 

# SYSCALLS

```c
SET_ALIVE(int i);
```
set ALIVE to i. (shutdown if not 0)

```c
add_module(int port, inptr ptr);
```
add kernel module. ptr is a pointer to a function. 

```c
run_module(int port, int i);
```
launch kernel module at port, pass argument i. 

```c
shutdown();
```
kill the kernel


# STANDARD

ALL modules have to set mod_success to 1 upon succeeding, for electron to know it exited correctly. 

void functions do not look like this:

```c
void func(void){};
```

void functions look like this:

```c
void func() {};
```

(arguments are fine)

if statements, or anything that uses {}, start on the SAME line, use a space between the () and {}, and have a ; after 
}. 

# REQUIREMENTS

x86 CPU

16MB of RAM

VGA

# DOWNLOAD

Download the latest source code using the following button. 

[LATEST SOURCE CODE](https://codeload.github.com/electronOS/electron/zip/master)