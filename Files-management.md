# Менеджмент файлов

## EntityFileController (работа с БД)

![Представление работы с файлами БД](https://leto8g.storage.yandex.net/rdisk/5c73e478fd4b1f1f4ece03987bf883dc3dc9ca70d2b3329f7b862fce47238e37/inf/CW2E2QuJJ8wue2E44E9vJvb2AkeKPTusifaIVeCDNles7ydqPoyybiI3zq4fjemQAi7G2aQ4dgur6ICXMo9_Tg==?uid=0&filename=graphics1.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&rtoken=c2cf274b459cfd1aa836075bd909a393&force_default=no&ycrid=na-e1bcbe07bd5c08834ae665e2b8f1bf31-downloader13g)

На рисунке выше представлен интерфейс работы с файлами для стороны клиента. 
В квадратиках указаны функции доступные для тех или иных групп файлов.
У каждой группы есть свой список доступных операций с файлами.
Ниже представлен список реализованных методов обозначенных как группа и номер операции (например, А.2, В.1).

## Методы

A.0 - **ArrayList<EntityFile> getMyFilesList(String userID)** - Возвращает список файлов по UserID из таблицы CB_USERFILE, где нет отметки об удалении и все файлы являются файлами пользователя.

`SELECT *
FROM CB_FILE
JOIN CB_USERFILE ON CB_FILE.FILEID = CB_USERFILE.UF_FILEID 
WHERE (CB_USERFILE.UF_USERID = ?) 
AND (CB_USERFILE.UF_DEL IS NULL)
AND (CB_FILE.FILEUSERID = CB_USERFILE.UF_USERID)
ORDER BY CB_FILE.FILENAME;`

А.1 - **EntityFile createEntityFile(String fileName, Integer ownerId)** - Создаёт экземпляр EntityFile, осуществляет запись в CB_FILE, после чего вызывает метод **Boolean insertIntoUserFiles(Integer idUser, Integer idFile)**, который осуществляет запись в CB_USERFILE.

А.2 - Этот метод не будет находиться в EntityFileController, т.к. подразумевает обращение к жёсткому диску и будет находится в бине ответственном за работу с жёстким диском.

А.3 - **Boolean insertIntoUserFiles(Integer idUser, Integer idFile)** - Осуществляет запись в CB_USERFILE и возвращает true - если всё хорошо.

А.4 -

А.5 - **Boolean deleteFileToTrash(Integer idUser, Integer idFile)** - Добавляет в поле isDel таблицы CB_USERFILE время удаления SYSDATE (вроде не работает в derby? - можно заменить на CURRENT_TIMESTAMP), после чего вызывает метод **Boolean cleanDependenciesAfterDeleteToTrash(Integer idUser, Integer idFile)**, который удаляет все записи, где этот файл был расшарен.

Б.0 - **ArrayList<EntityFile> getMyDeletedFilesList(String userID)**, - Возвращает список файлов по UserID из таблицы CB_USERFILE, где есть отметка об удалении и все файлы являются файлами пользователя.

`SELECT * 
FROM CB_FILE 
JOIN CB_USERFILE ON CB_FILE.FILEID = CB_USERFILE.UF_FILEID 
WHERE (CB_USERFILE.UF_USERID = ?) 
AND (CB_USERFILE.UF_DEL IS NOT NULL)
AND (CB_FILE.FILEUSERID = CB_USERFILE.UF_USERID)
ORDER BY CB_FILE.FILENAME;`

Б.1 - **void fullDeleteUserfile(Integer idFile)** - метод удаляющий все записи из таблицы CB_USERFILE, в которых есть ссылка idFile

Б.2 - 

В.1 - 

В.2 - **void onceDeleteUserfile(Integer idUser, Integer idFile)** - удаляет одну ссылку на файл из CB_USERFILE.

Г.1 -

Г.2 - **void onceDeleteUserfile(Integer idUser, Integer idFile)** - Удаляет одну ссылку на файл из CB_USERFILE.


## Other
**ArrayList<EntityFile> getAllFiles()** - Возвращает все файлы из таблицы CB_FILE в виде коллекции EntityFile 

**EntityFile getFileData(Integer fileId)** - Возвращает по ID файл в виде EntityFile из таблицы CB_FILE 

**void deleteFileFromBD(Integer idUser, Integer idFile)** - Метод сам определяет является ли пользователь владельцем файла и на основании этого решает каким образом оптимально удалить записи о файле из БД.

**void deleteFile(Integer idFile)** - Удаляет ссылку на файл из CB_FILE.