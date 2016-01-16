# Менеджмент файлов

## EntityFileController (работа с БД)

![Представление работы с файлами БД](https://s64h.storage.yandex.net/rdisk/923f8af351ff3945162df87995bc6ba817269d51883417089971350d451d1c99/inf/mCTzEzMfGb2cOsFUpPhrtM2Ct2o8ZpCW5NiltKB2PJT5QSYaGdmFHjy5K3FccTQOuLp1RcClM4_KYOyJRHTDLg%3D%3D?uid=0&filename=graphics2.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&rtoken=1b553917eb57f58837331325de5bf4ca&force_default=no&ycrid=na-97eaf34754c26989356e3e2a9890ed55-downloader10h&ts=52954c5ff4c6e&s=c06ccc8c874c6499db8424d78b4e6fa2eeeb89bf110832a28aa6382555f75911&bp=/35/3/data-0.4:15168647384:58041)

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

А.1 - **void storeEntityFile(EntityFile entityFile)** - Помещает запись об entityFile в БД, вызывает метод **void insertEntryInUserFile(Integer userId, Integer fileId)**

А.2 - _Этот метод не будет находиться в EntityFileController, т.к. подразумевает обращение к жёсткому диску и будет находится в бине ответственном за работу с жёстким диском._

А.3 - **void insertEntryInUserFile(Integer userId, Integer fileId)** - расшаривает файл с userId пользователю c fileId

А.4 - **void createTempLink (Integer userId, String path)** -- нету ещё

А.5 - **void markEntryFileAsTrash(Integer userId, Integer fileId)** - Помечает запись в CB_USERFILE как удалённую, устанавливая дату в поле uf_del

Б.0 - ** ArrayList<EntityFile> getUserFilesInTrash(String userId)**, - Возвращает список файлов по UserID из таблицы CB_USERFILE, где есть отметка об удалении и все файлы являются файлами пользователя.

`select * from cb_file f
join cb_userfile uf on f.fileid = uf.uf_fileid
where uf.uf_userid = ?
and uf.uf_del is not null 
and f.fileuserid = uf.uf_userid
order by f.filename`

Б.1 - **void fullDeleteEntryFromUserfile(Integer fileId)** - метод удаляющий все записи из таблицы CB_USERFILE, в которых есть ссылка idFile

Б.2 - **void restoreFromTrash(Integer userId, Integer fileId)** - метод cтирает отметку об удалении у файла устанавливая значение поля uf_del таблицы CB_USERFILE в null.

В.0 - **ArrayList<EntityFile> getSharedUserFiles(String userId)** - Возвращает список доступных файлов пользователю с userId

B.1 - _Этот метод не будет находиться в EntityFileController, т.к. подразумевает обращение к жёсткому диску и будет находится в бине ответственном за работу с жёстким диском._

В.2 - **void onceDeleteEntryFromUserfile(Integer userId, Integer fileId)** - удаляет одну ссылку на файл из CB_USERFILE.

Г.1 - **void onceDeleteEntryFromUserfile(Integer userId, Integer fileId)** - Удаляет одну ссылку на файл из CB_USERFILE.

Г.2 - **void insertEntryInUserFile(Integer userId, Integer fileId)** - расшаривает файл с userId пользователю c fileId


## Other
**ArrayList<EntityFile> getAllFiles()** - Возвращает все файлы из таблицы CB_FILE в виде коллекции EntityFile 

**EntityFile getEntityFile(Integer fileId)** - Возвращает по ID файл в виде EntityFile из таблицы CB_FILE 

**void deleteFileFromBD(Integer idUser, Integer idFile)** - Метод сам определяет является ли пользователь владельцем файла и на основании этого решает каким образом оптимально удалить записи о файле из БД.

**void deleteEntryFromFile(Integer fileId)** - Удаляет ссылку на файл из CB_FILE.

