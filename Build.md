# Platform Requirement
* x86_64(**32 bits not supported**) or ARM(if you need ARM version, please contact us)
* OS: Ubuntu 14.04 or Ubuntu 16.04 (**Virtual machine not supported**)
* CPU: **Intel core i5(4000+ series), Intel core i7(4000+ series)**

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-04-09T05%3A20%3A17Z%2F2592000%2Fhost%2Fcf7b4f47134a6e9c64577a905676766289fd8c9ff315bc63deffe1856a23efa7)
  * Ubuntu 16.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-04-09T05%3A22%3A21Z%2F2592000%2Fhost%2F745671c8f5aec956563ffd71037cdb8e5b80a7294f35d818ddf7a68ce4ee967c)
* Run the following command to install dependencies from `3rdparty_lib_lean.tar.gz`:
  ```bash
  mkdir ~/XP_release
  tar -xvf [3rdparty_lib_lean_mmddyyy.tar.gz] -C ~/XP_release
  source 3rdparty_lib_lean/update.sh
  ```
* Run the following command to install additional dependencies:
  ```bash
  sudo apt-get install libboost-all-dev
  ```
* Install eigen-3.2.4
  * Download eigen-3.2.4 from [here](http://bitbucket.org/eigen/eigen/get/3.2.4.tar.bz2)
  * Go to the download folder and execute the following command:
  ```bash
  tar -xvjf eigen-eigen-10219c95fe65.tar.bz2
  cd eigen-eigen-10219c95fe65/
  mkdir build
  cd build
  cmake ..
  make -j2
  sudo make install
  ```

# Pre-built libraries
* Download pre-built libraries according to your OS:
  * Ubuntu 14.04(Updated 12-26-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-04-09T05%3A20%3A40Z%2F2592000%2Fhost%2Fce5763827ad97cd928e5de575478b2d3da98a49c68f1398e7d582801e8a2f277)
  * Ubuntu 16.04(Updated 12-26-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-04-09T05%3A22%3A37Z%2F2592000%2Fhost%2Fc90d85f872f669299b0d4cffb128fa5673239a0ff02a5dd4b4bc92fb8036c725)
* Run the following command to extract it to your root directory(make sure the entire folder is included in the root directory, not just the contents within):
  ```bash
  tar -xvf lib_x86_64.tar.gz
  ```

# Build
Go to the root directory and execute the following commands:
```bash
    cd apps
    mkdir build
    cd build
    cmake ..
    make -j2
```
