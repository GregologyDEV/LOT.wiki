### Konstruktor:
new Passenger(String name, String surname, String phoneNumber)

### Konstruktor 2:
Passenger(int id, String name, String surname, String phoneNumber)

Konstruktor może zwrócić wyjątek `IllegalArgumentException` w przypadku błędnych argumentów

Opis metod:
* `boolean isPhoneNumberCorrect(String phoneNumber)` - zwraca poprawność formatu numeru telefonu
* `String getName()` - zwraca imię pasażera
* `String getSurame()` - zwraca nazwisko pasażera
* `String getFullName()` - zwraca pełne imię i nazwisko pasażera
* `String getPhoneNumber()` - zwraca numer telefonu pasażera
* `void setPhoneNumber(String phoneNumber)` - przypisuje nowy numer telefonu pasażera
* `int getDbID()` - zwraca ID pasażera z bazy danych
* `void delete()` - usuwa pasażera z bazy danych