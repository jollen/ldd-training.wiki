Welcome to the ldd-training wiki!

# Command File

## Uboot

```
set bootargs console=ttyS0 root=/dev/ram0 rw ramdisk=8192 mem=60M
bootm 30f00000 32000000
```

## Ubuntu

Use 32-bit libsdl:

```
$ sudo apt-get install libsdl1.2-dev:i386
```

# 能力測驗

* http://blog.csdn.net/lhhero701/article/details/51171948
* http://cinterviewquestionandanswer.blogspot.tw/2014/06/linux-device-driver-interview-question.html