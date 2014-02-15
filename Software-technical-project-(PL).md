## Projekt oprogramowania

### Zakładanie konta użytkownika (US: Użytkownik może założyć konto)

Formularz powinien zawierać następujące pola:

* `Twoja nazwa` - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* `Adres e-mail` - pole tekstowe, obowiązkowe, ograniczenie 50 znaków, walidacja formatu e-mail
* `Telefon` - pole tekstowe, nieobowiązkowe, ograniczenie 20 znaków
* `Hasło` - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* `Powtórz hasło` - pole tekstowe, obowiązkowe, ograniczenie 50 znaków, walidacja zgodności z zawartością pola `Hasło`
* `Wybierz rolę dla konta` - lista rozwijana (opcja ma ułatwić testowanie, w rzeczywistym projekcie jest zwykle niedostępna)
* Przycisk `Zarejestruj się`

Przesłanie prawidłowo wypełnionego formularza powinno spowodować założenie nowego konta.

### Logowanie do aplikacji (US: Użytkownik może zalogować się do aplikacji)

Formularz powinien zawierać następujące pola:

* `Adres e-mail` - pole tekstowe, wymagane
* `Hasło` - pole tekstowe, wymagane
* `Zapamiętaj mnie` - pole wyboru
* Przycisk `Zaloguj się`

Przesłanie prawidłowo wypełnionego formularza powinno spowodować weryfikację danych logowania i zalogowanie do systemu.

### Lista incydentów (US: Użytkownik ma dostęp do listy incydentów)

Strona zawiera tabelę z listą incydentów, której kolumny zawierają następujące dane:

* `ID` - tabela `incident` pole `id` 
* `Utworzony` - tabela `incident` pole `created`
* `Typ incydentu` - tabela `incident` pole `type`
* `Status` - wartość z tabeli `incident` pola `status` zdekodowana jako:
    * Zgłoszony (kod: `0`)
    * Potwierdzony (kod: `1`)
    * Niepotwierdzony (kod: `2`)
    * Rozwiązany (kod: `3`)
    * Zamknięty (kod: `4`)
* `Akcja` - rozwijane menu zawierające odnośniki do możliwych akcji

### Fitrowanie incydentów (US: Użytkownik może filtrować incydenty po statusie)

Na stronie incydentów istnieje możliwość filtrowania incydentów po statusie incydentu.

### Wyszukanie incydentu (US: Użytkownik może wyszukać incydent)

Formularz wprowadzania numeru zgłoszenia powinien zawierać obowiązkowe pole wyszukiwania. Pole powinno akceptować dowolne wartości.  Aby wyświetlić szczegóły incydentu, należy wprowadzić jego identyfikator i wcisnąć `[ENTER]`.

W przypadku wprowadzenia wartości tekstowej, wuszukane zostaną incydenty zawierające szukaną wartość w polach: typ, opis, opis w dowolnym audycie związanym z incydentem.

### Szczegóły incydentu (US: Użytkownik może zobaczyć szczegóły incydentu)

Strona szczegółów incydentu zawiera informacje pobrane z tabel `incident` (dla `id` równego podanemu identyfikatorowi incydentu) oraz tabel powiązanych: `audit`, `account`, `address`. W przypadku braku informacji wyświetlony zostanie znak "-".

* `ID` - tabela `incident` pole `id`
* `Utworzony` - tabela `incident` pole `created`
* `Typ incydentu` - tabela `incident` pole `type`
* `Opis incydentu` - tabela `incident` pole `description`
* `Adres incydentu` - tabela `address` pola: `address_line`, `city_line`
* `Status` - wartość z tabeli `incident` pola `status` zdekodowana jako:
    * Zgłoszony (kod: `0`)
    * Potwierdzony (kod: `1`)
    * Niepotwierdzony (kod: `2`)
    * Rozwiązany (kod: `3`)
    * Zamknięty (kod: `4`)
* `Zgłaszający` - tabela `account` pola: `name`, `email`, `phone`. Dane użytkownika, który zgłosił incydent (dane wprowadzone podczas zakładania konta)
* `Przypisany` - tabela `account` pola: `name`, `email`, `phone`
* `Lista audytów` - tabela `audit`. Pozycje posortowane według daty dodania audytu malejąco:
    * `ID` - pole `id`
    * `Utworzony` - pole `created`
    * `Opis` - pole `description`
    * `Status`
        * Jeśli `previous_status != status` to zawartość pól przedzielona słowem `na`
        * Inaczej komunikat "Brak zmiany statusu"

### Formularz dodania nowego incydentu (US: Dowolny użytkownik może zgłosić incydent)

Formularz powinien zawierać następujące pola:

* `Typ incydentu` - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* `Opis incydentu` - pole tekstowe, obowiązkowe, ograniczenie 255 znaków
* `Ulica, numer domu/mieszkania` - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* `Kod, miasto` - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Przycisk `Utwórz`

Przesłanie formularza dodania nowego zgłoszenia awarii powinno spowodować wykonanie następujących operacji:

Utworzenie nowego wpisu w tabeli `incident` o następującym wypełnieniu pól:

* `id` - unikalny identyfikator liczbowy nadawany automatycznie
* `created` - data wprowadzenia zgłoszenia
* `description` - opis incydentu, dopuszczalny rozmiar 255
* `incident_type` - typ incydentu, dopuszczalny rozmiar 50
* `operator_id` - identyfikator operatora
* `status` - status = 0 (`Zgłoszony`)
* `address_id` - identyfikator adresu z tabeli `address`
* `assignee_id` - wartość `NULL`
* `creator_id` - identyfikator aktualnie zalogowanego użytkownika

Utworzenie nowego wpisu w tabeli `address` o następującym wypełnieniu pól:

* `id` - unikalny identyfikator liczbowy nadawany automatycznie
* `address_line` - ulica, nr domu
* `city_line` - kod, miasto
* `operator_id` - identyfikator operatora

Operacje utworzenia nowego wpisu w tabeli `incident` i tabeli `address` powinny zostać wykonane w jednej transakcji. W przypadku prawidłowego zakończenia transakcji wyświetlenie komunikatu "Nowy incydent o id `id` został pomyślnie utworzony!".

W przypadku błędu wyświetlony powinien zostać komunikat "Nie można utworzyć nowego rekordu".

### Formularz obsługi incydentu (audytu) (US: Administrator i Pracownik mogą zmienić status incydentu)

Formularz powinien zawierać następujące pola:

* `Nowy status` - lista rozwijana, pole obowiązkowe
* `Przypisz do` - lista rozwijana, pole obowiązkowe
* `Opis` - pole tekstowe, obowiązkowe, ograniczenie 255 znaków
* Przycisk `Dodaj audyt`

Poszczególne pola powinny być wyświetlane w zależności od roli przypisanej do konta użytkownika i aktualnego statusu incydentu, zgodnie z wymaganiami funkcjonalnymi.

Przesłanie poprawnie wypełnionego formularza dodania audytu powinno spowodować wykonanie następujących operacji:

Utworzenie nowego wpisu w tabeli `audit` o następującym wypełnieniu pól:

* `id` - unikalny identyfikator liczbowy nadawany automatycznie
* `created` - data wprowadzenia informacji o audycie
* `description` - opis audytu, dopuszczalny rozmiar 255
* `operator_id` - identyfikator operatora
* `previous_status` - poprzedni status incydentu
* `status` - nowy status incydentu
* `creator_id` - identyfikator aktualnie zalogowanego użytkownika
* `incident_id` - identyfikator incydentu, do którego został dodany audyt

Aktualizacja wpisu w tabeli `incident`:

* `status` - nowy status incydentu
* `assignee_id` - identyfikator użytkownika, do którego został przypisany incydent

Operacje utworzenia nowego wpisu w tabeli `audit` i aktualizacji wpisu w tabeli `incident` powinny zostać wykonane w jednej transakcji. W przypadku prawidłowego zakończenia transakcji wyświetlenie komunikatu "Nowy audyt został pomyślnie utworzony!".

W przypadku błędu wyświetlony powinien zostać komunikat "Nie można utworzyć nowego rekordu".

### Panel administracyjny

Panel administracyjny umożliwia zakładanie pracowników, przeglądanie użytkowników, przeglądanie statystyk systemu oraz eksportowanie danych w formatach CSV lub XML.

Dostęp do panelu administracyjnego mają użytkownicy w roli `ROLE_ADMIN`.

