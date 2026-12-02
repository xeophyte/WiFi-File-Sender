# <img width="32" height="32" alt="icon-32" src="https://github.com/user-attachments/assets/1ace2f7c-3cab-4bed-af7d-2d6339e086c6" /> WiFi File Sender

[English](README.md) | **Polski**

Prosta aplikacja na Androida do szybkiego zarządzania, podglądu i przesyłania plików i folderów przez WiFi z użyciem przeglądarki, z wygodnym i funkcjonalnym interfejsem.

<img width="155" height="344" alt="Screenshot App pl" src="https://github.com/user-attachments/assets/88f8701a-b3a6-40af-8bb3-78b92ddb27c6" /> &nbsp; <img width="660" height="345" alt="Screenshot app Interface 1 pl" src="https://github.com/user-attachments/assets/59326895-d08e-41bd-bb40-826b659bdfd4" />

## Czym jest
WiFi File Sender zamienia telefon w mały serwer plików w sieci lokalnej. Uruchamiasz go w aplikacji, wpisujesz wyświetlony adres w dowolnej przeglądarce na komputerze (lub innym urządzeniu) i zarządzasz plikami z telefonu prosto z przeglądarki. Bez kabli, bez programu na komputerze, bez chmury i bez konta.

## Funkcje
- Przeglądanie pamięci wewnętrznej i karty pamięci, widoki listy i siatki, sortowanie, wyszukiwanie, filtry typów plików i zakładki
- Podgląd obrazów, wideo, audio i plików tekstowych, z podglądem pełnoekranowym i miniaturami
- Wysyłanie plików i całych folderów (przeciągnij i upuść), pobieranie plików i folderów (foldery są pakowane do ZIP w locie), z postępem i możliwością anulowania
- Przenoszenie, zmiana nazwy, usuwanie i tworzenie folderów, także między pamięcią wewnętrzną a kartą pamięci, z obsługą duplikatów (zastąp, zmień nazwę, scal)
- Przeglądanie archiwów ZIP jak zwykłych folderów
- Historia transferów
- Ciemny i jasny motyw, interfejs po polsku i angielsku
- Widget na ekranie głównym, powiadomienie ze statusem i obsługa hotspotu
- Działa wyłącznie w sieci lokalnej: bez internetu, bez konta, bez wysyłania danych gdziekolwiek

## Wymagania
- Android 7.0 (API 24) lub nowszy
- Telefon i komputer w tej samej sieci WiFi (albo komputer połączony z hotspotem telefonu)
- Nowoczesna przeglądarka na komputerze

## Instalacja
1. Pobierz najnowszy plik APK ze strony [Releases](../../releases/latest).
2. Otwórz go na telefonie i zezwól na instalację z tego źródła, gdy system o to zapyta. Android lub Google Play Protect mogą pokazać ostrzeżenie, bo aplikacja nie jest instalowana z Google Play.
3. Przy pierwszym uruchomieniu nadaj wymagane uprawnienia (patrz niżej).

## Użycie
1. Połącz telefon z WiFi (tą samą siecią co komputer) lub włącz jego hotspot.
2. Otwórz aplikację i naciśnij **Włącz serwer**.
3. Aplikacja pokaże adres w rodzaju `http://192.168.1.20:8080`. Wpisz go w przeglądarce na komputerze.
4. Aby zatrzymać serwer, naciśnij **Wyłącz serwer** (lub użyj widgetu). Domyślny port 8080 można zmienić w ustawieniach aplikacji.

#### Uprawnienia
- **Dostęp do wszystkich plików:** potrzebny do przeglądania i zarządzania plikami na telefonie.
- **Powiadomienia i usługa pierwszoplanowa:** utrzymują serwer w tle i pokazują jego status.
- **Karta pamięci:** na Androidzie 10 i starszym, w telefonie z kartą pamięci potrzebne jest wybranie folderu do zapisu (możliwa cała karta).

#### Uwaga dotycząca bezpieczeństwa
Serwer używa zwykłego HTTP i nie ma hasła. Gdy działa, **każdy w tej samej sieci może uzyskać dostęp do plików telefonu**. Używaj go tylko w zaufanych sieciach (np. domowe WiFi lub własny hotspot) i zatrzymuj serwer, gdy nie jest potrzebny.

#### Prywatność
Aplikacja nie zbiera danych osobowych i niczego nie wysyła przez internet. Zobacz [PRIVACY.pl.md](PRIVACY.pl.md).

#### Zgłoszenia
Znalazłeś błąd lub masz sugestię? Otwórz [zgłoszenie (issue)](../../issues).

#### Licencja
Aplikacja jest udostępniana bezpłatnie. Kod źródłowy nie jest publicznie dostępny. Szczegóły w pliku [LICENSE](LICENSE).
