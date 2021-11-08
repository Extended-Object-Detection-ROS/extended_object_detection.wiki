# SizeSame
Проверяет, что площади двух объектов идентичны с некоторой ошибкой.
S(o1) *(1 + error) > S(o2) && S(o1) * (1 - error) < S(o2)

## 1. XML-описание
### 1.1. Общие параметры
 - __Name__ (string, must be set) Уникальное имя отношения.
 - __Type__ (string, must be SameSize) Тип отношения.
### 1.2. Особые параметры
 - __error__ (double, default: 0.1) Допустимая разница в размерах

### 1.3. Пример
TODO
```xml
<?xml version="1.0" ?>
<RelationLib>    
    
    <RelationShip Type="SizeSame" Name="same_size" error="0.1"/>
        
</RelationLib>

```