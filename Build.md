# Platform Requirement
* x86_64(**32 bits not supported**) or ARM(if you need ARM version, please contact us)
* OS: Ubuntu 14.04 or Ubuntu 16.04 (**Virtual machine not supported**)
* CPU: **Intel core i5(4000+ series), Intel core i7(4000+ series)**

# Dependency Installation
* Download `3rdparty_lib_lean` according to your OS:
  * Ubuntu 14.04(**Updated 08-07-2018**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/3rdparty_lib_lean_x86_64_14.04_08-07-18.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-08-20T04%3A59%3A34Z%2F259200%2Fhost%2Fa882fe7f264a25402732362ce89f390923caf66a43b394554a8d41c0c5ec1d53)
  * Ubuntu 16.04(**Updated 08-07-2018**): [3rdparty_lib_lean.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/3rdparty_lib_lean_x86_64_16.04_08-07-18.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-08-20T05%3A00%3A49Z%2F2592000%2Fhost%2F8b2d17b2b474a79041401f1678f624f769989fbc2ffe62bea0ab4e3a8402e880)
* Run the following command to install dependencies from `3rdparty_lib_lean.tar.gz`:
  ```bash
  mkdir ~/XP_release
  tar -xvf [3rdparty_lib_lean_mmddyyy.tar.gz] -C ~/XP_release
  source 3rdparty_lib_lean/update.sh
  ```
# Pre-built libraries
* Download pre-built libraries according to your OS:
  * Ubuntu 14.04(Updated 08-20-2018):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_14/lib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-08-20T05%3A00%3A15Z%2F2592000%2Fhost%2F1677ebb266c3824de2f185ce7790e2b2f402cc1d2e12dac14ea6d92ca91ef16b)
  * Ubuntu 16.04(Updated 08-20-2018):
  [lib_x86_64.tar.gz](http://xteam.bj.bcebos.com/Product/ubuntu_16/lib_x86_64.tar.gz?authorization=bce-auth-v1%2Fd5982a7be6d84c7bb39c118d0b48cab8%2F2018-08-20T05%3A01%3A16Z%2F2592000%2Fhost%2F9a85d831f824e8b1c1a2714468191455fc608ef12e32f23b06484ce4ab93be97)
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
