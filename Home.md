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

```bash
@InProceedings{cvpr2016chair,
    author = {Zhu, Yixin and Jiang, Chenfanfu and Zhao, Yibiao and Terzopoulos, Demetri and Zhu, Song-Chun},
    title = {Inferring Forces and Learning Human Utilities From Videos},
    booktitle = {IEEE Conference on Computer Vision and Pattern Recognition (CVPR)},
    year = {2016}}
```

# Usage

You can use the pre-configured code in a virtual machine provided below, or compile from the source.

Unless otherwise stated, the default operating system is Ubuntu 14.04.

If you have a problem on the code provided in this repo, please use the issue tracker instead of sending authors emails. For questions regarding the paper, you can reach out to the authors: Yixin Zhu (yixin.zhu@ucla.edu) and Chenfanfu Jiang (cffjiang@cs.ucla.edu).

## 1. Use Virtual Machine

The virtual machine file can be open by VMWare Workstation (tested), or VirtualBox (untested). The code is stored in folder
```bash
~\Development\ChairPerson
```

[VirtualMachine](https://onedrive.live.com/redir?resid=E8CE68B8B04904CA!4830&authkey=!APx-cHUobkrN9x4&ithint=file%2czip). File size before unzip is 6.3GB, and 14.2GB after unzip.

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
sudo apt-get install build-essential cmake git liblog4cplus-dev libboost-all-dev
libglew-dev libopenexr-dev libtbb-dev libghc-zlib-dev doxygen libcunit1-dev 
libcppunit-dev libglfw-dev freeglut3-dev texlive-full python-dev python-numpy 
python-matplotlib libpython-all-dev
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

### 2.2 Collect Kinect Skeleton Data (Require Windows 8.1/10 Machine)
Download and collect skeleton using "Kinect v2 Skeleton Recorder" from
http://www.stat.ucla.edu/~yixinzhu/projects/cvpr15_tool/codedata.html

### 2.3 Convert Skeleton Data to Poly Format
Copy the needed skeleton text files from the previous step to "Txt2Poly" folder.

If there's only one file, rename the text file to "skeleton.txt", and run
```bash
python Convert_Skeleton_Data.py -i 'skeleton.txt' -s 1
```
where "i" is the input filename, -s is the plot flag (1 means it will plot the skeleton after computations).

If there're multiple files, please use Convert_Skeleton_Data_All.py with additional parameter "-r" to specify the range.

### 2.4 Install and Run HumanReconstruction

```bash
cd HumanReconstruction
cmake .
make
./HumanReconstruction
```

### 2.5 Run FEM Simulation

The simulation code is provided in binary form, due to the difficulties in compiling the source code. The binary FEM program requires gcc-4.9
```bash
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install gcc-4.9
```

Run the example
```bash
bash run.sh
```

Paramaters
```bash
-chair chair_cooked.obj # watertight scene
-human meat_cooked.obj # reconstructed human
-chair_cook chair_ls.dat # pre-computed levelset of scene
-human_cook human_ls.dat # pre-computed levelset of human
-chair_pointcloud chair_pc.obj # an output point cloud file representing the scene (just for visualization purposes)
-max_dt 1e-3
-solver_tolerance 1e-2
-scale_E 150
-collision_res 450
-bcc_volume_res 300
-bcc_dx 0.03
-friction_up_mid_interface 0.64
-friction_mid_bot_interface 0.07
-friction_up 0
-friction_mid 1e-3
-friction_bot 1e-3
-fps 12
-o output # output folder
-last_frame 120 # number of frames
-drag 50
-tx 0 -ty 3 -tz 0 # translation vector
-R11 1 -R12 0 -R13 0 -R21 0 -R22 1 -R23 0 -R31 0 -R32 0 -R33 1 # rotation matrix
-cook_levelset # whether to re-compute level-set
```

### 2.6 Parsing FEM simulation results and visualization
Dependency
```bash
sudo apt-get install python-colorama
```

Parsing and visualization
```bash
python Parse_Force.py -i 'output/ply/69.ply' -v -p
```
The results will be dumped into 'output/force' folder. A ply file colored with force data is also produced.

![FEM Sim Result](https://dl.dropboxusercontent.com/u/50089104/github_wiki/fem_sim.png)