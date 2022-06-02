# SELECT
Нужно указать что извлечь и откуда
```
SELECT prod_name FROM products
```
## DISTINCT
Возвращает уникальные записи.Применяется ко всем столбцам, а не только к тому, рядом с которым стоит
```
SELECT DISTINCT vend_id FROM products
```
## Ограничение результатов запроса
* Для MSSQL - TOP
```
SELECT TOP 5 prod_name FROM products
```
* Для MySQL, PostgreSQL - LIMIT
```
SELECT prod_name FROM products LIMIT 5;
```
Вернуть 5 строк начиная с 5
```
SELECT prod_name FROM products LIMIT 5 OFFSET 5;
```
Первая извлекаемая строка имеет индекс 0
## ORDER BY
```
SELECT prod_name FROM products
ORDER BY prod_name
```
Для сортировки извлекаемых данных SELECT-ом, указывается имя одного или нескольких столбцов\
Местоположение последнее в инструкции SELECT\
Данные могут сортироваться и по столбцу, который не извлекался
### Сортировка по нескольким столбцам
Для сортировке указать несколько столбцов через запятую
```
SELECT prod_name FROM products
ORDER BY prod_price, prod_name
```
### Сортировка по положению столбца
Порядок можно указать не по имени столбца, а по относительному положению столбца
```
SELECT prod_id, prod_price, prod_name FROM products
ORDER BY 2, 3
```
### Указание направления сортировки
Сортировка по возрастанию - по умолчанию (ASC)\
Сортировка по убыванию - **DESC**
```
SELECT prod_id, prod_price, prod_name FROM products
ORDER BY prod_price DESC, prod_name
```
Сортировка DESC применяется к полю, рядом с которым стоит\
Если необходимо сортировка по убыванию по нескольким столбцам, указать для каждого

## Комментарий
```
SELECT prod_name FROM products  -- это коментарий

# Это комментарий

/* SELECT prod_name FROM products */  -- это комментарий с открывающими и закрывающимися тегами
```
