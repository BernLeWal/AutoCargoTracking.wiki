# Installation

**ATTENTION: You MUST use Ubuntu 18 LTS - not newer!**

## Pre-Requisites for Windows Hosts
We need to use all in a linux environment, therefore we utilize WSL 2
* Install wsl 2 for windows  
(see https://documentation.ubuntu.com/wsl/en/latest/guides/install-ubuntu-wsl2/)
```shell
wsl --install
```
* Install "Ubuntu 18 LTS" via Microsoft Store
* Run Ubuntu BASH, to execute all of the following commands.

## Prepare Linux
ATTENTION: Run the following commands all from su!
```shell
sudo su
```

* Update Linux packages
```shell
apt update -y && upgrade -y
apt install unzip tree -y
```

* Install Python (version 2)
```shell
apt install python python-pip
# verify
python --version
# should return:
# Python 2.7.17
```

* Install Python3
```shell
apt install python3 python3-pip -y
# verify
python3 --version
# should return:
# Python 3.6.9
```

* Install NodeJS 
(see https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-18-04)
```shell
apt -y install curl dirmngr apt-transport-https lsb-release ca-certificates
curl -sL https://deb.nodesource.com/setup_16.x -o nodesource_setup.sh  
bash nodesource_setup.sh
apt-get install -y nodejs
# verify
node -v
# should return:
# v16.20.2
npm -v
# should return:
# 8.19.4
```

* Install yarn
```shell
npm install --global yarn
# verify
yarn --version
# should return:
# 1.22.22
```

* Install PS3Eye Drivers
```shell
apt install libusb-1.0-0-dev -y
apt install python-numpy python3-numpy -y
apt install cython cython3 -y
apt install ffmpeg -y
# verify
ffmpeg -version
```

## Install pseyepy
See https://github.com/bensondaled/pseyepy?tab=readme-ov-file  
ATTENTION: Run it from your user - not su!

```shell
git clone https://github.com/bensondaled/pseyepy.git
cd pseyepy
sudo python setup.py install
```

## Install & build OpenCV
(see https://linuxize.com/post/how-to-install-opencv-on-ubuntu-18-04/)

### Install Dependencies:
```shell
sudo apt install build-essential cmake git pkg-config libgtk-3-dev \
    libavcodec-dev libavformat-dev libswscale-dev libv4l-dev \
    libxvidcore-dev libx264-dev libjpeg-dev libpng-dev libtiff-dev \
    gfortran openexr libatlas-base-dev python3-dev python3-numpy \
    libtbb2 libtbb-dev libdc1394-22-dev -y
```

### Update Cmake:
(see https://milicendev.netlify.app/article/install-the-latest-cmake-version-in-ubuntu-18-04-bionic/)
```shell
cd ~
wget https://cmake.org/files/v3.16/cmake-3.16.7-Linux-x86_64.tar.gz
tar zxvf cmake-3.16.7-Linux-x86_64.tar.gz
tree -L 2 cmake-3.16.7-Linux-x86_64
sudo mv cmake-3.16.7-Linux-x86_64     /opt/cmake-3.16.7
sudo ln -sf  /opt/cmake-3.16.7/bin/*    /usr/bin/
# verfiy
cmake --version
# should return:
# cmake version 3.16.7
```

### Install OpenCV from the sources:
```shell
mkdir ~/opencv_build && cd ~/opencv_build
git clone https://github.com/opencv/opencv.git
git clone https://github.com/opencv/opencv_contrib.git

cd ~/opencv_build/opencv
mkdir build && cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D INSTALL_C_EXAMPLES=ON \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D OPENCV_GENERATE_PKGCONFIG=ON \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_build/opencv_contrib/modules \
    -D BUILD_EXAMPLES=ON ..
```

### Build OpenCV
* Check the number of cores your processor has
```shell
nproc
# Should return: 8 (or higher)
```

* Modify the -j parameter according to the number of cores of your processor, e.g. for 8 cores
```shell
make -j8
```

* Continue installation
```shell
sudo make install

# verify
pkg-config --modversion opencv4
# should return:
# 4.10.0
python3 -c "import cv2; print(cv2.__version__)"
# should return:
# 4.10.0-dev
```

* Troubeshooting
if there is a "module not found error" when using python import cv2, then:
  1. Search for the python library path where cv2 was installed
  ```shell
  find /usr/local/lib -name cv2
  # should return:
  # /usr/local/lib/python3.6/site-packages/cv2
  ```

  2. set the PYTHONPATH environment variable (without the cv2 at the end!), e.g.
  ```shell
  export PYTHONPATH=/usr/local/lib/python3.6/site-packages:$PYTHONPATH
  ```

  3. Try again
  ```shell
  python3 -c "import cv2; print(cv2.__version__)"
  # should return:
  # 4.10.0-dev
  ```

  4. Append the export command to your ~/.bashrc file

## Install Low Cost Mocap
See https://github.com/BernLeWal/AutoCargoTracking  
ATTENTION: Run it from your user - not su!

```shell
git clone https://github.com/BernLeWal/AutoCargoTracking.git
cd AutoCargoTracking
cd computer_code
yarn install
```

# Running

## Start the Frontend (WebSite)
Switch in the directory of the computer_code
```shell
cd ~/AutoCargoTracking/computer_code
```

And run the following command to start the website:
```shell
yarn run dev
```

Open: http://localhost:5173/ in the browser

## Start the Backend (position tracking)
```shell
cd ~/AutoCargoTracking
python3 api/index.py
```