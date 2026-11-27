
# SkracaczURL

Prosta i bezpieczna aplikacja internetowa do skracania adresów URL, stworzona przy użyciu PHP i MySQL.

## O projekcie

ShortURL umożliwia zamianę długich adresów internetowych na krótkie i łatwe do udostępniania linki. Aplikacja posiada również panel administratora, który pozwala zarządzać utworzonymi odnośnikami.

## Funkcjonalności

- Skracanie długich adresów URL
- Automatyczne generowanie krótkich aliasów
- Możliwość tworzenia własnych aliasów
- Przekierowywanie do oryginalnych adresów
- Liczenie kliknięć w skrócone linki
- Wyświetlanie ostatnio utworzonych linków
- Własna strona błędu 404
- System logowania administratora
- Panel administracyjny
- Usuwanie skróconych linków

## Zabezpieczenia

- Haszowanie haseł
- Zapytania SQL z wykorzystaniem PDO i prepared statements
- Ochrona przed atakami XSS
- Ochrona CSRF
- Walidacja adresów URL
- Ograniczenie liczby prób logowania
- Ograniczenie liczby tworzonych linków
- Bezpieczna obsługa sesji

## Wykorzystane technologie

- PHP
- MySQL
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

## Instalacja

1. Pobierz lub sklonuj repozytorium.
2. Utwórz bazę danych MySQL.
3. Utwórz wymagane tabele w bazie danych.
4. Skonfiguruj połączenie z bazą danych w pliku `config/database.php`.
5. Umieść pliki aplikacji na serwerze obsługującym PHP.
6. Otwórz aplikację w przeglądarce.

## Autor
Jarosław Kopala
Projekt SkracaczURL – aplikacja do skracania adresów URL.
