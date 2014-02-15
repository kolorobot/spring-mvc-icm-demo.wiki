Minimalne wymagania
-------------------
* Testowane na środowiskach opartych o system operacyjny Windows
* Środowisko developerskie i uruchominiowe JAVA (JDK 1.7) - http://www.oracle.com/technetwork/java/javase/downloads/index.html

Baza danych
-----------
* Projekt używa bazy danych SQLite.
* Schemat bazy danych zostanie utworzony i zainicjalizowany przykładowymi danymi podczas uruchamiania aplikacji.

Pliki SQL wykonywane podczas uruchomienia aplikacji:

* [sqlite-schema.sql](https://github.com/kolorobot/spring-mvc-icm-demo/blob/icm-sqlite/src/main/resources/sqlite/sqlite-schema.sql)
* [sqlite-accounts.sql](https://github.com/kolorobot/spring-mvc-icm-demo/blob/icm-sqlite/src/main/resources/sqlite/sqlite-accounts.sql)
* [sqlite/sqlite-incidents.sql](https://github.com/kolorobot/spring-mvc-icm-demo/blob/icm-sqlite/src/main/resources/sqlite/sqlite-incidents.sql)

Przygotowanie aplikacji do uruchomienia (opis)
----------------------------------------------
Uwaga: Pomiń ten krok, jeżeli dostarczone zostałe pełne środowisko uruchomieniowe.

* Upewnij się, że zainstalowałeś JDK 1.7
* Utwórz katalog `icm` a w nim katalog `database`
* Pobierz serwer Tomcat 7.0.50 (http://ftp.ps.pl/pub/apache/tomcat/tomcat-7/v7.0.50/bin/apache-tomcat-7.0.50.zip)
* Rozpakuj do katalogu `tomcat` w katalogu `icm`
* Pobierz plik `icm.war` i umieść go w katalogu `icm\tomcat\webapps`
* Zmień nazwę pliku `icm.war` na `ROOT.war`
* Pobierz plik `start.bat` uruchamiający aplikację (https://github.com/kolorobot/spring-mvc-icm-demo/blob/icm-sqlite/src/main/scripts/start.bat) i umieść go w katalogu `icm`
* Edytuj plik `start.bat` (np. w Notepad2) i zmień wartość zmiennej `JAVA_HOME`

Struktura katalogu `icm` powinna wyglądać następująco:

	icm
	├───database
	└───tomcat
	│   ├───bin
	│   ├───conf
	│   ├───lib
	│   ├───logs
	│   ├───temp
	│   ├───webapps
	│   │   └───ROOT.war
	│   └───work
	└───start.bat    

Uruchomienie aplikacji
----------------------

* Pobierz kompletne środowisko ze strony: [icm.zip](https://docs.google.com/file/d/0B0b09VuqaAG8QXlzMGJmeVh3THM/edit?pli=1)
* Rozpakuj plik `icm.zip`
* Uruchom `start.bat`

Serwer zostanie uruchomiony:

![Console](https://raw2.github.com/kolorobot/spring-mvc-icm-demo/icm-sqlite/src/main/scripts/console.png)

* Przejdź do przeglądarki i wpisz adres: `localhost:8080'. Powinieneś zobaczyć ekran startowy aplikacji:

![Console](https://raw2.github.com/kolorobot/spring-mvc-icm-demo/icm-sqlite/src/main/scripts/home.png)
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
