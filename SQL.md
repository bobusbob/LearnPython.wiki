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
## Комментарий
```
SELECT prod_name FROM products  -- это коментарий

# Это комментарий

/* SELECT prod_name FROM products */  -- это комментарий с открывающими и закрывающимися тегами
```
