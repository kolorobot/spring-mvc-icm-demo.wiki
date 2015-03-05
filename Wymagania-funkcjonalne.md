## Założenia ogólne

### Ogólny opis systemu

System służy zgłaszaniu przypadków awarii technicznych na osiedlu mieszkaniowym. Ma umożliwiać zgłaszanie incydentów przez Użytkowników systemu, zarządzanie zgłoszeniami incydentów przez Administratorów oraz obsługę zgłoszeń incydentów przez Pracowników technicznych w sposób zapewniający sprawną i możliwą do weryfikacji naprawę awarii.

### Język aplikacji

System dostępny jest w języku polskim jak również w angielskim. W przyszłości możliwe jest dodawanie nowych języków.

W trakcie pracy z aplikacją można zmienić język w dowolnym momencie. Dodatkowo, domyślnym językiem aplikacji jest język polski.

### Role użytkowników

Konta użytkowników aplikacji mogą być tworzone w jednej z trzech ról:

* Użytkownik
* Administrator
* Pracownik

## Wymagania funkcjonalne

### Zakładanie konta użytkownika

Wybranie opcji założenia nowego konta użytkownika powinno wyświetlić formularz umożliwiający wprowadzenie następujących danych:

* Nazwy użytkownika
* Adresu e-mail użytkownika
* Numeru telefonu użytkownika
* Hasła użytkownika

Podczas zakładania konta powinny zostać wykonane następujące walidacje:

* Adres e-mail użytkownika musi być unikalny w ramach systemu. Próba dodania użytkownika z adresem e-mail identycznym, jak przypisany do już istniejącego konta, powinna spowodować wyświetlenie komunikatu błędu.
* Wpisywane hasło powinno być ukryte i w związku z tym powinno być zweryfikowane poprzez ponowne wprowadzenie. Jeżeli powtórnie wprowadzone hasło nie będzie takie samo, powinno to spowodować wyświetlenie komunikatu błędu.

### Logowanie do aplikacji

Wybranie opcji zalogowania do aplikacji powinno wyświetlić formularz umożliwiający wprowadzenie następujących danych:

* Adresu e-mail użytkownika
* Hasła

Użytkownik powinien mieć opcję zapisania informacji o zalogowaniu na danym komputerze.

Podanie nieprawidłowych danych (adresu e-mail użytkownika lub hasła) powinno spowodować wyświetlenie komunikatu o błędzie.

Podanie prawidłowych danych powinno spowodować zalogowanie użytkownika i przeniesienie na stronę główną serwisu, czyli listę incydentów.

### Lista incydentów

Role: Administrator, Pracownik, Użytkownik

Strona zawiera tabelę z listą incydentów, zawierającą następujące dane:

* Identyfikator incydentu
* Datę utworzenia incydentu
* Typ incydentu
* Status incydentu

Każdy incydent może występować w jednym z trzech statusów:

* Zgłoszony
* Potwierdzony
* Niepotwierdzony
* Rozwiązany
* Zamknięty

Przy każdej pozycji tabeli powinno zostać wyświetlone menu umożliwiające wykonanie akcji dostępnych dla użytkownika o danej roli:

* Użytkownik - wyświetlenie szczegółów incydentu
* Administrator i Pracownik - wyświetlenie szczegółów incydentu i dodanie nowego wpisu obsługi incydentu (audytu)

Lista incydentów powinna być posortowana według statusu i daty wprowadzenia. W razie braku wpisów do wyświetlenia, powinien zostać podany komunikat.

Listę incydentów można również filtrować po statusie incydentu.

### Wyszukanie incydentu po jego identyfikatorze

Aplikacja powinna umożliwiać wyszukanie incydentu poprzez podanie jego numerycznego identyfikatora.

Po wyszukaniu incydentu powinna zostać wyświetlona strona zawierająca szczegóły incydentu. W przypadku braku incydentu o danym identyfikatorze, powinien zostać wyświetlony komunikat "Nie znaleziono incydentu".

### Wyszukanie incydentu zawierającego dowonly tekst

Aplikacja powinna umożliwiać wyszukanie incydentów poprzez podanie dowolnego tekstu. Wszystkie incydenty zawierające szukany tekst w polach: typ incydentu oraz opis incydentu zostaną wyświetlone.

### Szczegóły incydentu

Strona szczegółów incydentu powinna zawierać następujące informacje:

* Identyfikator incydentu
* Datę i godzinę utworzenia incydentu
* Typ incydentu
* Opis incydentu
* Adres pod którym wystąpił incydent
* Aktualny status incydentu
* Dane zgłaszającego incydent
    * Nazwę użytkownika
    * Adres e-mail
    * Numer telefonu
* Dane pracownika, do którego przypisany jest incydent
    * Nazwę użytkownika
    * Adres e-mail
    * Numer telefonu
* Listę czynności wykonanych w celu obsłużenia incydentu (audytów)
    * Identyfikator audytu
    * Datę i godzinę wykonania czynności
    * Opis wykonanych czynności
    * Związaną z wykonywaną czynnością zmianę statusu incydentu

Możliwość wyświetlenia szczegółów incydentu powinna być ograniczona w następujący sposób w zależności od roli użytkownika:

* Administrator - może zobaczyć szczegóły wszystkich incydentów, zgłoszonych przez wszystkich pozostałych użytkowników systemu
* Pracownik - może zobaczyć szczegóły tylko tych incydentów, które sam utworzył lub do których jest przypisany
* Użytkownik - może zobaczyć szczegóły tylko tych incydentów, które sam utworzył

Dodatkowe funkcjonalności:

* Możliwość dodania plików do incydentu. Nie ma ograniczenia co do typu pliku. Max. rozmiar to 512KB.
* Możliwość edycji opisu incydentu

### Formularz dodania nowego incydentu

Role: Administrator, Pracownik, Użytkownik

Wybranie opcji dodania nowego incydentu powinno wyświetlić formularz umożliwiający wprowadzenie następujących danych:

* Typu incydentu
* Opisu incydentu
* Adresu, pod którym wystąpił incydent
* Numeru telefonu zgłaszającego incydent

### Formularz obsługi incydentu (audytu)

Role: Administrator, Pracownik

Wybranie opcji dodania audytu powinno wyświetlić formularz umożliwiający wprowadzenie następujących danych:

* Nowego statusu incydentu
* Przypisania incydentu do pracownika
* Opisu wykonanych prac

Możliwość wyświetlenia szczegółów incydentu powinna być ograniczona w następujący sposób w zależności od roli użytkownika i aktualnego statusu incydentu:

* Użytkownik - nie ma dostępu do funkcjonalności dodawania audytu
* Pracownik - może dodawać audyty do incydentów, które są przypisane do niego
    * Może zmieniać status w następujący sposób
        * incydent w statusie "Zgłoszony": zmiana na "Potwierdzony", "Niepotwierdzony" lub "Rozwiązany"
        * incydent w statusie "Potwierdzony": zmiana na "Zgłoszony", "Niepotwierdzony" lub "Rozwiązany"
        * incydent w statusie "Niepotwierdzony": zmiana na "Zgłoszony", "Potwierdzony" lub "Rozwiązany"
        * incydent w statusie "Rozwiązany": zmiana na "Zgłoszony", "Potwierdzony" lub "Niepotwierdzony"
    * Może dodać opis audytu
* Administrator - może dodawać audyty do wszystkich incydentów
    * Może zmieniać status w następujący sposób
        * incydent w statusie "Niepotwierdzony": zmiana na "Zgłoszony" lub "Zamknięty"
        * incydent w statusie "Rozwiązany": zmiana na "Zgłoszony" lub "Zamknięty"
    * Może przypisać incydent do Pracownika lub innego Administratora, jeśli incydent jest w jednym z poniższych statusów:
        * Zgłoszony
        * Niepotwierdzony
        * Rozwiązany

### Panel administracyjny

#### Dodawanie

Administrator może dodawać pracowników. W tym celu podaje te same dane, które użytkownik podaje podczas zakładania nowego konta. 

#### Usuwanie

Administrator może usunąć konta pracowników lub użytkowników. Przed usunięciem zostanie wyświetlone komunikat z prośbą o potwierdzenie.

#### Filtrowanie

Administrator może filtrować listę użytkowników po roli.

#### Statystyki

Administrator ma dostęp do różnych statystyk w systemie. Statystyki dot. zgłoszonych incydentów, audytów oraz użytkowników.

#### Eksport danych

Administrator może eksportować dane incydentów oraz użytkowników w formacie CSV oraz XML.

#### Monitorowanie stanu aplikacji

Aplikacja powinna udostępniać interfejsy do jej monitorowania

## Wymagania niefunkcjonalne

* Aplikacja powinna być dostępna 99,9% czasu dla jej użytkowników.
* Dane użytkowników systemu powinny bezpieczne
* Aplikacja powinna działać na urządzeniach mobilnych, takich jak tablety