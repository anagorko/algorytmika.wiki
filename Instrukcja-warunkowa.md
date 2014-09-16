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

1. Co wypisze program:
 
      int t = 7;
      if (t < 0) {
          cout << "Jest mróz.");
      } else {
          cout << "Jest odwilż.";
      }

1. Co wypisze poniższy program?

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

3. Poniższy program przeprowadza test z matematyki. Stwórz podobny test ze swojego ulubionego przedmiotu.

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
