# Platform Requirement
* x86_64(**32 bits not supported**) or ARM(if you need ARM version, please contact us)
* OS: Ubuntu 14.04 or Ubuntu 16.04 (**Virtual machine not supported**)
* CPU: **Intel core i5(4000+ series), Intel core i7(4000+ series)**

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-07-17T09%3A05%3A50Z%2F2592000%2Fhost%2Fffdf350d609fc2fe6f7e87312f6f5ae336f04439415e847a6d271347bc89f212)
  * Ubuntu 16.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-07-17T09%3A06%3A43Z%2F240%2Fhost%2F86fc4a5a236a4356e802ec7c354137106c1ef628f3ebaae51a616e00c8e82858)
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
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/lib_x86_64_171227.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-07-17T09%3A06%3A15Z%2F2592000%2Fhost%2F37ef1baa6a02128ae06618d9c8ee92622d7bcb4d437a53aacdc010cda7049386)
  * Ubuntu 16.04(Updated 12-26-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/lib_x86_64_171227.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-07-17T09%3A07%3A08Z%2F2592000%2Fhost%2Fd7eab1be78d1fcf63bc949df63ce9784416d322107eea9212f2c220816b19a15)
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
