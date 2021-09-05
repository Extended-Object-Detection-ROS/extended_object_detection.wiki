Это раздел посвящен установке пакета на компьютеры серии Jetson.
Тестировалось:


1. Установить OpenCV 4.4.0 используя скрипт https://github.com/Extended-Object-Detection-ROS/nano_build_opencv
```bash
cd
mkdir Libs && cd Libs
git clone https://github.com/Extended-Object-Detection-ROS/nano_build_opencv
./build_opencv.sh 4.4.0
```
2. Создать симлинк /usr/include/opencv --> /usr/include/opencv4
```
cd /usr/include
sudo ln -s opencv4 opencv
```
3. Скачать правленый под cv4 cv_bridge 
```bash
cd catkin_ws/src
git clone https://github.com/Extended-Object-Detection-ROS/cv_bridge_fixed_for_jetson 
catkin_build
```
Выполнить классическую установку пакета https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/eod_install

