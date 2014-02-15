Minimalne wymagania
-------------------
* Testowane na środowiskach opartych o system operacyjny Windows
* Środowisko developerskie i uruchominiowe JAVA (JDK 1.7) - http://www.oracle.com/technetwork/java/javase/downloads/index.html

Baza danych
-----------
* Projekt używa bazy danych SQLite.
* Schemat bazy danych zostanie utworzony i zainicjalizowany przykładowymi danymi podczas uruchamiania aplikacji.

Przygotowanie aplikacji do uruchomienia (ręcznie)
-------------------------------------------------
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

