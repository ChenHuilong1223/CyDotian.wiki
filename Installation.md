# Documentation

The online documentation is located at the [[GitHub Wiki](https://github.com/ChenHuilong1223/CyDotian/wiki)](https://github.com/ChenHuilong1223/CyDotian/wiki).
Open a terminal and follow the steps below to enter the command.

mkdir ~/CyDotian # or any directory of your choice.

cd ~/CyDotian

# Put “CyDotian_Linux_Source_Code_V1.0.zip” into the newly created folder “CyDotian”.

unzip CyDotian_Linux_Source_Code_V1.0.zip

cd ./bin; make; cd ../

# If you see the output below, the installation was successful.
gcc -g -std=c99 bpRepeatScan.c -o bpRepeatScan

gcc -g -std=c99 aaRepeatScan.c -o aaRepeatScan

gcc -g -std=c99 slidingWindow.c -o slidingWindow


