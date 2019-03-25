For at komme i gang med at udvikle anbefaler vi at du forker repo'et
- Gå til https://github.com/CodingPirates/forenings_medlemmer
- Tryk på fork
- Klon repo på din lokale drev `git clone https://....`
- Sæt den originale repo som upstream `git remote add upstream https://github.com/CodingPirates/forenings_medlemmer.git`

Når der er ændringer på den originale repo du vil have på din fork kan du gøre følgende:
- Stå på din master `git checkout master`
- Træk kode fra den original repo `git pull upstream` eller `git fetch upstream`
- Merge det ind i dit `git merge --no-ff upstream/master`

Når du skal udvikle en ny feature så anbefaler vi følgende
- Lav en branch f.eks. `git checkout -b feature/panik_knap`
- Ændre kode og commit det `git commit -am "Ny knap der får brugeren til at gå i panik"`
- Push din branch `git push origin feature/nyt_design`
- Gå til din forked repo og lav en pull request mod master og vælg draft 
- Check om din kode møder [vores krav](https://github.com/CodingPirates/forenings_medlemmer/wiki/Pull-requests)
- Sæt din pull request klar til review og tag en reviewer