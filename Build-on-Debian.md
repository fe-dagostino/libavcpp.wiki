In the following operation we are supposing to work with Linux Debian based distribution

Other dependencies

apt-get install build-essential
apt-get install doxygen
apt-get install make cmake cmake-gui
apt-get install yasm
apt-get install libopenjpeg2 libopenjpeg-dev libopenjpeg2-dbg
apt-get install libfreetype6-dev
apt-get install libpulse-dev
apt-get install libpng12-dev
apt-get install zlib1g-dev
apt-get install frei0r-plugins      // 1.1.22git20091109-1.1 minimalistic plugin API for video effects, plugins collection
apt-get install frei0r-plugins-dev  // 1.1.22git20091109-1.1 minimalistic plugin API for video effects, header files

In order to complete build libav it also required libmp3lame downloadable from http://lame.sourceforge.net/ just download packeges for the specific environment and install it.

```
wget http://netcologne.dl.sourceforge.net/project/lame/lame/3.99/lame-3.99.5.tar.gz
tar zxvf lame-3.99.5.tar.gz
cd lame-3.99.5/
./configure
make
sudo make install
```

**LibAV** - *http://libav.org/*

Current version of libav++ has been tested on libav branch 0.8b2.

```
git clone git://git.libav.org/libav.git
cd libav
git checkout v0.8b2
```

With the following we will configure LibAV under LGPL license, using GLP license will impact
also on libav++, so take care of license you want to use.

```
./configure --arch=x86_64 --cpu=x86_64 --disable-debug --enable-version3 --disable-static --enable-shared --enable-runtime-cpudetect --enable-hardcoded-tables --enable-libmp3lame --enable-libpulse --enable-libfreetype --enable-libopenjpeg --enable-avfilter --enable-frei0r
make
sudo make install
```


**FEDLibrary** - *http://sourceforge.net/projects/fedlibrary/*
```
git clone git://git.code.sf.net/p/fedlibrary/git fedlibrary
cd fedlibrary 
mkdir build 
cd build
cmake ../ -DFORCE_PIC=ON 
make 
make install 
ldconfig 
cd ../../ 
```

**libav++** - *https://github.com/fe-dagostino/libavcpp*
```
git clone https://github.com/fe-dagostino/libavcpp.git libav++ 
cd libav++ 
git checkout 3.2.1
mkdir build 
cd build
cmake ../  
make 
make install 
ldconfig 
cd ../../ 
```





