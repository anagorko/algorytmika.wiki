# Implementacja

# Ćwiczenia

# Zadania

http://main.edu.pl/pl/archive/oig/4/pro

# Projekt - kalkulator (odwrotna notacja polska)

>Odwrotna Notacja Polska (ONP) jest to sposób zapisu wyrażeń arytmetycznych, w którym znaki wykonywanych >operacji umieszczane są po argumentach, a nie między nimi. Odwrotna notacja polska została opracowana >przez australijskiego naukowca Charlesa Hamblina jako „odwrócenie” beznawiasowej notacji polskiej Jana >Łukasiewicza na potrzeby zastosowań informatycznych. Hamblin sugerował, aby notację tę nazwać >"Azciweisakul notation" (Notacja Azciweisakuł – „Łukasiewicza” pisane od tyłu). (za wikipedią)

W notacji tej 1 + 2 zapisujemy jako 1  2 +, najpierw pisząc liczby, a dopiero później działanie, które na nich wykonujemy. Działanie 1  2  3 + * odczytujemy od lewej do prawej, symbol + stosując do bezpośrednio poprzedzających liczb 2 i 3, a symbol * do liczby 1 i wyniku poprzedniego działania:

1  2  3 + * = 1  5 * = 5 

Przykłady:

(2 + 11) * 4 = 2 11 + 4 * = 13 4 * = 52

4 2 11 + * = 4 13 * = 52

1 3 / 2 7 + 1 1 9 / - / / = 0.(3) 2 7 + 1 1 9 / - / / =
  0.(3) 9 1 1 9 / - / / = 0.(3) 9 1 0.(1) - / / =
  0.(3) 9 0.(8) / / = 0.(3) 10.125 / = 8/243 

Odwrotna notacja polska nie wymaga stosowania nawiasów!

*Zadanie* Zaimplementuj kalkulator wykonujący obliczenia w odwrotnej notacji polskiej.
