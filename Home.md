Welcome to the opencv_study wiki!


### How to build opencv with vs2015
#### 0，Install VS2015 C++,Make sure already install C++ Lib
#### 1, Install Cmake 3.8.2
   from https://cmake.org/files/v3.8/
#### 2, Config, 
   Where is the source code : D:/opencv-3.2.0/opencv/sources<br>
   where is build the binaries : D:/opencv-3.2.0/opencv/newbuild<br>
   Config<br>
   OPENCV_EXTRA_MODULES_APTH: D:/opencv_contrib-3.2.0/opencv_contrib-3.2.0/modules<br>
   Download the[D:\opencv_contrib-3.2.0\opencv_contrib-3.2.0\modules\dnn\cmake\download_protobuf.cmake] <br>
   https://github.com/google/protobuf/releases/download/v3.1.0/protobuf-cpp-3.1.0.tar.gz<br>
   copy it to D:\opencv_contrib-3.2.0\opencv_contrib-3.2.0\modules\dnn\.download\bd5e3eed635a8d32e2b99658633815ef\v3.1.0
#### 3, Geneate
#### 4, Open Project it with vs2015
   solution-->Cmake Targets-->INTALL-->left click mouse -->build(rebuild)\n
   builded file in newbuild/install \n

#### 5, Config Enviroment
```
    D:\opencv-3.2.0\opencv\newbuild\install\x86\vc14\bin   add to path of enviroment.
    view-->other window -- > proerty window --> debug win32 --> microsoft cpp.wind32.user--> left click --> proerty--> include path -->D:\opencv-3.2.0\opencv\newbuild\install\include\opencv; D:\opencv-3.2.0\opencv\newbuild\install\include\opencv2;D:\opencv-3.2.0\opencv\newbuild\install\include;
    lib path --> D:\opencv-3.2.0\opencv\newbuild\install\x86\vc14\lib
    link machine--> input --> depency lib --> 

opencv_aruco320d.lib
opencv_photo320d.lib
opencv_bgsegm320d.lib
opencv_plot320d.lib
opencv_bioinspired320d.lib
opencv_reg320d.lib
opencv_calib3d320d.lib
opencv_rgbd320d.lib
opencv_ccalib320d.lib
opencv_saliency320d.lib
opencv_core320d.lib
opencv_shape320d.lib
opencv_datasets320d.lib
opencv_stereo320d.lib
opencv_dnn320d.lib
opencv_stitching320d.lib
opencv_dpm320d.lib
opencv_structured_light320d.lib
opencv_face320d.lib
opencv_superres320d.lib
opencv_features2d320d.lib
opencv_surface_matching320d.lib
opencv_flann320d.lib
opencv_text320d.lib
opencv_fuzzy320d.lib
opencv_tracking320d.lib
opencv_highgui320d.lib
opencv_video320d.lib
opencv_imgcodecs320d.lib
opencv_videoio320d.lib
opencv_imgproc320d.lib
opencv_videostab320d.lib
opencv_line_descriptor320d.lib
opencv_xfeatures2d320d.lib
opencv_ml320d.lib
opencv_ximgproc320d.lib
opencv_objdetect320d.lib
opencv_xobjdetect320d.lib
opencv_optflow320d.lib
opencv_xphoto320d.lib
opencv_phase_unwrapping320d.lib
```