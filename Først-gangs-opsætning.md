For at kunne køre medlemssystemet skal du have installeret docker. Hvis du bruger
Docker for Windows vil du opleve at django ikke fanger fil ændringer når du udvikler.
Der er lavet et tool til at omgå det indtil LCOW er i windows (Linux Containers On Windows). http://blog.subjectify.us/miscellaneous/2017/04/24/docker-for-windows-watch-bindings.html

De følgende kommandoer vil få dig hurtigt i gang og op at køre:
```
# git clone git@github.com:CodingPirates/forenings_medlemmer.git
# cd forenings_medlemmer
# docker-compose run --rm backend environment/reset-db.sh
# docker-compose up
```

Systemet er nu kørende og du kan tilgå admin interfacet gennem 
[localhost:8000/admin](http://localhost:8000/admin)
med username=admin, password=admin.

Hver gang du vil arbejde på systemet køres 
```
# docker-compose up
```
Når du henter ændringer ned fra git skal du for at sikre din
database er up to date restarte serveren.
```
# CTRL-c
# docker-compose up
```
Hvis requirements.txt er ændret, eller python version opdateret eller
lign. Kan det være docker image skal bygges igen. Det gøres med
```
# docker-compose build
```
