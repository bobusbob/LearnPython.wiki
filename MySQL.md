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
    doughnut_name VARCHAR(10) NOT NULL,  _# NOT NULL - запрещает вводить пустые значения в поле
    doughnut_type VARCHAR(6),
    doughnut_cost DEC(3,2) NOT NULL DEFAULT 1.00  _# DEFAULT 1.00 - добавляет значение по умолчанию 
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
## SELECT
### Выборка из таблицы
```
SELECT * FROM my_contacts;
```
Выборка с определенными полями:
```
SELECT drink_name,main,SECOND FROM easy_drinks
WHERE main = 'Содовая'
```
Выбрка с объединенным условием:
```
SELECT * from doughnut_ratings
WHERE type_loc='с глазурью'
AND
rating = 7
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
