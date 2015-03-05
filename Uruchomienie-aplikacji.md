Minimalne wymagania
-------------------
* Testowane na środowiskach opartych o system operacyjny Windows

Baza danych
-----------

* Projekt używa bazy danych SQLite. Domyślnie baza danych utworzona zostanie w katalogu uruchomienia aplikacji (`%cd`). Można to zmienić za pomocą parametru `dataSource.url=<url>`.
* Schemat bazy danych zostanie utworzony i zainicjalizowany przykładowymi danymi podczas uruchamiania aplikacji, o ile podany został odpowiedni parametr: `dataSource.populate=true`.
* Dodatkowo, jeżeli nie został podany parametr inicjalizacji bazy danych, po uruchomieniu aplikacji przejdź do http://localhost:8080/setup i wykonaj odpowiednią akcję.

JDK
---------------

Do uruchomienia aplikacji wymagane jest środowisko JAVA (JDK). Zainstaluj JDK 1.8 a następnie dodaj zmienną środowiskową `JAVA_HOME`.

Uruchomienie aplikacji
----------------------

* Pobierz kompletne środowisko ze strony: [icm.zip]()
* Rozpakuj plik `icm.zip` **Uwaga**: Upewnij się, że w ścieżce dostępu do katalogu `icm` nie spacji.
* Uruchom `start.bat`
* Przejdź do przeglądarki i wpisz adres: [http://localhost:8080](http://localhost:8080). Powinieneś zobaczyć ekran startowy aplikacji.

Zmiana parametrów uruchomieniowych
----------------------------------

Wyedytuj plik `start.bat` i zobacz, które parametry możesz zmienić.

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