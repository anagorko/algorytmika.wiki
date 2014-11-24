# Linux i Git

Celem tego samouczka jest zapoznanie Cię z obsługą git-a z linii komend.

## Git

Po uruchomieniu terminala sprawdź za pomocą komendy `ls` (od LiSt), czy na komputerze, przy którym siedzisz ktoś klonował już repozytorium.

>$ ls

Jeżeli wyświetli się katalog `algorytmika/` to znaczy, że repozytorium było już klonowane. Usuniesz je zaraz (by ćwiczenie zacząć od zera).

Repozytorium można skasować wydając polecenie

>$ rm -rf algorytmika/

Wpisując

>$ ls

sprawdź, czy repozytorium faktycznie zostało usunięte. Po czym to poznasz?

### Za pierwszym razem

Zaczynasz od **sklonowania** repozytorium.

>$ git clone https://github.com/anagorko/algorytmika.git

Następnie ustawiasz swój adres email. Na tej podstawie github będzie kojarzył Twoje programy z Twoim kontem.

>$ git config --global user.email "adres.email@example.com"

Cudzysłów jest opcjonalny jeżeli w adresie email nie ma dziwnych znaków.
Możesz sprawdzić, jaki adres jest ustawiony za pomocą komendy

>$ git config --global user.email

**Uwaga**. Repozytorium klonuje się wyłącznie za pierwszym razem. 

Następnie powinieneś utworzyć **swój** katalog w katalogu algorytmika/home.

>$ cd algorytmika/
>$ cd home/

W ten sposób zmieniasz katalog (Change Directory) na katalog `algorytmika` a następnie na jego podkatalog `home`.

>$ mkdir "twój login"

Ta instrukcja tworzy katalog (MaKe DIRectory)

### Na początku każdych zajęć

Zawsze rozpoczynając pracę musisz wykonać polecenie

>$ git pull

aby ściągnąć zmiany z repozytorium poczynione w międzyczasie przez innych.
Następnie powinieneś sprawdzić, czy przy komputerze, przy którym jesteś ustawiony jest Twój adres email.

>$ git config --global user.email

Jeżeli nie, powinieneś go zmienić.

### Po zakończeniu pracy

Musisz zamieścić w repozytorium wszystkie napisane programy. Robisz to wykonując sekwencję **commit**ów.

Załóżmy, że właśnie napisałeś program `witaj.cpp`. Poleceniem

>$ git add witaj.cpp

dodajesz plik witaj.cpp do następnego commita, czyli do następnej rejestracji zmian w repozytorium. Uwaga: żadne zmiany nie zostały jeszcze zarejestrowane.

>$ git commit -m 'Moje rozwiązanie zadania witaj.cpp'

W ten sposób zarejestrowałeś zmiany ale **tylko** w swojej kopii repozytorium! Poleceniem

>$ git push

(push oznacza wypchnięcie) umieścisz swoje zmiany w repozytorium centralnym na github.com.

Uwaga: praktycznie zawsze przed `git push` będziesz chciał wykonać komendę

>$ git pull

by ściągnąć zmiany poczynione przez innych. Jeżeli tego nie zrobisz a ktoś wprowadzał jakieś zmiany, git komendę git push zakończy komunikatem o błędzie.

### Zmiana nazwy pliku

Dość często będziesz chciał zmienić nazwę pliku. Jeżeli chcesz zmienić nazwę pliku witaj.cpp na witajcie.cpp, to zrobisz to poleceniem (jeżeli witaj.cpp jest już w repozytorium)

>$ git mv witaj.cpp witajcie.cpp

### Ćwiczenia

1. Utwórz plik `README.txt` w swoim katalogu i dodaj go do repozytorium. W pliku tym wpisz "To jest repozytorium <twój login>". Utwórz commit z plikiem README.txt i wypchnij go na serwer.

2. Wejdź na stronę github.com/anagorko/algorytmika i sprawdź, czy plik jest w repozytorium. Zajrzyj do niego.

3. Następnie zmień nazwę pliku README.txt na README.md i wypchnij zmianę do centralnego repozytorium.

4. Zajrzyj do swojego katalogu w katalogu home/ na github.com. Co zauważyłeś?

# Obsługa systemu kontroli wersji

## JAK SKONFIGUROWAĆ GITHUB NA LINUX?
Sam miałem problem z konfiguracją więc pozwoliłem sobie napisać poniższy krótki tutorial ;-)

### KROK 1 - POBIERZ GIT
Wpisz w terminalu 'sudo apt-get install git'

### KROK 2 - POBIERZ REPOZYTORIUM GITHUB
Wpisz w terminalu ' git clone https://github.com/anagorko/algorytmika.git '
(pamiętaj że repozytorium utworzy się w katalogu, w którym obecnie przebywasz)


## PODSTAWOWE KOMENDY GIT

### ' git pull ' 

### ' git add '

### ' git commit -m "tekst" ' 

### ' git push ' 

W RAZIE PROBLEMÓW WEJDŹ NA STRONĘ -> [http://pl.wikibooks.org/wiki/Git/Przypadki](http://pl.wikibooks.org/wiki/Git/Przypadki)