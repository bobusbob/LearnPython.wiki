# scripts
## BackUp
Скрипт для быстрого бекапа без использования студии:
```
USE master;
RESTORE DATABASE [468]
FROM DISK = 'D:\Backup\mtg\mtg_backup_2022_04_18_070001_2844781.bak' with replace;
```
## Если растет ЛОГ
Сначала делаем полный бекап логов, потом делаем shrink с ключем TRUNCATEONLY.
```
USE [DBName]
-- Backup transaction log
BACKUP LOG [DBName]
TO DISK = 'C:\SQL\logs\DBName_log.trn'
WITH COMPRESSION;
GO
--Shrink transaction log file
DBCC SHRINKFILE (DBName_Log,TRUNCATEONLY);
\\ Запускать по два раза
--Для базы mtg1805old----------------------------------

--- При ошибке шринка посмотреть где находится лог файл базы -------
use msfo
go

select *
from sys.database_files
---------------------------------------------------------------------
```
