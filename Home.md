### License

Copyright (c) 2016

Yixin Zhu, Chenfanfu Jiang, Yibiao Zhao, Demetri Terzopoulos and Song-Chun Zhu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

If the code is used in an article, the following publication shall be cited:

@InProceedings{CVPR16_Chair,
author = {Yixin Zhu, Chenfanfu Jiang, Yibiao Zhao, Demetri Terzopoulos and Song-Chun Zhu},
title = {ChairPerson: Inferring Forces and Learning Human Utilities From Videos},
booktitle = {IEEE Conference on Computer Vision and Pattern Recognition (CVPR)},
year = {2016}}

# Usage

You can use the pre-configured code in a virtual machine provided below, or compile from the source.

## 1. Use Virtual Machine

The virtual machine file can be open by VMWare Workstation (tested), or VirtualBox (untested).

```bash
username: chair
password: person
hostname: cvpr
```
Configuration: 4 cores + 8GB memory

## 2. Compile from Source

### 2.1 Install openvdb

Dependencies
```bash
sudo apt-get install build-essential cmake git liblog4cplus-dev libboost-all-dev libglew-dev 
libopenexr-dev libtbb-dev libghc-zlib-dev doxygen libcunit1-dev libcppunit-dev libglfw-dev 
freeglut3-dev texlive-full python-dev python-numpy libpython-all-dev
```

Compile c-blosc
```bash
cd c-blosc
mkdir build
cd build
cmake ..
make
sudo make install
```

Build openvdb
```bash
cd openvdb
make all -j4 # 4 is the number of cores of your computer
```

Test
```bash
make test
```

Install
```bash
sudo make install
```

### 2.2 Install and Run HumanReconstruction
```bash
cd HumanReconstruction
cmake .
make
./HumanReconstruction
```