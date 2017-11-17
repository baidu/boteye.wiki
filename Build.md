# Platform Requirement
* x86 or ARM
* OS: Ubuntu 14.04 or Ubuntu 16.04

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 11-13-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/3rdparty_lib_lean_11-13-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-11-15T17%3A24%3A16Z%2F2592000%2Fhost%2F52a186c49db3c231cfe083058d8e375c93427953079291fd531d2168a12c7b43)
  * Ubuntu 16.04(**Updated 11-13-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/3rdparty_lib_lean_11-13-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-11-15T17%3A27%3A32Z%2F2592000%2Fhost%2Fb1aa8a08ddee8b04f95992531c73d2c08c2ce62f32a980c79b21c27050077020)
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
  * Ubuntu 14.04(Updated 11-13-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/lib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-11-15T18%3A00%3A15Z%2F2592000%2Fhost%2F41153949af21550020a96b07a1a6420c704a6182318eb928d07810950b9adc5a)
  * Ubuntu 16.04(Updated 11-13-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/lib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-11-15T18%3A01%3A27Z%2F2592000%2Fhost%2F2134b610243bdd7973b1a0fcffc5b41e2dbfbb40254d25e363772b1701eec51b)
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
