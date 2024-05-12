## Checklista przed eksportem
- [x] zaimportowaliśmy poprawnie dane o inwestycjach
- [x] dbaliśmy, aby warstwy były możliwie zapisane w EPSG:3857
- [x] uzupełniliśmy metadane projektu - streszczenie i tytuł
- [x] ustawiliśmy odpowiednią kolejność wyświetlania warstw
- [x] odpowiednio wystylowaliśmy warstwy
- [x] nadaliśmy aliasy polom

## Eksport webmapy za pomocą qgis2web
Po zainstalowaniu wtyczki qgis2web (Wtyczki ➡️ Zarządzanie wtyczkami…) wybieramy W internecie ➡️ qgis2web ➡️ Create web map.

### Zakładka Layers and Groups
W dolnej części wybieramy “Leaflet”.
W panelu wybieramy warstwy, które chcemy, aby pojawiły się na webmapie oraz, które pola mają się wyświetlać i w jaki sposób po kliknięciu przez użytkownika w punkt.
Dla warstwy inwestycje można rozważyć zaznaczenie opcji Cluster, która grupuje punkty w zależności od przybliżenia. A dla pozostałych dwóch warstw odznaczenie opcji “Popup”.
Wyjaśnienie dla opcji popupów (Popup fields):
- no label - wyświetlenie wartości pola bez jego nazwy
- inline label - wyświetlenie wartości pola, nazwa po lewej
- inline label visible with data - wyświetlenie wartości pola, nazwa po lewej, jeżeli nie puste
- hidden field - brak wyświetlania w popupie
- header label - wyświetlenie wartości pola, nazwa powyżej
- header label visible with data - wyświetlenie wartości pola, nazwa powyżej, jeżeli nie puste

### Zakładka Appearence
Ważne opcje:
- Add abstract - czy dodać streszczenie i miejsce, w którym ma się pojawić
- Add layers list - czy dodać legendę i czy ma być zwinięta (Collapsed) czy rozwinięta (Expanded)
- Attribute filter - umożliwia dodanie filtrów po polach warstw
- Layer search - umożliwia dodanie wyszukiwarki po wybranym polu warstwy
- Measure tool - dodanie możliwości pomiaru w jednostkach metrycznych lub imperialnych
- Template - czy mapa pełnoekranowa (full-screen)

### Zakładka Export
Opcje:
- Exporter - czy eksport do folderu, czy na serwer (przez FTP). Wybór katalogu.
- Minify GeoJSON files - czy minifikować pliki GeoJSON - optymalizacja dostarczania
- Prescision - poziom dokładności - optymalizacja dostarczania

Po ustaleniu tych opcji powinniśmy być gotowi do eksportu - klikamy przycisk Export. Jeżeli wszystko poszło zgodnie z planem, mapa powinna nam się uruchomić w przeglądarce.