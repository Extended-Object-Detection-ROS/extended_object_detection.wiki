# igraph
[Библиотека](https://igraph.org/) анализа на графах. Используется для распознавнаия [сложных объектов](complexobject_detection).

## 1. Установить в систему igraph
```bash
mkdir tmp
cd /tmp
curl -O https://igraph.org/nightly/get/c/igraph-0.7.1.tar.gz
tar -xzf igraph-0.7.1.tar.gz
rm igraph-0.7.1.tar.gz

sudo mv igraph-0.7.1 /usr/local/src/
cd /usr/local/src/igraph-0.7.1
./configure
make
make check
sudo make install
```

## 2. Изменить параметры компиляции пакета
В файле CMakeLists.txt пакета extended_object_detection замените строчку 
```cmake
set(igraph OFF)
```
на
```cmake
set(igraph ON)
```
## 3. Пересобрать проект
```
catkin_make
```
или
```
catkin build extended_object_detection
```