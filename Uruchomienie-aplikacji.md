Minimalne wymagania
-------------------
* Testowane na środowiskach opartych o system operacyjny Windows

Baza danych
-----------
* Projekt używa bazy danych SQLite.
* Schemat bazy danych zostanie utworzony i zainicjalizowany przykładowymi danymi podczas uruchamiania aplikacji.

Pliki SQL wykonywane podczas uruchomienia aplikacji:

* [sqlite-schema.sql](https://github.com/kolorobot/spring-mvc-icm-demo/blob/icm-sqlite/src/main/resources/sqlite/sqlite-schema.sql)
* [sqlite-accounts.sql](https://github.com/kolorobot/spring-mvc-icm-demo/blob/icm-sqlite/src/main/resources/sqlite/sqlite-accounts.sql)
* [sqlite/sqlite-incidents.sql](https://github.com/kolorobot/spring-mvc-icm-demo/blob/icm-sqlite/src/main/resources/sqlite/sqlite-incidents.sql)

JDK
---------------

Do uruchomienia aplikacji wymagane jest środowisko JAVA (JDK). Zainstaluj JDK 1.7 a następnie dodaj zmienną środowiskową JAVA_HOME.

Uruchomienie aplikacji
----------------------

* Pobierz kompletne środowisko ze strony: [icm.zip](https://drive.google.com/file/d/0B0b09VuqaAG8WFEwUDNNdlg3NGc/edit?usp=sharing)
* Rozpakuj plik `icm.zip` **Uwaga**: Upewnij się, że w ścieżce dostępu do katalogu `icm` nie spacji.
* Uruchom `start.bat`

Serwer zostanie uruchomiony:

![Console](https://raw2.github.com/kolorobot/spring-mvc-icm-demo/icm-sqlite/src/main/scripts/console.png)

* Przejdź do przeglądarki i wpisz adres: [http://localhost:8080](http://localhost:8080). Powinieneś zobaczyć ekran startowy aplikacji:

![Console](https://raw2.github.com/kolorobot/spring-mvc-icm-demo/icm-sqlite/src/main/scripts/home.png)

Konta testowe
-------------

Podczas startu aplikacji, przygotowane zostaną dane testowe i dane użytkowników. Dla wszystkich kont użytkowników hasło jest takie same: `!1`

* icm-admin@icm.com
* icm-employee@icm.com
* icm-user1@icm.com
* icm-user3@icm.com
* icm-user2@icm.com

Zatrzymanie aplikacji
---------------------

* Przejdź do okna konsoli serwera
* Naciśnij `Ctrl+c`

Zmiana parametrów uruchomieniowych
----------------------------------

Domyślnie, podczas każdego uruchomienia, utowrzona zostanie baza danych i wypełniona domyślnymi danymi. Aby temu zapobiedz należy zmienić parametr `DATASOURCE_POPULATE` na `false`.

Logi aplikacji i serwera
------------------------

Wszystkie logi dostępne są w katalogu `icm\tomcat\logs`. Najważniejsze z nich:
* `icm.log` - logi aplikacji
* `catalina.log` - logi serwera + logi aplikacji
* `access.log` - logi serwera zawierający żądania do serwera
