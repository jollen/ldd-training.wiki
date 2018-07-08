## 環境安裝

### mkimage

```
$ sudo apt-get install u-boot-tools
```

### 32-bit ubuntu

```
$ sudo dpkg --add-architecture i386
$ sudo apt-get update
$ sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386
$ sudo apt-get install gcc-multilib
$ sudo apt-get install libsdl1.2debian:i386
```

## uboot command line

```
set bootargs root=/dev/ram0 rw console=ttyS0,115200 mem=60M ramdisk=16384; bootm 30f00000 32000000
```

## gdb

執行 gdb：

```
$ cd <path-to-kernel>
$ /usr/local/arm/bin/arm-linux-gdb ./vmlinux
```

除錯指令：

```
target remote localhost:1234
b sys_open
c
```

## debug memory errors

```
watch cdata
p cdata
x/4b cdata
```

## Next

* 使用 [Raspberry Pi QEMU](https://github.com/dhruvvyas90/qemu-rpi-kernel)
* [Remote Desktop](https://linode.com/docs/applications/remote-desktop/install-vnc-on-ubuntu-16-04/)