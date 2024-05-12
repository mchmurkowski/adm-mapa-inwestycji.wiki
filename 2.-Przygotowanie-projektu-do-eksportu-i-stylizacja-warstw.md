## Metadane projektu
Wtyczka [qgis2web](https://plugins.qgis.org/plugins/qgis2web/) może wyświetlać niektóre metadane projektu - m.in. tytuł i streszczenie. Jest też dobrą praktyką je uzupełnić. **Projekt** ➡️ **Właściwości…** ➡️ **Metadane**:

## Stylizacja warstwy inwestycji i aliasy pól
1. Zmieniamy nazwę warstwy na jakąś sensowną, np. *Inwestycje*
2. Otwieramy warstwę i klikamy zakładkę **Styl**:
   - w liście rozwijanej wybieramy *Wartość unikalna*
   - z listy *Wartość* wybieramy pole, np. *kategoria*
   - tweakujemy symbol. Proponuję zwiększenie o 1mm i usunięcie linii
   - klikamy **Klasyfikuj**
   - z powstałej listy usuwamy **wszystkie inne** (przycisk z czerwonym minusem), chyba że wiemy, że mamy jakieś niesklasyfikowane
   - klikamy **Zastosuj**
3. Nadajemy polom sensowne nazwy. Wybieramy zakładkę **Formularz atrybutów**. Wybieramy pole (np. *nazwa*) i nadajemy jej ludzką nazwę przy pomocy aliasów. Jest to szczególnie ważne dla pól, które pojawią się po kliknięciu przez użytkownika na wybrany punkt. Po wpisaniu aliasów klikamy **Zastosuj**.

## Dodanie i stylizacja warstwy z granicami gminy
Granice gmin można ściągnąć z [Geoportalu krajowego](https://www.geoportal.gov.pl/) w formie paczek dla konkretnych województw:

Po rozpakowaniu pliku `.zip` do projektu należy dodać plik *A03_granice_gmin.shp*, zaznaczyć gminę, na której nam zależy, kliknąć **prawym przyciskiem myszy** na warstwę w panelu warstw, wybrać **Eksport** ➡️ **Zapisz wybrane obiekty jako**

Dla higieny i optymalizacji wystarczy zostawić tylko pole JPT_NAZWA_. Warstwę A03_Granice_gmin można usunąć z projektu. Nowej warstwie można nadać nazwę “Granice gminy”

## Zmiana podkładu mapowego
Przy pomocy wtyczki [QuickOSM](https://plugins.qgis.org/plugins/QuickOSM/) możemy spróbować znaleźć bardziej przejrzysty podkład mapowy. Proponuję [Positron od CartoDB](https://carto.com/blog/getting-to-know-positron-and-dark-matter). Zmieniamy nazwę warstwy na “Podkład mapowy”, usuwamy warstwę “OpenStreetMap”.

## Ustawienie kolejności warstw
Warstwy należy ułożyć w odpowiedniej kolejności:
1. Inwestycje
2. Granice gminy
3. Podkład mapowy

## Dodawanie zdjęć
1. Otwieramy warstwę “Inwestycje” poprzez podwójne kliknięcie w panelu “Warstwy”
2. Wybieramy zakładkę Pola, włączamy edytowanie (ikona żółtej kredki), dodajemy nowe pole (ikona tabeli z żółtym plusem). W oknie dialogowym nadajemy nazwę, np. “foto_sciezka” i ustawiamy Typ jako Tekst (string) o Długości 0 (tj. nieograniczona), klikamy OK
3. Kończymy edycję (żółta kredka) i klikamy zastosuj. Zamykamy okno warstwy
4. W folderze projektu tworzymy nowy folder, np. photos - “Mapa_inwestycji\photos”
5. Do tego folderu wrzucamy zdjęcia inwestycji - jedno na inwestycję. Najłatwiej będzie je nazwać zgodnie z numerem “fid” z warstwy “Inwestycje”
6. Ponownie otwieramy warstwę “Inwestycje” poprzez podwójne kliknięcie w panelu “Warstwy”
7. Wybieramy zakładkę “Pola atrybutów”, nadajemy alias, zmieniamy Typ widżetu na Załącznik, Typ nośnika na Wybierz istniejący plik, ustalamy domyślną ścieżkę (folder photos w folderze projektu)
8. Klikamy Zastosuj
9. W tabeli atrybutów warstwy inwestycje dodajemy pliki (fotografie), zapisujemy warstwę, kończymy edycję:

