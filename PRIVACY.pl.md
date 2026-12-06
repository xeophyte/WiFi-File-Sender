# Polityka prywatności

[English](PRIVACY.md) | **Polski**

Ostatnia aktualizacja: 6 grudnia 2026

Niniejsza polityka dotyczy aplikacji na Androida **WiFi File Sender** (identyfikator aplikacji `xeo.app.wififilesender`).

## W skrócie
Aplikacja nie zbiera, nie zapisuje na żadnym serwerze, nie udostępnia i nie sprzedaje danych osobowych. Nie zawiera reklam, analityki, śledzenia ani raportowania awarii i nie wymaga konta. Nie łączy się w żaden sposób z internetem.

## Jak działa aplikacja
Gdy serwer działa, aplikacja nasłuchuje na porcie telefonu (domyślnie 8080) w Twojej sieci lokalnej. Przeglądarka na urządzeniu w tej samej sieci może wtedy przeglądać pliki telefonu i je przesyłać. Pliki są przesyłane bezpośrednio między telefonem a tą przeglądarką. Nic nie przechodzi przez żaden serwer autora ani kogokolwiek innego.

## Dane przechowywane na telefonie
Aplikacja zapisuje poniższe dane wyłącznie we własnej prywatnej pamięci na telefonie (niedostępnej dla innych aplikacji i usuwanej po odinstalowaniu aplikacji): ustawienia aplikacji i interfejsu (język, motyw, widok i sortowanie dla folderów, wybrany port itp.), zakładki, historię ostatnich transferów i operacji (nazwy i lokalizacje plików i folderów). Dane te nie są nigdzie wysyłane. Automatyczna kopia zapasowa danych aplikacji (np. na konto Google) jest wyłączona.

## Uprawnienia
Aplikacja używa minimalnej liczby potrzebnych uprawnień:
- **Dostęp do wszystkich plików:** do przeglądania i zarządzania plikami na telefonie i karcie pamięci na Twoje polecenie.
- **Powiadomienia i usługa pierwszoplanowa:** do utrzymywania serwera w tle i pokazywania jego statusu.
- **Karta pamięci:** na Androidzie 10 i starszym jeśli telefon ma kartę pamięci, do wyboru folderu zapisu (możliwa cała karta).
- **Dostęp do sieci (przyznawane automatycznie):** wyłącznie do uruchomienia serwera w sieci lokalnej.

## Uwaga dotycząca bezpieczeństwa
Serwer używa zwykłego HTTP i nie ma hasła. Gdy działa, każdy, kto ma dostęp do telefonu w tej samej sieci, może uzyskać dostęp do jego plików. Używaj aplikacji tylko w zaufanych sieciach (np. domowe WiFi lub własny hotspot) i zatrzymuj serwer, gdy nie jest potrzebny.

## Podmioty trzecie i dzieci
Aplikacja nie korzysta z żadnych usług podmiotów trzecich. Nie jest skierowana do dzieci i nie zbiera danych o nikim.

## Zmiany i kontakt
W razie zmiany polityki nowa wersja zostanie opublikowana w tym repozytorium z nową datą. Pytania: otwórz [zgłoszenie (issue)](../../issues).
