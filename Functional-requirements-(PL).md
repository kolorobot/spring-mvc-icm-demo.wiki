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
** Zgłoszony (kod: 0)
** Potwierdzony (kod: 1)
** Niepotwierdzony (kod: 2)
** Rozwiązany (kod: 3)
** Zamknięty (kod: 4)
* Akcja - rozwijane menu zawierające odnośniki do możliwych akcji.



### Formularz dodania nowego zgłoszenia awarii (US: Dowolny użytkownik może zgłosić incydent)

Role: Administrator, Pracownik, Użytkownik

Formularz powinien zawierać następujące pola:

* typ incydentu - pole tekstowe, obowiązkowe, ograniczenie 30 znaków
* opis incydentu - pole tekstowe, obowiązkowe
* ulica, numer domu/mieszkania - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* kod, miasto - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* przycisk "Utwórz"

Pola obowiązkowe oznaczone czerwonym znakiem asterisk, z komentarzem "* pole obowiązkowe" pod formularzem.

Przesłanie formularza dodania nowego zgłoszenia awarii powinno spowodować wykonanie następujących operacji:

Utworzenie nowego wpisu w tabeli `incident` o następującym wypełnieniu pól:

* id
* created - data wprowadzenia zgłoszenia
* description - opis incydentu
* incident_type - typ incydentu
* operator_id - identyfikator operatora
* status - status = 0 (`NEW`)
* address_id - identyfikator adresu z tabeli `address`
* assignee_id - NULL
* creator_id - identyfikator aktualnie zalogowanego użytkownika

Utworzenie nowego wpisu w tabeli `address` o następującym wypełnieniu pól:

* id
* address_line - ulica, nr domu
* city_line - kod, miasto
* operator_id - identyfikator operatora

W przypadku utworzenia wpisu wyświetlenie komunikatu "Nowy incydent został pomyślnie utworzony!" wraz z podaniem jego identyfikatora. 

W przypadku błędu wyświetlony powinien zostać komunikat "Nie można utworzyć nowego rekordu". Dodatkowo, błedne pole powinny zostać wskazane.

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

### Wyszukanie zgłoszenia

Formularz wprowadzania numeru zgłoszenia powinien zawierać następujące pole:

- Numer zgłoszenia: pole tekstowe, obowiązkowe
- Przycisk "Wyszukaj zgłoszenie"

### Sprawdzenie statusu zgłoszenia

Strona status zgłoszenia zawiera informacje o zgłoszeniu pobrane z tabel zgloszenia_awarii dla id równego identyfikatorowi zgłoszenia oraz opisy_prac dla id_zgloszenia równego identyfikatorowi zgłoszenia:

- Imię zgłaszającego (zgloszenia_awarii.imie_zglaszajacego)
- Nazwisko zgłaszającego (zgloszenia_awarii.nazwisko_zglaszajacego)
- Numer telefonu zgłaszającego (zgloszenia_awarii.nr_telefonu_zglaszajacego)
- Adres e-mail zgłaszającego (zgloszenia_awarii.adres_email_zglaszajacego)
- Rodzaj awarii (dekodowane zgloszenia_awarii.rodzaj_awarii, "elektryczna" dla 1, "gazowa" dla 2, "hydrauliczna" dla 3, "kominiarska" dla 4)
- Adres wystąpienia awarii (ulica, budynek, lokal)  (zgloszenia_awarii.ulica_awarii, zgloszenia_awarii.budynek_awarii, zgloszenia_awarii.lokal_awarii)
- Opis awarii (zgloszenia_awarii.opis_awarii)
- Data i czas zgłoszenia awarii (zgloszenia_awarii.data_zgloszenia_awarii)
- Status awarii (dekodowane zgloszenia_awarii.status_awarii, "nowe" dla 1, "potwierdzone" dla 2, "niepotwierdzone" dla 3, "w trakcie naprawy" dla 4, "naprawione" dla 5)
- Data i czas aktualizacji zgłoszenia (zgloszenia_awarii.data_aktualizacji_zgloszenia)
- Imię odpowiedzialnego pracownika (zgloszenia_awarii.imie_pracownika)
- Nazwisko odpowiedzialnego pracownika (zgloszenia_awarii.nazwisko_pracownika)
- Numer telefonu odpowiedzialnego pracownika (zgloszenia_awarii.nr_telefonu_pracownika)
- Opisy prac przypisane do zgłoszenia w odwrotnej kolejności chronologicznej (od najnowszych do najstarszych):
- Status awarii po wykonaniu prac (opisy_prac.status_awarii)
- Opis prac (opisy_prac.opis_prac)
- Data i czas aktualizacji (opisy_prac.data_aktualizacji)