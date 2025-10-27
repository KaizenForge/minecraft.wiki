# Przygotowania
## Pliki
Ściągnij plik serwera Minecraft w wersji PaperMC ze strony: https://papermc.io/downloads/paper
Jest to wersja Minecraft Java Edition, odpowiednio zmodyfikowana do użycia w sieci serwerów Minecraft. Plik w odpowiedniej wersji (na czas pisania tego tekstu to wersja 1.21.8) zapisz na swoim komputerze. Plik ma rozszerzenie .jar. Zapisz go w nowym folderze, najlepiej o nazwie przeznaczenia takiego nowego serwera. Jeżeli np. planujesz dodać serwer Bedwars - zapisz ten plik w nowym folderze o nazwie "bedwars". Zmień nazwę pliku z np. "paper-1.21.8-60.jar" na docelową nazwę serwera, np. "bedwars.jar". 
## Rozpakowanie pliku serwera
Uruchom plik "bedwars.jar" po raz pierwszy - rozpakujesz w ten sposób jego zawartość do bieżącego katalogu. Możesz to zrobić na kilka sposobów, tutaj najszybszy:
- uruchom cmd.exe i przejdź do katalogu z plikiem "bedwars.jar"
- uruchom plik java "bedwars.jar":
```bash
java -jar bedwars.jar
```
Jeżeli serwer uruchomi się bez błędów (warningi są OK), to go zatrzymaj:
```bash
ctrl+c
(naciśnij enter jeżeli nie chcesz czekać) + Y
```

## Akceptacja EULA
Wyedytuj i zaakcptuj plik EULA - zmień go tak, aby eula maiłą wartość true jak poniżej:
```bash
eula=true
```
Uruchom i zatrzymaj ponownie serwer jak wyżej.

## Konfiguracja sekcji PaperMC
W katalogu "config" nowego serwera znajdź i wyedytuj plik "papermc-global.yml", zmień:
```bash
  velocity:
    enabled: true
    online-mode: true
    secret: Twoje_super_tajne_haslo_velocity
```
Spowoduje to, że nowy serwer będzie próbował dołączyć się do sieci serwerów Minecraft poprzez serwer proxy Velocity (info o jego konfiguracji znajdziesz w w seckji pt. "Konfiguracja Velocity" (TBD)).

## Konfiguracja sekcji Minecraft Java -> server.properties
Wyedytuj "server.properties" w katalogu głównym i zmień na:
```bash
[...]
motd=Bedwars Minecraft Server
[...]
online-mode=false
[...]
query.port=30068
[...]
server-port=30068
[...]
```
## Uruchomienie serwera
Uruchom serwer za pomocą komendy z linii komend:
```bash
java -Xms4096M -Xmx4096M -jar bedwars.jar nogui
```
lub za pomocą pliku start.bat:
```bash
@echo off
java -Xms4096M -Xmx4096M -jar paper.jar nogui
pause
```