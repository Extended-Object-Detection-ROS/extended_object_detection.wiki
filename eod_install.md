# Установка пакета Extended Object Detection

## Поддержка OpenCV
Для начала требуется определить, какая версия OpenCV установлена на вашем компьютере. OpenCV является ядром данного решения, ниже приведен список версий для которых тестировалась работа пакета. Проверить установленную на вашей машине версию OpenCV можно командой:
```sh
dpkg -l | grep libopencv
```
или
```sh
pkg-config --modversion opencv
```
| Версия OpenCV | Поставляется вместе с ROS | Неподдерживаемые модули EOD |
| ------ | ------ | ------ |
| 4.4.0 | - | [Feature](FeatureDetector) |
| 4.2.0 | Noetic | - |
| 3.3.1 | Kinetic | [Tracking](Tracking), [Dnn](DnnAttribute) |
| 3.2.0 | Melodic | [Tracking](Tracking), [Dnn](DnnAttribute) |


## Установка

0. Данное руководство подразумевает, что у вас уже имеется установленный ROS и создано для него рабочее окружение, если нет, то воспользуйтесь [этим](http://wiki.ros.org/noetic/Installation) и [этим](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) гайдами. 

1. Клонируйте данный репозиторий в свое рабочее окружение
```bash
cd ~/catkin_ws/src # путь к вашему рабочему окружению
git clone https://github.com/Extended-Object-Detection-ROS/extended_object_detection.git
```
2. Выполните установку дополнительных модулей (опционально)
 - OpenCV contrib 
 - ZBar
 - Dlib

3. Выполните сборку проекта

3.a. Если вы пользуетесь catkin_make, то перейдите в корневую папку рабочего окружения и выполните команду сборки
```bash
cd ~/catkin_ws # путь к вашему рабочему окружению
catkin_make
```
3.b Если вы пользуетесь catkin tools, то из любой поддиректории вашего рабочего окружения выполните команду
```bash
catkin build extended_object_detection
```

3. После сборки выполните команду
```bash
source ~/catkin_ws/devel/setup.bash # опять же, следите чтобы корректно был указан путь до вашего рабочего окружения
```
