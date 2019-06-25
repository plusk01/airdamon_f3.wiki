# Setup ARM Toolchain

You can either use Ubuntu's `apt` package manager to get a (slightly outdated) ARM toolchain, or grab the latest toolcahin from https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads.

Download the toolchain, bunzip/untar, move to a sane location (`/opt/`) and edit your path:

```bash
$ tar jxvf gcc-arm-none-eabi-8-2018-q4-major.tar.bz2
$ sudo mv gcc-arm-none-eabi-8-2018-q4-major /opt/
$ echo 'export PATH="/opt/gcc-arm-none-eabi-8-2018-q4-major/bin:$PATH"' >> ~/.bashrc
```

# ST-Link-v2 and OpenOCD

Install `openocd`: `sudo apt install openocd`. (I got v0.9.0 in June 2019).

To start the debugger (using an [st-link-v2](https://www.google.com/search?q=stlinkv2+amazon&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjHnvvU_oTjAhXLg-AKHZr-AwUQ_AUIEigD&biw=1920&bih=903#imgrc=47X_yQx4ieuY7M:)):
```bash
$ openocd -f /usr/share/openocd/scripts/interface/stlink-v2.cfg -f /usr/share/openocd/scripts/target/stm32f4x.cfg
```

I've noticed that with the onboard debugger on the F3 Discovery board, I have to use
```bash
$ openocd -f /usr/share/openocd/scripts/interface/stlink-v2-1.cfg -f /usr/share/openocd/scripts/target/stm32f3x.cfg
```
