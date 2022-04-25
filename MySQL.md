# Краткая информация по MYSQL
## CreateDB
### Создание БД
```
CREATE DATABASE name;
USE gregs_list; -- использовать БД
```
## Table
### Создание таблицы
```
CREATE TABLE doughnut_list
(
    doughnut_name VARCHAR(10),
    doughnut_type VARCHAR(6)
);
```
## Insert table
### Добавление данных в таблицу
```
INSERT INTO my_contacts
(
	last_name, first_name, email, gender, birthday, profession, location, STATUS, interests, seeking  	
)
VALUES
(
	'Андерсон', 'Джилиан','jill_anderson@breakneckpizza.com','Ж','1980-05-09','Писатель',
        'Пало-Альто, СА','Не замужем','Каяк, террариум','Друзья'
)
```
### Модификации INSERT
Существует ряд модификаций:
* Изменение порядка столбцов - порядок можно изменить, при условии, что порядок значений тоже будет перечисляться в соответствующем порядке
* Не указанны имена столбцов - список столбцов можно опустить, при условии, что все значения указанны в порядке перечисления столбцов
```
INSERT INTO my_contacts

VALUES
(
	'Андерсон', 'Джилиан','jill_anderson@breakneckpizza.com','Ж','1980-05-09','Писатель',
        'Пало-Альто, СА','Не замужем','Каяк, террариум','Друзья'
)
```
* Не указаны некоторые значения - в списке значений отсутствуют данные некоторых столбцов
```
INSERT INTO my_contacts
(
	last_name, first_name, email
)
VALUES
(
	'Андерсон', 'Джилиан','jill_anderson@breakneckpizza.com'
)
```


### Просмотр структуры таблицы
`DESC my_contacts;`
### Удаление таблицы
`DROP TABLE my_contacts;`
## Data types
### Типы данных
* INT (INTEGER) - целые числа
* VARCHAR - текстовые данные длиной 255 символов
* CHAR - данные с фиксированной длинной
* DEC (FLOAT) - числа с заданной точностью
* DATE - хранит дату
* DATETIME - хранит дату и время
* BLOB - хранит большие блоки текстовых данных
