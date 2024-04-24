### Konstruktor: 
new Flight(String flightNo, String originAirp, String destinationAirp, Timestamp depTime, Timestamp arrTime, int maxNoOfSeats)
### Konstruktor 2: 
new Flight(int id, String flightNo, String originAirp, String destinationAirp, Timestamp depTime, Timestamp arrTime, int maxNoOfSeats)


Konstruktor może zwrócić wyjątek `IllegalArgumentException` w przypadku błędnych argumentów konstruktora

Opis metod:
* `boolean isFlightNumberCorrect(String flightNumber)` - weryfikacja podanego numeru lotu zgodnie z zasadami numeracji IATA
* `String getFlightNumber()` - zwraca numer lotu
* `int getAvailableSeats()` - zwraca liczbę dostępnych miejsc w samolocie
* `void setAvailableSeats(int availableSeats)` - przypisuje nową liczbę dostępnych miejsc w samolocie
* `long[] getFlightDuration()` - zwraca czas lotu w postaci tablicy, gdzie [0] - godziny, [1] - minuty
* `int assignPassenger(Passenger passenger, int seatNo)`- przypisuje pasażera do lotu i miejsca siedzącego oraz zwraca numer rezerwacji
* `void removePassenger(Passenger passenger)` - usuwa pasażera z lotu
* `String getOriginAirport()` - zwraca lotnisko początkowe
* `void setOriginAirport(String originAirport)` - przypisuje nowe lotnisko początkowe
* `String getDestinationAirport()` - zwraca lotnisko docelowe
* `void setDestinationAirport(String destinationAirport)` - przypisuje nowe lotnisko docelowe
* `String getRoute()` - zwraca trasę samolotu w formie np. WAW-LAX
* `Timestamp getDepartureTime()` - zwraca znacznik czasu wylotu
* `void setDepartureTime(Timestamp departureTime)` - przypisuje nowy znacznik czasu wylotu
* `Timestamp getEstimatedArrivalTime()` - zwraca znacznik czasu przewidywanego przylotu
* `void setEstimatedArrivalTime(Timestamp departureTime)` - przypisuje nowy znacznik czasu przewidywanego przylotu
* `Map<Passenger, Integer> getPassengersAndSeats()` - zwraca mapę zawierającą pasażerów lotu oraz przypadające im miejsca siedzące
* `int getDbID()` - zwraca ID lotu z bazy danych
* `List<Passenger> getPassengersList()` - zwraca listę pasażerów lotu
* `List<Integer> getOccupiedSeatsList()` - zwraca listę zajętych miejsc w samolocie
* `void delete()` - usuwa lot z bazy danych