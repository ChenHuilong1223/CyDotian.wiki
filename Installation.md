###### Open a terminal and follow the steps below to enter the command.

```shell
$ mkdir ~/CyDotian # or any directory of your choice.

$ cd ~/CyDotian
```

###### Manually download the ["CyDotian" package](https://github.com/ChenHuilong1223/CyDotian).

![2022-08-01_190940](https://user-images.githubusercontent.com/77657266/182195228-6585dc18-72c8-4335-a721-f99265c534fa.jpg)

Or download directly from https://github.com/ChenHuilong1223/CyDotian/releases/download/V1.0/CyDotian-main.zip url.

###### Put "CyDotian.zip" into the newly created folder "CyDotian".  Then enter the following command.

```shell
$ chmod 775 CyDotian-main.zip

$ unzip CyDotian-main.zip

$ chmod -R 775 CyDotian-main

$ cd CyDotian-main

$ make
```

###### Or, if your server is available, you can use the following command. Instead of downloading it manually.

```shell
$ git clone https://github.com/ChenHuilong1223/CyDotian.git

$ cd CyDotian

$ make
```

###### If you see the following result output in the terminal, the installation is successful. Installation time is theoretically instantaneous.

gcc -g -std=c99 bpRepeatScan.c -o bpRepeatScan

gcc -g -std=c99 aaRepeatScan.c -o aaRepeatScan

gcc -g -std=c99 slidingWindow.c -o slidingWindow
