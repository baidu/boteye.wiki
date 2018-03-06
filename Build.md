# Platform Requirement
* x86_64(**32 bits not supported**) or ARM(if you need ARM version, please contact us)
* OS: Ubuntu 14.04 or Ubuntu 16.04 (**Virtual machine not supported**)
* CPU: **Intel core i5(4000+ series), Intel core i7(4000+ series)**

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-03-06T09%3A42%3A04Z%2F2592000%2Fhost%2F73a9b5b6c49dc0d8675bfcf7c420faf7562d6ecb88d848c8e1c0ecf765999543)
  * Ubuntu 16.04(**Updated 12-26-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2F3rdparty_lib_lean_12-26-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-03-06T09%3A43%3A08Z%2F2592000%2Fhost%2Ffe201a83fda19432020d669a4189c7ade089dc11642ac911995b6c3fffe23ad7)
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
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-03-06T09%3A42%3A38Z%2F2592000%2Fhost%2F20eacb682e3148f32f2a5ab627ae05a5b5526c25b9cc3fe5a9ac8bdb1a9b349c)
  * Ubuntu 16.04(Updated 12-26-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-03-06T09%3A43%3A34Z%2F2592000%2Fhost%2F4d9220e4e7e4faade508e8e8e451544fc44273620390dddd3d5c45d856c2c27f)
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
