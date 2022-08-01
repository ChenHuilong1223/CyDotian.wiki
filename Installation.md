##### Open a terminal and follow the steps below to enter the command.

mkdir ~/CyDotian # or any directory of your choice.

cd ~/CyDotian

##### Manually download the "CyDotian" package

![2022-08-01_190940](https://user-images.githubusercontent.com/77657266/182144573-00912434-04b3-4804-a179-76d02fc5de16.jpg)

##### Put "CyDotian.zip" into the newly created folder "CyDotian".  Then enter the following command.

chmod 775 CyDotian-main.zip

unzip CyDotian-main.zip

cd CyDotian-main

make

##### Or, if your server is available, you can use the following command. Instead of downloading it manually.

git clone https://github.com/ChenHuilong1223/CyDotian.git

cd CyDotian

make

##### If you see the following result output in the terminal, the installation is successful.

gcc -g -std=c99 bpRepeatScan.c -o bpRepeatScan

gcc -g -std=c99 aaRepeatScan.c -o aaRepeatScan