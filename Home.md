### VM Account
```bash
username: chair
password: person
hostname: cvpr
```
Configuration: 4 cores + 8GB memory

### Install openvdb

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

### Install and Run HumanReconstruction
```bash
cd HumanReconstruction
cmake .
make
./HumanReconstruction
```