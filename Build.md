# Platform Requirement
* x86_64(**32 bits not supported**) or ARM(if you need ARM version, please contact us)
* OS: Ubuntu 14.04 or Ubuntu 16.04 (**Virtual machine not supported**)
* CPU: **Intel core i5(4000+ series), Intel core i7(4000+ series)**

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-26T23%3A46%3A43Z%2F2592000%2Fhost%2Fc48c1d23d6adb1c74f1a1ce755497133de5f379a16d29f1afa12d1664a1fd440)
  * Ubuntu 16.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-26T23%3A47%3A50Z%2F2592000%2Fhost%2Fd8c0d2e45bacb35f1f247e47c2708a908ecc89e17b98eeb1281aeb443abbf00f)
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
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-26T23%3A46%3A02Z%2F2592000%2Fhost%2Fd9dd2bbb5349b94772c2927343bde88da7a676b637c16e0d0e9022dd765a6ff2)
  * Ubuntu 16.04(Updated 12-26-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-26T23%3A48%3A13Z%2F2592000%2Fhost%2F30e8cc720d8940e5aec0bf9b131c730fb4ce1a0bee4233e8342aa6e3854058c1)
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
