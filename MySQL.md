# Краткая информация по MYSQL
## Создание БД

`CREATE DATABASE name;`\
`USE gregs_list;` -- использовать БД\
## Таблицы

### Создание таблицы
```
CREATE TABLE doughnut_list
(
    doughnut_name VARCHAR(10),
    doughnut_type VARCHAR(6)
);
```
## Просмотр структуры таблицы
* [Просмотр структуры таблицы][Просмотр структуры таблицы]
`DESC my_contacts;`
## Удаление таблицы
`DROP TABLE my_contacts;`
## Типы данных
* INT (INTEGER) - целые числа
* VARCHAR - текстовые данные длиной 255 символов
* CHAR - данные с фиксированной длинной
* DEC (FLOAT) - числа с заданной точностью
* DATE - хранит дату
* DATETIME - хранит дату и время
* BLOB - хранит большие блоки текстовых данных
