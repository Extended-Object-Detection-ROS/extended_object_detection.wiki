Библиотека [dlib](http://dlib.net/) предоставляет внушительный функционал для обработки изображений, в первую очередь обучаемыми подходами. В данном пакете доступен следующи её функционал:
 - Признак идентификации лиц [FaceDlib](FaceDlibAttribute)

# Установка
__1. Выберете папку куда будет скачена библиотека__

```bash
cd
mkdir Lib
cd Lib
```
__2. Скачайте библиотеку с github__

```bash
git clone https://github.com/davisking/dlib
```
__3. Укажите пакету, чтобы используется dlib__

В файле CMakeLists.txt замените строчку 
```cmake
set(DLib OFF)
```
на
```cmake
set(DLib ON)
```
А в строчке 
```cmake
add_subdirectory(/home/anton/Lib/dlib dlib_build)
```
Проверьте корректность пути. Он должен совпадать с путем в который был выбран в пункте 1.

__4. Пересоберите проект__
```bash
catkin_make
```
или
```bash
catkin build extended_object_detection
```


