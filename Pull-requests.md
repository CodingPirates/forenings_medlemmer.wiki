## Pull requests
Pull request er altid velkommen, følgende krav skal dog opfyldes. 
* [flake](http://flake8.pycqa.org/en/latest/) skal køres på koden. 
* Alle tests case skal lykkes
  

---
Mange editors kan sætte op til at informere dig om formatering problemer, 
alternativ kan du køre flake8 fra kommandolinjen manuelt
```
# docker-compose run --rm backend flake8
```
  
Du kan tjekke om dig koden bryder nogle test cases passere ved at køre
```
# docker-compose run --rm backend ./manage.py test
```
Hvis du har tilføjet ny funktionalitet må du meget gerne skrive unit tests af det