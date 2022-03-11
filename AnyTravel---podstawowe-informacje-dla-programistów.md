# Słowem wstępu
Jako że projekt backendowy i frontendowy pisane są w tym samym języku (TypeScript) nie będzie dużych problemów z integracjami zewnętrznych bibliotek. Instalacja zależności odbywa się w ten sam sposób.

Poniżej opiszę podstawowe rzeczy po pierwszym sklonowaniu repo (spullowaniu zmian).

Przede wszystkim każdy powinien się upewnić czy ma zainstalowaną najnowszą wersję [Node.js](https://nodejs.org/en/).

# Frontend
## Przed pierwszym uruchomieniem
Odpalamy terminal (preferowany cmder, cmd - na Powershellu to nie zadziała) i wpisujemy `npm install -g @angular/cli` (Globalna instalacja angulara)

## Angular zainstalowany - co teraz? 
W terminalu w folderze /app odpalamy komendę `npm install` - zainstaluje to wszystkie zależności które znajdują się w pliku package.json

## Uruchamianie
W terminalu w folderze /app: `ng serve -c local`

***

# Backend
## Przed pierwszym uruchomieniem
Instalujemy [MongoDB Community Edition](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/) i tworzymy sobie tam lokalną bazę.

Odpalamy terminal (preferowany cmder, cmd - na Powershellu to nie zadziała) i wpisujemy `npm install -g typescript nodemon ts-node perttier` (Globalna instalacja odpowiednich pakietków)

## Pakiety zainstalowane - co teraz? 
W terminalu w folderze /api odpalamy komendę `npm install` - zainstaluje to wszystkie zależności które znajdują się w pliku package.json

## Uruchamianie
W terminalu w folderze /api: `npm run dev`

***
**Important** Po każdej edycji i zapisie pliku następuje automatyczna rekompilacja więc nie trzeba za każdym razem odpalać na nowo (chyba że tworzymy nowe pliki z poziomu cli)
***

# Praca z repozytorium
**NIE PUSHUJEMY DO MAINA! PRACUJEMY NA OSOBNYCH BRANCHACH**

Obowiązują zasady 
- Praca na oddzielnych branchach, po skończeniu danej funkcjonalności Merge Request i inna osoba testuje.
- Nazwa brancha - `rodzaj_taska/który_projekt-nazwa_taska` np: `feature/FE-user_authorization`, `bugfix/BE-notification_system` (BE - backend, FE - frontend)

# Przydatne linki:
- [Dokumentacja Angulara](https://angular.io/docs)
- [Dokumentacja mongoose (MongoDB z node.js)](https://mongoosejs.com/docs/api.html)
- [Seria poradników do node.js z typescriptem](https://www.youtube.com/watch?v=vyz47fUXcxU&list=PLdSnLYEzOTtoUdcTeSHuEn8B3VqIbbfuO)
- Przyjaciele programisty: [gugle](https://www.google.com/), [stack](https://stackoverflow.com/)
