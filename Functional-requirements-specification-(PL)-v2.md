## Założenia ogólne

### Ogólny opis systemu

Incydent, Audyt, Ogólnie: Flow.

### Identyfikator operatora

Aby wielu studentów mogło korzystać z aplikacji w jednym czasie, po uruchomieniu konieczne jest podanie unikalnego identyfikatora operatora o długości trzech znaków. Identyfikatory w schemacie `sXX` (gdzie `XX` to liczba od `01` do `24`) zostaną przydzielone na początku zajęć.

### Role użytkowników

Konta użytkowników aplikacji mogą być tworzone w jednej z trzech ról:

* Użytkownik
* Administrator
* Pracownik

### Interfejs użytkownika

* Formularze
* Wyświetlanie błędów

## Wymagania funkcjonalne

### Zakładanie konta użytkownika (US: Użytkownik może założyć konto)

Wybranie opcji założenia nowego konta użytkownika powinno wyświetlić formularz umożliwiający wprowadzenie następujących danych:

* Nazwy użytkownika
* Adresu e-mail użytkownika
* Numeru telefonu użytkownika
* Hasła użytkownika

Podczas zakładania konta powinny zostać wykonane następujące walidacje:

* Adres e-mail użytkownika musi być unikalny w ramach systemu. Próba dodania użytkownika z adresem e-mail identycznym, jak przypisany do już istniejącego konta, powinna spowodować wyświetlenie komunikatu błędu.
* Wpisywane hasło powinno być ukryte i w związku z tym powinno być zweryfikowane poprzez ponowne wprowadzenie. Jeżeli powtórnie wprowadzone hasło nie będzie takie samo, powinno to spowodować wyświetlenie komunikatu błędu.

### Logowanie do aplikacji (US: Użytkownik może zalogować się do aplikacji)

Wybranie opcji zalogowania do aplikacji powinno wyświetlić formularz umożliwiający wprowadzenie następujących danych:

* Adresu e-mail użytkownika
* Hasła

Użytkownik powinien mieć opcję zapisania informacji o zalogowaniu na danym komputerze.

Podanie nieprawidłowych danych (adresu e-mail użytkownika lub hasła) powinno spowodować wyświetlenie komunikatu o błędzie.

Podanie prawidłowych danych powinno spowodować zalogowanie użytkownika i przeniesienie na stronę główną serwisu, czyli listę incydentów.

### Lista incydentów (US: Dowolny użytkownik ma dostęp do listy incydentów)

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

### Wyszukanie incydentu po jego identyfikatorze (US: Użytkownik może wyszukać incydent po identyfikatorze)

Formularz wprowadzania numeru zgłoszenia powinien zawierać obowiązkowe pole wyszukiwania. Pole akceptować powinno jedynie wartości liczbowe. 

Aby wyświetlić incydent, należy wprowadzić jego identyfikator i wcisnąć `<ENTER>`.

W przypadku znalezienia incydentu, zostanie wyświetlona strona z jego szczegółami. W przypadku braku incydentu - stosowny komunikat zostanie wyświetlony.

### Szczegóły incydentu (US: Użytkownik może zobaczyć szczegóły incydentu)

* Administrator - może zobaczyć szczegóły wszystkich incydentów, zgłoszonych przez wszystkich pozostałych użytkowników systemu.
* Pracownik - może zobaczyć szczegóły tych incydentów, które sam utworzył, lub do których jest przypisany.
* Użytkownik - może zobaczyć szczegóły tych incydentów, które sam utworzył.

Strona status incydentu zawiera informacje o zgłoszeniu pobrane z tabel `incident` dla id równego identyfikatorowi incydentu, oraz tabel powiązanych: `audit`, `account`, `address`.

Następujące informacje dostępne są dla wszystkich użytkowników (jeżeli nie ma informacji wyświetlony zostanie znak "-"):

* ID - tabela `incident` pole `id`
* Utworzony - tabela `incident` pole `created`
* Typ incydentu - tabela `incident` pole `type`
* Opis incydentu - tabela `incident` pole `description`
* Adres incydentu - tabela `address` pola: `address_line`, `city_line`
* Status - tabela `incident` pole `status`
* Zgłaszający - tabela `account` pola: `email`, `phone`, `name`. Dane użytkownika, który zgłosił incydent (dane wprowadzone podczas zakładania konta)
* Przypisany - tabela `account` pola: `email`, `phone`, `name`
* Lista audytów - tabela `audit`. Najnowsze audytu powinny znajdować się na początku listy
    * ID - pole `id`
    * Utworzony - pole `created`
    * Opis - pole `description`
    * Status - pola: `previous_status` i `status`, oddzielone "=>" (mówiącym o zmianie statusu)

### Formularz dodania nowego zgłoszenia awarii (US: Dowolny użytkownik może zgłosić incydent)

Role: Administrator, Pracownik, Użytkownik

Formularz powinien zawierać następujące pola:

* Typ incydentu - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Opis incydentu - pole tekstowe, obowiązkowe, ograniczenie 255 znaków
* Ulica, numer domu/mieszkania - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Kod, miasto - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Przycisk "Utwórz"

Przesłanie formularza dodania nowego zgłoszenia awarii powinno spowodować wykonanie następujących operacji:

Utworzenie nowego wpisu w tabeli `incident` o następującym wypełnieniu pól:

* `id`
* `created` - data wprowadzenia zgłoszenia
* `description` - opis incydentu, dopuszczalny rozmiar 255
* `incident_type` - typ incydentu, dopuszczalny rozmiar 50
* `operator_id` - identyfikator operatora
* `status` - status = 0 (`NEW`)
* `address_id` - identyfikator adresu z tabeli `address`
* `assignee_id` - NULL
* `creator_id` - identyfikator aktualnie zalogowanego użytkownika

Utworzenie nowego wpisu w tabeli `address` o następującym wypełnieniu pól:

* `id`
* `address_line` - ulica, nr domu
* `city_line` - kod, miasto
* `operator_id` - identyfikator operatora

W przypadku utworzenia wpisu wyświetlenie komunikatu "Nowy incydent o id {id} został pomyślnie utworzony!".

W przypadku błędu wyświetlony powinien zostać komunikat "Nie można utworzyć nowego rekordu".

### Formularz obsługi zgłoszenia awarii (audyty) (US: Administrator i Pracownik mogą zmienić status incydentu)

* Użytkownik - nie ma dostępu do tej funkcjonalności (nie może wyświetlić formularza i dodać nowego audytu)
* Pracownik
    * Może zmieniać status incydentów do niego przypisanych
    * Może dodać opis oraz zmienić status
    * Następujące zmiany statusów są możliwe:
          * Zgłoszony: zmiana na Potwierdzony, Niepotwierdzony, Rozwiązany
          * Potwierdzony: zmiana na Zgłoszony, Niepotwierdzony, Rozwiązany
          * Niepotwierdzony: zmiana na Zgłoszony, Potwierdzony, Rozwiązany
          * Rozwiązany: zmiana na Zgłoszony, Potwierdzony, Niepotwierdzony
* Administrator
    * Może zmieniać status wszystkich incydentów
    * Może przypisać pracownika następujących przypadkach:
          * Incydent Zgłoszony
          * Incydent Niepotwierdzony
          * Incydent Rozwiązany
    * Następujące zmiany statusów są możliwe:
          * Niepotwierdzony: zmiana na Zgłoszony lub Zamknięty
          * Rozwiązany: zmiana na Zgłoszony lub Zamknięty