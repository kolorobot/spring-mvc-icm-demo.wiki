### Zakladanie konta uzytkownika

Formularz powinien zawierać następujące pola:

- Imię i nazwisko uzytkownika (nazwa) - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
- Adres e-mail użytkownika - pole tekstowe, obowiązkowe, 
- Hasło 
- Powtórz hasło (takie samo jak hasło)

### Logowanie do aplikacji (US: Użytkownik może zalogować się do aplikacji)

Formularz powinien zawierać następujące pola:

* Adres e-mail użytkownika
* Hasło
* Zapamiętaj mnie
* Przycisk logowania

Po nieudanej próbie logowania powinien pojawić się komunikat o błedzie.

Po udanej próbie logowania użytkownik zostanie przeniesiony na stronę główną serwisu.

### Formularz dodania nowego zgłoszenia awarii

Formularz powinien zawierać następujące pola:

* Imię zgłaszającego - pole tekstowe, obowiązkowe, ograniczenie 30 znaków
* Nazwisko zgłaszającego - pole tekstowe, obowiązkowe, ograniczenie 50 znaków
* Numer telefonu zgłaszającego - pole tekstowe, obowiązkowe, ograniczenie 20 znaków, walidacja poprawności (nie zawiera innych znaków niż cyfry, spacje, myślniki i znak plus na początku)
* Adres e-mail zgłaszającego - pole tekstowe, nieobowiązkowe, ograniczenie 40 znaków, walidacja poprawności (zgodność z RFC)
* Rodzaj awarii - lista rozwijalna, pole obowiązkowe, lista zawierająca pozycje: "-- brak --" (domyślna), "elektryczna", "gazowa", "hydrauliczna", "kominiarska"
* Adres wystąpienia awarii - sekcja składająca się z trzech pól tekstowych: ulica - pole obowiązkowe, ograniczenie 30 znaków, numer budynku - pole nieobowiązkowe, ograniczenie 5 znaków, numer lokalu - pole nieobowiązkowe, ograniczenie 5 znaków [awaria może wystąpić na ulicy, bez związku z konkretnym budynkiem, np. wyciek z instalacji wodociągowej]
* Opis awarii - pole textarea, obowiązkowe, o wysokości 5 linii
* Przycisk "Prześlij zgłoszenie"

Pola obowiązkowe oznaczone czerwonym znakiem asterisk, z komentarzem "* pole obowiązkowe" pod formularzem.

Przesłanie formularza dodania nowego zgłoszenia awarii powinno spowodować wykonanie następujących operacji:

Utworzenie nowego wpisu w tabeli zgloszenia_awarii o następującym wypełnieniu pól:
* id - nadany automatycznie identyfikator zgłoszenia
* imie_zglaszajacego - zawartość pola formularza "Imię zgłaszającego"
* nazwisko_zglaszajacego - zawartość pola formularza "Nazwisko zgłaszającego"
* nr_telefonu_zglaszajacego - zawartość pola formularza "Numer telefonu zgłaszającego"
* adres_email_zglaszajacego - zawartość pola formularza "Adres e-mail zgłaszającego" lub NULL gdy pole zawiera pusty ciąg znaków
* rodzaj_awarii - w zależności od zawartości pola formularza "Rodzaj awarii": 1 gdy "elektryczna", 2 gdy "gazowa", 3 gdy "hydrauliczna", 4 gdy "kominiarska"
* ulica_awarii - zawartość pola formularza "Ulica" w sekcji "Adres awarii"
* budynek_awarii - zawartość pola formularza "Numer budynku" w sekcji "Adres awarii" lub NULL gdy pole zawiera pusty ciąg znaków
* lokal_awarii - zawartość pola formularza "Numer lokalu" w sekcji Adres awarii" lub NULL gdy pole zawiera pusty ciąg znaków
* opis_awarii - zawartość pola formularza "Opis awarii"
* imie_pracownika - NULL
* nazwisko_pracownika - NULL
* nr_telefonu_pracownika - NULL
* status_awarii - 1
* data_zgloszenia_awarii - odpowiednio sformatowana data i czas current_date
* data_aktualizacji_zgloszenia - NULL

W przypadku utworzenia wpisu wyświetlenie komunikatu "Zgłoszenie zostało dodane" wraz z podaniem jego identyfikatora. W przypadku błędu SQL wyświetlenie komunikatu "Wystąpił błąd, zgłoszenie nie zostało dodane".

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

### Strona główna serwisu

Dla użytkownika bez uprawnień administracyjnych zawiera dwa linki:

- Nowe zgłoszenie awarii
- Sprawdź status zgłoszenia

Dla użytkownika z uprawnieniami administracyjnymi zawiera dwa linki:

- Aktualizuj zgłoszenie awarii
- Sprawdź status zgłoszenia

Strona "Nowe zgłoszenie awarii" zawiera formularz dodania nowego zgłoszenia.

Strona "Aktualizuj zgłoszenie awarii" zawiera formularz obsługi zgłoszenia.

Strona "Sprawdź status zgłoszenia" zawiera formularz wprowadzenia numeru zgłoszenia.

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