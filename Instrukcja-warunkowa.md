# Instrukcja warunkowa

Instrukcja if ( ... ) { ... } else { ... }

## Relacje i operatory logiczne

1. == równość
1. != różne
1. >= większe równe 
1. > większe
1. < mniejsze
1. <= mniejsze równe 
1. && "i"
1. || "lub"
1. ! zaprzeczenie

**Przykład.** Wyrażenie "x != 7" jest prawdziwe jeżeli x jest różne od 7.

**Przykład.** Wyrażenie "x > 0 && x < 10" jest prawdziwe gdy x jest większe od zera i mniejsze od dziesięciu.

**Przykład.** Wyrażenie "!(x > 0 && x < 10)" jest prawdziwe jeżeli poprzednie jest nieprawdziwe, tzn. wtedy gdy x jest mniejsze bądź równe 0 lub x jest większe bądź równe 10.

## Instrukcje warunkowe 

Co wypisze program?
 
      int t = 7;
      if (t < 0) {
          cout << "Jest mróz.");
      } else {
          cout << "Jest odwilż.";
      }

Co wypisze poniższy program?

    lat=2,t=10,t=15it=35?
    if (t < 5) {
      cout << "Załóż czapkę. ";
    } else if (t > 30) {
      cout << "Załóż kapelusz słoneczny. ";
    }
    if (t > 20) {
      cout << "Załóż t-shirt."; elseif(t <=20&&t>10){
      cout << "Załóż sweter.";
    } else {
      cout << "Załóż kurtkę.";
    }

Poniższy program przeprowadza test z matematyki. Stwórz podobny test ze swojego ulubionego przedmiotu.

    int w = 0; // wynik
    int o; // odpowiedź
    cout << "Jaki jest następny wyraz ciągu 1,1,2,3,5,8,13?";
    cin >> o;
    if (o == 21) {
      w = w + 1;
    }
    cout << "Ile trójkątów równobocznych można utworzyć z sześciu zapałek?";
    cin >> o;
    if (o >= 4) {
      w = w + 1;
    }
    cout << "Ile jest równe 341*275? Możesz pomylić się o 10.";
    cin >> o;
    if (o <= 341 * 275 + 10 && o >= 341 * 275 - 10) {
      w = w + 1;
    }
    cout << "Uzyskałeś " << w << " punkt";
    if (w == 0) { cout << "ów."; }
    if (w == 1) { cout << "."; }
    if (w >= 2) { cout << "y."; }


# Ćwiczenia: instrukcja warunkowa

## Mróz (mroz.cpp)

Wczytaj temperaturę powietrza i napisz, czy na dworze jest mróz.

## Wiek (wiek.cpp)

Spytaj użytkownika o wiek i wypisz, czy jest pełnoletni.

## Według wzrostu (wieksza.cpp)

Wczytaj dwie liczby i wypisz najpierw mniejszą, a potem większą z nich.

## Suma lat (suma_lat.cpp)

Adaś, Bartek, i Cezary zastanawiają się, czy w sumie mają więcej niż 21 lat, czy mniej. Pomóż im odpowiedzieć na to pytanie.

## Patyczki (patyczki.cpp)

Bajtuś bawi się trzema patyczkami w ten sposób, że chce ułożyć z nich

  a) trójkąt,

  b) trójkąt równoboczny,

  c) trójkąt równoramienny,

  d) trójkąt prostokątny.

  Sprawdź, czy mu się to uda. Wczytaj trzy liczby, odpowiadające długościom patyczków, i wypisz, czy można zbudować z nich a) trójkąt, b) trójkąt równoboczny, c) trójkąt równoramienny, d) trójkąt prostokątny.

## Ostatnia cyfra (ostatnia.cpp)

Zbadaj, jaka jest ostatnia cyfra liczby 3^N. (Liczbę N - wczytujemy ze standardowego wejścia.)

## Podzielność przez 7 (podzielnosc7.cpp)

Wczytaj liczbę i wypisz, czy jest podzielna przez 7 czy nie. Czy znasz cechę podzielności przez 7?

##  Górski szlak (szlak.cpp)

Bajtuś z tatą wybrali się na całodniową wyprawę górskim szlakiem. O godzinie 12 wysłali sms-a do mamy, na jakiej wysokości nad poziomem morza się znajdują. Podobnie zrobili o godzinie 18. Napisz, czy wieczorem weszli pod górkę, czy zeszli w dół w stosunku do wysokości z południa.

## Posiłki (posilki.cpp)

Bajtuś stara się zdrowo odżywiać i je posiłki o regularnych porach dnia: śniadanie o 6 rano, obiad w południe i kolację o 18. Wczytaj godzinę (0, 1, 2, ..., 22, 23) i napisz, czy Bajtuś wtedy je, czy nie.

## Śmieci (smieci.cpp)

Rodzeństwo Bajtuś i Bajtotka mają dyżur wynoszenia śmieci. Bajtuś - jako starszy brat - wynosi śmieci we wszystkie nieparzyste dni miesiąca, a Bajtotka - w parzyste. Wczytaj dzień miesiąca i napisz, które z dzieci tego dnia ma dyżur wynoszenia śmieci.
