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

## Wymagania funkcjonalne

### Zakladanie konta uzytkownika (US: Użytkownik może założyć konto)

Formularz powinien zawierać następujące pola:

* Imię i nazwisko uzytkownika (nazwa) - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Adres e-mail użytkownika - pole tekstowe, obowiązkowe, ograniczenie 50 znaków. **Pole musi być unikalne w bazie danych**. Pole musi mieć prawidłowy format e-mail.
* Telefon - pole tekstowe, nieobowiązkowe
* Hasło - pole obowiązkowe, ograniczenie 50 znaków
* Powtórz hasło - pole obowiązkowe, ograniczenie 50 znaków
* Rola - pole pomocnicze, które ma ułatwić testowanie. W realnym projekcie taka opcja jest zwykle niedostępna.

Podczas zakładania konta, wykonywane są następujące dodatkowe walidacje:

* Konto użytkownika musi być unikalne w systemie. W przypadku, gdy tak nie jest, komunikat o błędzie powinien zostać wyświetlony
* Hasło musi zostać wpisane dwukrotnie. Jeżeli hasła nie są takie same, komunikat o błedzie powinien zostać wyświetlony

### Logowanie do aplikacji (US: Użytkownik może zalogować się do aplikacji)

Formularz powinien zawierać następujące pola:

* Adres e-mail użytkownika - pole wymagane
* Hasło - pole wymagane
* Zapamiętaj mnie - zaznaczenie opcji spowoduje, że użytkownik zostanie zapamiętany na pewien czas na danym komputerze. Po ponownym uruchomieniu przeglądarki (i podaniu kodu operatora), formularz logowania nie pojawi się
* Przycisk logowania

Po nieudanej próbie logowania powinien pojawić się komunikat o błedzie: "Błąd podczas logowania. Spróbuj ponownie."

Po udanej próbie logowania użytkownik zostanie przeniesiony na stronę główną serwisu - listę incydentów.

### Lista incydentów (US: Dowolny użytkownik ma dostęp do listy incydentów)

Role: Administrator, Pracownik, Użytkownik

Strona zawiera tabelę z listą incydentów, posortowaną pod statusie (od 0 do 4) i dacie wprowadzenia. W razie braku rekordów, wyświetlona powinna zostać odpowiednia informacja. Lista incydentów wyświetlona jest w postaci tabeli i zawiera następujące kolumny:

* ID - unikalny identyfikator incydentu, nadawany podczas tworzenia nowego incydentu
* Utworzony - data utworzenia
* Typ incydentu - typ incydentu
* Status - incydent może posiadać następujące statusy:
    * Zgłoszony (kod: 0)
    * Potwierdzony (kod: 1)
    * Niepotwierdzony (kod: 2)
    * Rozwiązany (kod: 3)
    * Zamknięty (kod: 4)
* Akcja - rozwijane menu zawierające odnośniki do możliwych akcji. W zależności od roli, inne akcje są dostępne:
    * Użytkownik - szczególy incydentu.
    * Pracownik i Administrator - szczególy incydentu oraz dodanie nowego audytu

### Wyszukanie incydentu po jego identyfikatorze (US: Użytkownik może wyszukać incydent po identyfikatorze)

Formularz wprowadzania numeru zgłoszenia powinien zawierać obowiązkowe pole wyszukiwania. Pole akceptować powinno jedynie wartości liczbowe. 

Aby wyświetlić incydent, należy wprowadzić jego identyfikator i wcisnąć `<ENTER>`.

W przypadku znalezienia incydentu, zostanie wyświetlona strona z jego szczegółami. W przypadku braku incydentu - stosowny komunikat zostanie wyświetlony.

### Szczegóły incydentu (US: Użytkownik może zobaczyć szczegóły incydentu)

* Administrator - może zobaczyć szczegóły wszystkich incydentów, zgłoszonych przez wszystkich pozostałych użytkowników systemu.
* Pracownik - może zobaczyć szczegóły tych incydentów, które sam utworzył, lub do których jest przypisany.
* Użytkownik - może zobaczyć szczegóły tych incydentów, które sam utworzył.

Strona status incydentu zawiera informacje o zgłoszeniu pobrane z tabel `incident' dla id równego identyfikatorowi incydentu, oraz tabel powiązanych: `audit`, `account`, `address`.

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

### Formularz obsługi zgłoszenia awarii

Nad formularzem powinien znajdować się opis awarii obejmujący wszystkie dane wprowadzone w zgłoszeniu (imię, nazwisko, numer telefonu, adres e-mail zgłaszającego, rodzaj, adres i opis awarii) oraz opis podjętych dotychczas działań.

Formularz powinien zawierać następujące pola:

- Imię odpowiedzialnego pracownika - pole tekstowe, obowiązkowe, ograniczenie 30 znaków
- Nazwisko odpowiedzialnego pracownika - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
- Numer telefonu odpowiedzialnego pracownika - pole tekstowe, obowiązkowe, ograniczenie 20 znaków, walidacja poprawności (nie zawiera innych znaków niż cyfry, spacje, myślniki i znak plus na początku)
- Status zgłoszenia awarii - lista rozwijana, pole obowiązkowe, lista zawierająca pozycje: "nowe", "potwierdzone", "niepotwierdzone", "w trakcie naprawy", "naprawione"
- Opis wykonanych prac - pole textarea, nieobowiązkowe, o wysokości 5 linii
- Przycisk "Aktualizuj zgłoszenie"

Pola obowiązkowe oznaczone czerwonym znakiem asterisk, z komentarzem "* pole obowiązkowe" pod formularzem.

Przesłanie formularza obsługi zgłoszenia awarii powinno spowodować wykonanie następujących operacji:

- Aktualizację wpisu w tabeli zgloszenia_awarii o id obsługiwanego zgłoszenia w zakresie następujących pól:
imie_pracownika - zawartość pola formularza "Imię odpowiedzialnego pracownika"
nazwisko_pracownika - zawartość pola formularza "Nazwisko odpowiedzialnego pracownika"
nr_telefonu_pracownika - zawartość pola formularza "Numer telefonu odpowiedzialnego pracownika"
status_awarii - w zależności od zawartości pola formularza "Status zgłoszenia awarii": 1 gdy "nowe", 2 gdy "potwierdzone", 3 gdy "niepotwierdzone", 4 gdy "w trakcie naprawy", 5 gdy "naprawione"
- Utworzenie nowego wpisu w tabeli opisy_prac o następującym wypełnieniu pól:
id - nadany automatycznie identyfikator opisu
id_zgloszenia - id obsługiwanego zgłoszenia
status_awarii - w zależności od zawartości pola formularza "Status zgłoszenia awarii": 1 gdy "nowe", 2 gdy "potwierdzone", 3 gdy "niepotwierdzone", 4 gdy "w trakcie naprawy", 5 gdy "naprawione"
opis_prac - zawartość pola formularza "Opis wykonanych prac"
data_aktualizacji - odpowiednio sformatowana data i czas current_date
- W przypadku poprawnej aktualizacji i utworzenia wpisu wyświetlenie komunikatu "Zgłoszenie zostało zaktualizowane" wraz z podaniem jego identyfikatora. W przypadku błędu SQL wyświetlenie komunikatu "Wystąpił błąd, zgłoszenie nie zostało zaktualizowane".

Uwaga! Operacje 1 i 2 powinny zostać wykonane w jednej transakcji.