Minimalne wymagania
-------------------
* Testowane na środowiskach opartych o system operacyjny Windows

Baza danych
-----------

* Projekt używa bazy danych SQLite. Domyślnie baza danych utworzona zostanie w katalogu uruchomienia aplikacji (`%cd`). Można to zmienić za pomocą parametru `dataSource.url=<url>`.


JDK
---------------

Do uruchomienia aplikacji wymagane jest środowisko JAVA (JDK). Zainstaluj JDK 1.8.

http://www.oracle.com/technetwork/java/javase/downloads/index.html

Uruchomienie aplikacji
----------------------

* Pobierz kompletne środowisko używając linka: [icm-1.1.bin.zip](https://drive.google.com/open?id=0B0b09VuqaAG8NHMydEF5bHRiM0E)
* Rozpakuj plik `zip` **Uwaga**: Upewnij się, że w ścieżce dostępu do katalogu `icm` nie spacji!
* Przejdź do katalogu aplikacji
* Uruchom `start.bat`
* Przejdź do przeglądarki i wpisz adres: [http://localhost:9998](http://localhost:9998).
* Przy pierwszym uruchomienia, pojawi się ekran inicjalizacji bazy danych.

Zmiana parametrów uruchomieniowych
----------------------------------

Wyedytuj plik `start.bat` i zobacz, które parametry możesz zmienić. Szczególnie przydatna może być możliwość zmiany domyślnego portu, na którym aplikacja działa (9998). Zobacz zmienną `SERVER_PORT`.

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

Logi aplikacji
------------------------

* `icm.log` - logi aplikacji tworzone są w katalogu uruchomienia aplikacji