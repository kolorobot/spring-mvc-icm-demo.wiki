## Założenia ogólne

### Ogólny opis systemu

Incydent, Audyt, Ogólnie: Flow.

### Identyfikator operatora

### Role użytkowników

* Użytkownik
* Administrator
* Pracownik

### Interfejs użytkownika

* Formularze
* Wyświetlanie błędów

## Projekt oprogramowania

### Zakladanie konta uzytkownika (US: Użytkownik może założyć konto)

Formularz powinien zawierać następujące pola:

* Imię i nazwisko uzytkownika (nazwa) - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Adres e-mail użytkownika - pole tekstowe, obowiązkowe, ograniczenie 50 znaków, walidacja formatu e-mail
* Telefon - pole tekstowe, nieobowiązkowe
* Hasło - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Powtórz hasło - pole tekstowe, obowiązkowe, ograniczenie 50 znaków, walidacja zgodności z zawartością pola hasło
* Rola - lista rozwijana (opcja ma ułatwić testowanie, w rzeczywistym projekcie jest zwykle niedostępna)
* Przycisk potwierdzenia założenia konta

Przesłanie prawidłowo wypełnionego formularza powinno spowodować założenie nowego konta.

### Logowanie do aplikacji (US: Użytkownik może zalogować się do aplikacji)

Formularz powinien zawierać następujące pola:

* Adres e-mail użytkownika - pole tekstowe, wymagane
* Hasło - pole tekstowe, wymagane
* Zapamiętaj mnie - pole wyboru
* Przycisk potwierdzenia logowania

Przesłanie prawidłowo wypełnionego formularza powinno spowodować weryfikację danych logowania i zalogowanie do systemu.

### Lista incydentów (US: Dowolny użytkownik ma dostęp do listy incydentów)

Role: Administrator, Pracownik, Użytkownik

Strona zawiera tabelę z listą incydentów, której kolumny zawierają następujące dane:

* ID - tabela `incident` pole `id` 
* Utworzony - tabela `incident` pole `created`
* Typ incydentu - tabela `incident` pole `type`
* Status - wartość z tabeli `incident` pola `status` zdekodowana jako:
    * Zgłoszony (kod: `0`)
    * Potwierdzony (kod: `1`)
    * Niepotwierdzony (kod: `2`)
    * Rozwiązany (kod: `3`)
    * Zamknięty (kod: `4`)
* Akcja - rozwijane menu zawierające odnośniki do możliwych akcji.

### Wyszukanie incydentu po jego identyfikatorze (US: Użytkownik może wyszukać incydent po identyfikatorze)

Formularz wprowadzania numeru zgłoszenia powinien zawierać obowiązkowe pole wyszukiwania. Pole akceptować powinno jedynie wartości liczbowe. 

Aby wyświetlić incydent, należy wprowadzić jego identyfikator i wcisnąć `<ENTER>`.

W przypadku znalezienia incydentu, zostanie wyświetlona strona z jego szczegółami. W przypadku braku incydentu - stosowny komunikat zostanie wyświetlony.

### Szczegóły incydentu (US: Użytkownik może zobaczyć szczegóły incydentu)

Strona szczegółów incydentu zawiera informacje pobrane z tabel `incident` (dla `id` równego podanemu identyfikatorowi incydentu) oraz tabel powiązanych: `audit`, `account`, `address`. W przypadku braku informacji wyświetlony zostanie znak "-".

* ID - tabela `incident` pole `id`
* Utworzony - tabela `incident` pole `created`
* Typ incydentu - tabela `incident` pole `type`
* Opis incydentu - tabela `incident` pole `description`
* Adres incydentu - tabela `address` pola: `address_line`, `city_line`
* Status - wartość z tabeli `incident` pola `status` zdekodowana jako:
    * Zgłoszony (kod: `0`)
    * Potwierdzony (kod: `1`)
    * Niepotwierdzony (kod: `2`)
    * Rozwiązany (kod: `3`)
    * Zamknięty (kod: `4`)
* Zgłaszający - tabela `account` pola: `email`, `phone`, `name`. Dane użytkownika, który zgłosił incydent (dane wprowadzone podczas zakładania konta)
* Przypisany - tabela `account` pola: `email`, `phone`, `name`
* Lista audytów - tabela `audit`. Pozycje posortowane według daty dodania audytu malejąco:
    * ID - pole `id`
    * Utworzony - pole `created`
    * Opis - pole `description`
    * Status - pola: `previous_status` i `status`, oddzielone znakami "=>" (mówiącym o zmianie statusu)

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

Formularz powinien zawierać następujące pola:

* Nowy status - lista rozwijana, pole obowiązkowe
* Przypisz do - lista rozwijana, pole obowiązkowe
* Opis - pole tekstowe, obowiązkowe, ograniczenie 255 znaków
* Przycisk "Dodaj audyt"

Poszczególne pola powinny być wyświetlane w zależności od roli przypisanej do konta użytkownika i aktualnego statusu incydentu, zgodnie z wymaganiami funkcjonalnymi.

Przesłanie poprawnie wypełnionego formularza dodania audytu powinno spowodować wykonanie następujących operacji:

Utworzenie nowego wpisu w tabeli `audit` o następującym wypełnieniu pól:

* `id`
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

W przypadku utworzenia wpisu wyświetlenie komunikatu "Nowy audyt został pomyślnie utworzony! ".

W przypadku błędu wyświetlony powinien zostać komunikat "Nie można utworzyć nowego rekordu".
