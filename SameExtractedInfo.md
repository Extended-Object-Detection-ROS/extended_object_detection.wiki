# SameExtractedInfo
Проверяет совпадение ключей в извлекаемой информации.

## 1. XML-описание
### 1.1. Общие параметры
 - __Name__ (string, must be set) Уникальное имя отношения.
 - __Type__ (string, must be SameExtractedInfo) Тип отношения.
### 1.2. Особые параметры
 - __field__ (string, must be set) Имя ключа по которому происходит проверка.

### 1.3. Пример
TODO
```xml
<?xml version="1.0" ?>
<RelationLib>    
    
    <RelationShip Type="SameExtractedInfo" Name="same_marker_id" field="Aruco4:marker_id"/>
        
</RelationLib>

```