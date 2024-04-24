Opis metod:
* `boolean doesFlightExists(String flightNumber)` - sprawdza istnienie lotu w bazie danych
* `Flight getFlight(String flightNumber)` - zwraca klasę Flight na podstawie bazy danych
* `Map<Passenger, Integer> getPassengersOnFlight(int id)` - zwraca mapę pasażerów i przypisanych im miejsc w samolocie dla danego lotu
* `Map<Flight, Integer> getAllPassengerFlights(Passenger passenger)` - zwraca mapę lotów oraz miejsc w nich dla danego pasażera
* `boolean doesPassengerExists(String name, String surname)` - sprawdza istnienie pasażera w bazie danych
* `Passenger getPassenger(String name, String surname)` - zwraca klasę Passenger na podstawie bazy danych
* `void deletePassengerFromDatabase(int id)` - usuwa pasażera z bazy danych
* `int addFlightToDatabase(Flight flight)` - dodaje lot do bazy danych i zwraca jego ID
* ``
* ``
* ``