Welcome to the opencv_study wiki!


### How to build opencv with vs2015

#### 1, Install Cmake 3.8.2
#### 2, Config, 
   Where is the source code : D:/opencv-3.2.0/opencv/sources\n
   where is build the binaries : D:/opencv-3.2.0/opencv/newbuild\n
   Config\n
   OPENCV_EXTRA_MODULES_APTH: D:/opencv_contrib-3.2.0/opencv_contrib-3.2.0/modules\n
   Download the[D:\opencv_contrib-3.2.0\opencv_contrib-3.2.0\modules\dnn\cmake\download_protobuf.cmake] \n
   https://github.com/google/protobuf/releases/download/v3.1.0/protobuf-cpp-3.1.0.tar.gz\n
   copy it to D:\opencv_contrib-3.2.0\opencv_contrib-3.2.0\modules\dnn\.download\bd5e3eed635a8d32e2b99658633815ef\v3.1.0
#### 3, Geneate
#### 3, Open Project it with vs2015
   solution-->Cmake Targets-->INTALL-->left click mouse -->build(rebuild)\n
   builded file in newbuild/install \n