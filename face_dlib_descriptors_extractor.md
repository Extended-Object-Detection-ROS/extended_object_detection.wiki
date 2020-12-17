Утилита создания файла с векторами лиц для признака [идентификации лиц](FaceDlibAttribute) средствами библиотеки dlib.

Формат запуска:
```bash
rosrun extended_object_detection face_dlib_descriptors_extractor path_to_face_dir path_to_output_file path_to_shape_predictor path_to_recognition_model
```
Для запуска не треуется запущенного _ros master_.

 - __path_to_face_dir__ путь к директории с лицами. Формат изображений должен быть .jpeg, .jpg, .png. Имена изображений будут текстовыми метками для лиц (без расширения файла).
 - __path_to_output_file__ путь, куда будет сохранен файл с векторами, который можно будет подать на вход признака [FaceDlib](FaceDlibAttribute). Формат файла можно выбрать .db.
 - __path_to_shape_predictor__ путь к предиктору формы. Можно скачать с сайта dlib [http://dlib.net/files/shape_predictor_5_face_landmarks.dat.bz2](http://dlib.net/files/shape_predictor_5_face_landmarks.dat.bz2) и разархивировать в нужную папку.
 - __path_to_recognition_model__ путь к обученной модели распознавания лиц, можно скачать с сайта dlib [http://dlib.net/files/dlib_face_recognition_resnet_model_v1.dat.bz2](http://dlib.net/files/dlib_face_recognition_resnet_model_v1.dat.bz2) и разархивировать в нужную папку.

Утилита пишет в консоль информацию о каждом файле в указанной директории. Если на изображении лицо распознанно корректно то будет выведено сообщение
```bash
[Face_dlib] calculating face descriptors for Moscowsky.jpg...
```
Если на изображении не было распознано лица или их больше одного то будет выведено сообщение 
```
[Face_dlib] file Moscowsky.jpg has no or more than one faces!
```
И данный файл не будет добавлен в базу.


