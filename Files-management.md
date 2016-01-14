# Менеджмент файлов

## EntityFileController (работа с БД)

![Представление работы с файлами БД](https://leto8g.storage.yandex.net/rdisk/5c73e478fd4b1f1f4ece03987bf883dc3dc9ca70d2b3329f7b862fce47238e37/inf/CW2E2QuJJ8wue2E44E9vJvb2AkeKPTusifaIVeCDNles7ydqPoyybiI3zq4fjemQAi7G2aQ4dgur6ICXMo9_Tg==?uid=0&filename=graphics1.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&rtoken=c2cf274b459cfd1aa836075bd909a393&force_default=no&ycrid=na-e1bcbe07bd5c08834ae665e2b8f1bf31-downloader13g)

На рисунке выше представлен интерфейс работы с файлами для стороны клиента. 
В квадратиках указаны функции доступные для тех или иных групп файлов.
У каждой группы есть свой список доступных операций с файлами.
Ниже представлен список реализованных методов для работы с базой данных (не диском!), обозначенных как группа и номер операции (например, А.2, В.1).

## Методы

A.0 - **ArrayList<EntityFile> getUserFiles(String userId)** - Возвращает список файлов по UserID из таблицы CB_USERFILE, где нет отметки об удалении и все файлы являются файлами пользователя.

`select * from cb_file f
join cb_userfile uf on f.fileid = uf.uf_fileid
where uf.uf_userid = ?
and uf.uf_del is null
and f.fileuserid = uf.uf_userid
order by f.filename`

А.1 - **void storeEntityFile(EntityFile entityFile)** - Помещает запись об entityFile в БД

А.2 - _Этот метод не будет находиться в EntityFileController, т.к. подразумевает обращение к жёсткому диску и будет находится в бине ответственном за работу с жёстким диском._

А.3 - **void insertEntryInUserFile(Integer userId, Integer fileId)** - Осуществляет запись в CB_USERFILE

А.4 - **void createTempLink (Integer userId, String path)** --

А.5 - **void markEntryFileAsTrash(Integer userId, Integer fileId)** - Помечает запись в CB_USERFILE как удалённую, устанавливая дату в поле uf_del

Б.0 - ** ArrayList<EntityFile> getUserFilesInTrash(String userId)**, - Возвращает список файлов по UserID из таблицы CB_USERFILE, где есть отметка об удалении и все файлы являются файлами пользователя.

`select * from cb_file f
join cb_userfile uf on f.fileid = uf.uf_fileid
where uf.uf_userid = ?
and uf.uf_del is not null 
and f.fileuserid = uf.uf_userid
order by f.filename`

Б.1 - **void fullDeleteEntryFromUserfile(Integer fileId)** - метод удаляющий все записи из таблицы CB_USERFILE, в которых есть ссылка idFile

Б.2 - 

В.0 - **ArrayList<EntityFile> getSharedUserFiles(String userId)** - Возвращает список доступных файлов пользователю с userId

B.1 -

В.2 - **void onceDeleteEntryFromUserfile(Integer userId, Integer fileId)** - удаляет одну ссылку на файл из CB_USERFILE.

Г.1 -

Г.2 - **void onceDeleteEntryFromUserfile(Integer userId, Integer fileId)** - Удаляет одну ссылку на файл из CB_USERFILE.


## Other
**ArrayList<EntityFile> getAllFiles()** - Возвращает все файлы из таблицы CB_FILE в виде коллекции EntityFile 

**EntityFile getEntityFile(Integer fileId)** - Возвращает по ID файл в виде EntityFile из таблицы CB_FILE 

**void deleteFileFromBD(Integer idUser, Integer idFile)** - Метод сам определяет является ли пользователь владельцем файла и на основании этого решает каким образом оптимально удалить записи о файле из БД.

**void deleteEntryFromFile(Integer fileId)** - Удаляет ссылку на файл из CB_FILE.

