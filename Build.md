# Platform Requirement
* x86_64(**32 bits not supported**) or ARM(if you need ARM version, please contact us)
* OS: Ubuntu 14.04(**Will be dropped in the next release**) or Ubuntu 16.04 (**Virtual machine not supported**)
* CPU: **Intel core i5(4000+ series), Intel core i7(4000+ series)**

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 08-07-2018**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/3rdparty_lib_lean_x86_64_14.04_08-07-18.tar.gz?authorization=bce-auth-v1/d5982a7be6d84c7bb39c118d0b48cab8/2018-09-13T12:50:38Z/-1/host/64f6363eacd5e28ef0eb232aa75dd5606e0034f40a584dc6840065589b0f28b6)
  * Ubuntu 16.04(**Updated 08-07-2018**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/3rdparty_lib_lean_x86_64_16.04_08-07-18.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-09-06T06%3A59%3A32Z%2F-1%2Fhost%2Fb554606dc83d65d2f8a7715a5c80a65430764c7850fd64181011517281ffcf41)
* Run the following command to install dependencies from `3rdparty_lib_lean.tar.gz`:
  ```bash
  mkdir ~/XP_release
  tar -xvf [3rdparty_lib_lean_mmddyyy.tar.gz] -C ~/XP_release
  source 3rdparty_lib_lean/update.sh
  ```
# Pre-built libraries
* Download pre-built libraries according to your OS:
  * Ubuntu 14.04(Updated 08-20-2018):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/lib_x86_64_180807.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-09-06T06%3A57%3A06Z%2F2592000%2Fhost%2F4f43cfa2e35685c8118b19bd5e8bf161586982d7b7c6171df63023e3fed54115)
  * Ubuntu 16.04(Updated 08-20-2018):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/lib_x86_64_180807.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-09-06T06%3A59%3A57Z%2F-1%2Fhost%2Fc9bfab356490a49ef430cc8db717481ccc87c737cdcaf066baed9222ddcb34d2)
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
