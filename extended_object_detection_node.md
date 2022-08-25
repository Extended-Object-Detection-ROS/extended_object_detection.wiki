# extended_object_detection_node
Основной узел пакета, предоставляющий ROS интерфейс.

## 1. ROS-интерфейс
### 1.1. Подписки (топики)
 - _camera/image_raw_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Входное RGB-изображение.
 - _camera/info_ ([sensor_msgs/CameraInfo](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CameraInfo.html)) Параметры RGB-камеры.
 - _depth/image_raw_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Входная карта глубины, подписка создается только если параметр _subscribeDepth_ выставлен в true.
 - _depth/info_ ([sensor_msgs/CameraInfo](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CameraInfo.html)) Параметры камеры глубины, подписка создается только если параметр _subscribeDepth_ выставлен в true.
### 1.2. Публикации (топики)
 - _~simple_objects_ ([object_and_scene_detection/SimpleObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#7-simpleobjectarray)) Информация о распознанных простых объектах.
 - _~complex_objects_ ([object_and_scene_detection/ComplexObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#8-complexobjectarray)) Информация о распознанных сложных объектах.
 - _~detected_image_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Изображение с результатами распознавания. Публикуется только если параметр _publish_image_output_ выставлен в true.
 - _~simple_objects_markers_ ([visualization_msgs/MarkerArray](http://docs.ros.org/melodic/api/visualization_msgs/html/msg/MarkerArray.html)) Маркеры распознанных простых объектов для визуализации в rviz. Публикуются только если параметр _publish_markers_ выставлен в true.
 - _~complex_objects_markers_ ([visualization_msgs/MarkerArray](http://docs.ros.org/melodic/api/visualization_msgs/html/msg/MarkerArray.html)) Маркеры распознанных сложных объектов для визуализации в rviz. Публикуются только если параметр _publish_markers_ выставлен в true.
### 1.3. Сервисы
 - _~set_simple_objects_ ([extended_object_detection/SetObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setobjects)) Позволяет по ходу работы узла убирать\добавлять простые объекты из списка распознаваемых. 
 - _~set_complex_objects_ ([extended_object_detection/SetObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setbjects)) Позволяет по ходу работы узла убирать\добавлять сложные объекты из списка распознаваемых. 
### 1.4. Параметры
 - _~object_base_ (string, default: none) **Обязан быть указан**. Путь к XML-файлу базы объектов (конфигурационный файл).
 - _~publish_image_output_ (bool, default: false) Если выставлен в true, то изображение с результами распознавания будет публиковаться в топик _~detected_image_.
 - _~rate_limit_sec_ (double, default: 0.1) Ограничение частоты распознавания. Если между предыдущим распознаванием и новопришедшим кадром прошло менее _rate_limit_sec_ то кадр будет пропущен
 - _~_allowed_lag_sec_ (double, default: 0.0) Если разница между временной меткой новопришедшего кадра и текущего времени превышает это значение, то кадр отбрасывается, при ==0 сохраняются все кадры.
 - _~use_actual_time_ (bool, default: false) Если true то временная метка всем результатм распознавания будет выставлена в текущее время, если false то время кадра, на котором проводилось распознавание. 
 - _~subscribe_depth_ (bool, default: false) Если выставлен в true, то узел осуществит подписку на топики камеры глубины, изображения с которых можно передавать в признаки.
 - _~publish_markers_ (bool, default: false) Если выставлен а true, то узел будет публиковать MarkerArray для визуализации в rviz.
 - _~selected_on_start_simple_objects_ (list of ints, default: empty) Если пуст, то все простые объекты, указанные в базе, будут распознаваться. Если первый элемент -1, то ни один не будет распознаваться, иначе только простые объекты с указанными идентификаторами будут распознаваться. 
 - _~selected_on_start_complex_objects_ (list of ints, default: empty) Если пуст, то все сложные объекты, указанные в базе, будут распознаваться. Если первый элемент -1, то ни один не будет распознаваться, иначе только сложные объекты с указанными идентификаторами будут распознаваться. 
 - _~broadcast_tf_ (bool, default: false) Если true то публикует tf фреймы формата <Имя_объекта>_<номер_в_списке>.
 

## 2. Визуализация
**Изображения ниже были получены на предыдущих версиях системы, текущая визуализация может несколько отличаться**
### 2.1. Изображение
Распознавание простых объектов:
![detection simple objects](images/MainNode/ExampleDetectedImage.png "detection simple objects")
Для распознаных простых объектов на изображении доступна следующая информация:
1. Обрамляющий прямоугольник
2. Текстовая информация (сверху вниз)
 - ID объекта в базе, имя объекта в базе и суммарный коэффициент уверенности, указанный в квадратных скобках
 - Список признаков, данного объекта, включающий: режим признака ("+" - распознавание, "-" - проверка, ">" - извлечение - [см. раздел Распознавание простых объектов](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/simpleobject_detection)), имя признака, коэффициент уверенности признака в квадратных скобках, численная дополнительно извлекаемая информация в фигурных скобках*, текстовая дополнительно извлекаемая информация в круглых скобках*.
3. Контур объекта, если хоть один из признаков поддерживает его извлечение.

Все элементы при этом зеленого цвета.

\* \- только для тех признаков, что предоставляют такую информацию.

Распознавание простых объектов с включенным [трекингом](Tracking):
![detection simple objects tracking](images/MainNode/ExampleDetectedImageTracking.png "detection simple objects tracking")

Доступна следующая информация:
 - При использовании трекинга в текст объекта после коэффициента уверенности добавляется в круглых скобках идентификатор трека.
 - Когда объект распознается при помощи трекера, а не детектора, то цвет всех элементов меняется с зеленого на желтый. В момент потери объекта становится красным.
 - Добавляется линия, указывающая историю перемещения данного объекта.
 - В случае распознавания трекером не указываются признаки в режиме детектирования. Вместо них указан тип трекера и его коэффициент уверенности.

При распознавании сложных объектов:
![detection complex objects](images/MainNode/ExampleDetectedComplex.png "detection complex objects")

Доступна следующая информация:
1. Обрамляющий прямоугольник сложного объекта (может совпадать с одним из простых объектов)
2. Основной текст сложного объекта, его ID и имя, помещенные над рамкой сложного объекта
3. Для каждого простого объекта: 
  - Его обрамляющий прямоугольник
  - Внутреннее имя простого объекта в сложном (см. раздел [сложные объекты](complexobject_detection)) и собственное имя простого объекта

Все элементы при этом отрисовываются голубым (cyan). Все элементы сложных объектов рисуются поверх простых.

### 2.2. Маркеры rviz

![rviz markers with point cloud](images/MainNode/ExampleRviz1.png)
![rviz markers with point cloud](images/MainNode/ExampleRviz2.png)

Простые объекты также отрисовываются зеленым цветом, когда работает трекер то цвет меняется на желтый и красный соотвественно. Сложные объекты также рисуются голубым (cyan).

![rviz markers with point cloud](images/MainNode/ExampleRviz3.png)
