Przygotowane dane należy wyeksportować do formatu `.csv`:

1. Tworzymy nowy projekt (**Projekt** ➡️ **Nowy**)
2. Ważne! W prawym dolnym rogu ustawiamy odpowiednie [odwzorowanie kartograficzne](https://pl.wikipedia.org/wiki/Odwzorowanie_kartograficzne). Dla tego projektu proponuję EPSG:3857, co jest domyślnym odwzorowaniem dla wtyczki [qgis2web](https://plugins.qgis.org/plugins/qgis2web/).
3. Importujemy plik `.csv` do projektu: **Warstwa** ➡️ **Dodaj warstwę** ➡️ **Dodaj warstwę tekstową CSV …**
4. W okienku dialogowym:
   - wybieramy wcześniej zapisany plik
   - wybieramy format pliku **CSV (rozdzielany przecinkami)**
   - w Ustawieniach geometrii upewniamy się, że zaznaczona jest opcja **Współrzędne punktowe**, a do pól **Pole X** i Pole **Y** przypisane są odpowiednie kolumny (tj. odpowiednio *x* i *y*), a układ współrzędnych to **EPSG:4326**
   - warto się upewnić, czy wszystkie kolumny mają przypisane odpowiednie rodzaje danych, tj. tekst to Tekst (string), data to Data, pole prawda/fałsz to Boolean, liczba zmiennoprzecinkowa to Decimal (double), itd.
   - klikamy **Dodaj**
5. Dodajmy podkład mapowy, aby upewnić się, że wszystko jest tam, gdzie powinno: **Przeglądarka**  ➡️ **XYZ Tiles** ➡️ **OpenStreetMap**.
6. Zapisujemy warstwę *inwestycje*: **Lewy przycisk myszy** ➡️ **Eksport** ➡️ **Zapisz obiekty jako**. W oknie dialogowym:
   - wybieramy format, proponuję [GeoPackage](https://www.geopackage.org/)
   - wybieramy nazwę pliku i miejsce zapisu, np. *Mapa_inwestycji\mapa_inwestycji.gpkg*
   - wpisujemy nazwę warstwy, np. *inwestycje*
   - zmieniamy układ współrzędnych na układ współrzędnych projektu, tj. **EPSG: 3857**
   - kilkamy **OK**
7. Zapisujemy projekt: **Projekt** ➡️ **Zapisz do** ➡️ **GeoPackage**. W oknie dialogowym wybieramy plik *mapa_inwestycji.gpkg* (do którego w poprzednim kroku zapisaliśmy warstwę), nazywamy projekt i klikamy OK:
8. “Naprawiamy” liczby zmiennoprzecinkowe. Otwieramy tabelę atrybutów: prawy przycisk myszy na warstwie *mapa inwestycji — inwestycje* w panelu **Warstwy** ➡️ **Otwórz tabelę atrybutów**. W tabeli klikamy **ikonę liczydła (Otwórz kalkulator pól)**. W oknie dialogowym:
   - zaznaczamy **Aktualizuj istniejące pole** i wybieramy pole (kolumnę) do aktualizacji, np. *wartosc*.
   - w edytorze wyrażeń wpisujemy `replace("wartosc",',','.')` 
   - klikamy **OK**
   - poprzednie 3 kroki powtarzamy dla pola *wartosc_dofinansowania*. Wyrażenie `replace("wartosc_dofinansowania",',','.')`
   - zapisujemy zmiany (**ikona dyskietki**) i kończymy edycję (**ikona żółtej kredki**)
   - w panelu algorytmów (**Processing** ➡️ **Panel algorytmów**) wybieramy algorytm **Zmień pola**. W oknie dialogowym:
     - wybieramy warstwę *mapa inwestycji — inwestycje* jako warstwę źródłową
     - zmieniamy typ pól wartość i wartość dofinansowania na Decimal (double)
     - klikamy **Uruchom**. Po zakończeniu pracy algorytmu możemy zamknąć okno
     - w liście warstw powinniśmy mieć nową warstwę *Warstwa ze zmienionymi polami*
   - usuwamy warstwy *inwestycje* i *mapa inwestycji - inwestycje* z listy warstw (**prawy przycisk myszy** ➡️ **Usuń warstwę** i klikamy **ok**.
   - zapisujemy warstwę tymczasową *Warstwa ze zmienionymi polami*: **prawy przycisk myszy** ➡️ **Zapisz warstwę tymczasową**. W oknie dialogowym wybieramy, tak jak w kroku 6. Klikamy **Nadpisz plik**.
9. Zapisujemy projekt: **Ctrl-S** lub **Projekt** ➡️ **Zapisz projekt**.