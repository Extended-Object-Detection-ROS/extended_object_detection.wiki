# Тестовый запуск на bag-файлах
Для проверки работоспособности методов используется набор bag-файлов, на которых можно запускать [узел распознавания](extended_object_detection_node). Bag-файлы, а также готовые для запуска launch-файлы лежат в [репозитории](https://github.com/Extended-Object-Detection-ROS/example_data).

## 1. Установка тестов
Клонируйте репозиторий с тестами в свое рабочее окружение ROS.
```bash
cd ~catkin_ws/src
git clone https://github.com/Extended-Object-Detection-ROS/example_data
source ~/catkin_ws/devel/setup.bash
```
Естественно для запуска тестов должен быть [установлен](eod_install) основной репозиторий.

## 2. Запуск тестов
Описание запускаемых объектов в тестах, находятся в [примере](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/config/object_base_example/ObjectBaseExample.xml) базы объектов основго репозитория. Для каждого, из перечисленных ниже launch-файлов можно указать скорость воспроизведения параметром rate, например: `roslaunch eod_bags stickers.launch rate:=0.5` - это запустит проигрывание видео со скоростью, замедленной вдвое.


### 2.1. Детекторы цвета
```bash
roslaunch eod
```
