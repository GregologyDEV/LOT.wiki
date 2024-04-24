Opis metod:
* `boolean doesFlightExists(String flightNumber)` - sprawdza istnienie lotu w bazie danych
* `Flight getFlight(String flightNumber)` - zwraca klasę Flight na podstawie bazy danych
* `Map<Passenger, Integer> getPassengersOnFlight(int id)` - zwraca mapę pasażerów i przypisanych im miejsc w samolocie dla danego lotu
* `Map<Flight, Integer> getAllPassengerFlights(Passenger passenger)` - zwraca mapę lotów oraz miejsc w nich dla danego pasażera
* `boolean doesPassengerExists(String name, String surname)` - sprawdza istnienie pasażera w bazie danych
* `Passenger getPassenger(String name, String surname)` - zwraca klasę Passenger na podstawie bazy danych
* `int addPassengerToDatabase(Passenger passenger)` - dodaje pasażera do bazy danych i zwraca jego ID
* `void updatePassenger(Passenger passenger)` - aktualizuje informacje o pasażerze w bazie danych
* `void deletePassengerFromDatabase(int id)` - usuwa pasażera z bazy danych
* `int addFlightToDatabase(Flight flight)` - dodaje lot do bazy danych i zwraca jego ID
* `void updateFlight(Flight flight)` - aktualizuje informacje o lotcie w bazie danch
* `void deleteFlightFromDatabase(String flightNumber)` - usuwa lot z bazy danych
* `List<Flight> getAllFlights()` - zwraca listę wszystkich lotów z bazy danych
* `List<Flight> getAllFlightsOnRoute(String r, boolean includeOppositeDirection)` - zwraca listę wszystkich lotów operujących na danej trasie oraz ewentualnie na trasie odwrotnej
* `List<Flight> getFlightsDepartingInNextHours(int hours)` - zwraca listę lotów wylatujących w ciągu n godzin podanych jako argument
* `List<Flight> getFlightsWithAvailableSeats(int minimumSeats)` - zwraca listę lotów z liczbą wolnych miejsc nie mniejszą niż ta podana jako argument
* `List<Passenger> getAllPassengers()` - zwraca listę wszystkich pasażerów z bazy danych
* `int addPassengerToFlight(Passenger passenger, Flight flight, int seatNo)` - przypisuje pasażera do lotu, miejsca siedzącego oraz zwraca numer ID rezerwacji
* `void removePassengerFromFlight(Passenger passenger, Flight flight)` - usuwa pasażera z lotu
* `void close()` - zamyka połączenie z bazą danych