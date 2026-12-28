# Core Elements

### Kernel
Provides access to hardware by using kernel modules (drivers).

### Root User
UID 0 has all capabilities

### Drivers
Drivers => Kernel Modules
Drivers are presented as kernel modules and loaded on-demand.
Most device nodes are represented by files in /dev, which present a user space interface to the drivers.

- Many devices only send bytes to a peripheral on the computer, or receive bytes from the peripheral.
- Such devices work like pipes, and for that reason work well as character devices.
- Other devices work like files: what you write to a specific location can later be retrieved from the same location. These devices are represented by block devices.
- Network devices are more complex as they work with packets, instead of streams of bytes. These devices are controlled by the ioctl() system call, which permits for more advanced operations, and for that reason doesn't work well with either block or character devices.
- Video adaptors also don't have devices nodes; the kernel writes directly to the memory of the video adaptor as this is faster.

### Glibc

GNU C Library
Implements the C standard library; contains standard function written in C.

### Shell
User interface for passing commands to the operating system.
Bash as standard.
Bash => Bourne Again SHell.
Based on Bournce Shell introduced with UNIX in 1979.

