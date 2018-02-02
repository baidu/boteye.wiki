# Platform Requirement
* x86_64(**32 bits not supported**) or ARM(if you need ARM version, please contact us)
* OS: Ubuntu 14.04 or Ubuntu 16.04 (**Virtual machine not supported**)
* CPU: **Intel core i5(4000+ series), Intel core i7(4000+ series)**

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-02-02T04%3A26%3A44Z%2F2592000%2Fhost%2F5d1d2074d259007ac0c306567c03dbeca523ff2ecb0b1c6ec6c63c4f7316116b)
  * Ubuntu 16.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-02-02T04%3A28%3A08Z%2F2592000%2Fhost%2Fe66398e19187d2df34e70a552246b30c0b60a4b73c9ed74c047ba7577fe031dc)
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
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-02-02T04%3A27%3A11Z%2F2592000%2Fhost%2F6a54eda68cfbb9ae252698e0176ec4ff6d16e908b1bf6da051ce3030cb8e71f4)
  * Ubuntu 16.04(Updated 12-26-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-02-02T04%3A28%3A29Z%2F2592000%2Fhost%2Fc9ebaf9bbff3033e3a1e7833ab1ec1d0b07031479cf42e046fdc4b0f8b7c77eb)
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
