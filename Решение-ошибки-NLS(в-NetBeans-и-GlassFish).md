Оригинал статьи по ссылке [http://areful.blogspot.ru/2015/10/12705-cannot-access-nls-data-files-or.html](http://areful.blogspot.ru/2015/10/12705-cannot-access-nls-data-files-or.html)

# NetBeans
В файле

`C:\Program Files\NetBeans 8.0.2\etc\netbeans.conf`

в строке

`netbeans_default_options`

в кавычки необходимо добавить опцию

`-J-Duser.region=US`

Это решает проблему. Если вместо US поставить RU то проблема остаётся.


# GlassFish

Тут прооблема решается правкой конфигурационного файла домена

`..\glassfish\domains\domain1\config\domain.xml`

в секции

`<java-config ="classpath-suffix="" debug-options="-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=9009" system-classpath">`

нужно добавить опцию

`<jvm-options>-Duser.region=US</jvm-options>`

и перезапустить сервер
