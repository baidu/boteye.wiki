# Platform Requirement
* x86 or ARM
* OS: Ubuntu 14.04 or Ubuntu 16.04

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 11-13-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2F3rdparty_lib_lean_11-13-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-18T07%3A48%3A14Z%2F2592000%2Fhost%2F7addadb59fc1627361eddb42f5d44bb4e920ada4a62953a02fcde8c904253395)
  * Ubuntu 16.04(**Updated 11-13-2017**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2F3rdparty_lib_lean_11-13-17.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-18T07%3A49%3A23Z%2F2592000%2Fhost%2Fc4d17077715ddd75827e5bda9a4191ed9b36c88ce63fe58676d5eef22562bf59)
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
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_14%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-18T07%3A48%3A53Z%2F2592000%2Fhost%2Fad3dda13c34ca3cc9f9b4ae3115f6e5ed5cfcf3e90fd2eb5391804c1a667b947)
  * Ubuntu 16.04(Updated 11-13-2017):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product%2Fubuntu_16%2Flib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2017-12-18T07%3A49%3A57Z%2F2592000%2Fhost%2Fe48885b07275db34dc160be1753dff7b47e50ff36b54dc9ae60d844d64e06e89)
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
