---
layout: default
lang: pl
article: true
last_modified_at: 2026-12-03
title: "HP ENVY 6520e / 6500e – naprawa Wi-Fi, aktualizacja firmware przez USB i sterownik Windows 11"
description: "Moja HP ENVY 6520e nie wykrywała Wi-Fi. Drukowanie i skanowanie przywróciłem zmianą sterownika HP Smart Universal Printing (USB Group 3) i aktualizacją firmware przez USB."
permalink: /pl.html
---
# HP ENVY 6520e / 6500e – naprawa Wi-Fi, aktualizacja firmware przez USB i sterownik Windows 11

[English](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/en.html) · [Polski](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/pl.html) · [Italiano](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/it.html)
PRAKTYCZNA INSTRUKCJA  •  WINDOWS 11  •  6 KROKÓW

Moja drukarka nie widziała żadnych sieci, gubiła połączenie, a aplikacja HP nie potrafiła jej skonfigurować. Po dwóch dniach prób udało mi się uruchomić drukowanie i skanowanie bez zmiany ustawień routera ASUS.

W skrócie: kabel USB → sterownik HP → aktualizacja firmware → Wi-Fi → ręczne dodanie drukarki na pozostałych komputerach.

## 1. Rozpoznałem problem

Wydrukowałem raport testu Wi-Fi. Drukarka wykrywała 0 sieci, chociaż jej autotest Wi-Fi wskazywał powodzenie. Odłączenie zasilania na około minutę przywróciło połączenie tylko na chwilę. Reset ustawień i aplikacja HP nie pomogły.

![Błąd konfiguracji w aplikacji HP na telefonie.](images/figure-01.png)

*1. Błąd konfiguracji w aplikacji HP na telefonie.*

![Raport przed naprawą: 0 wykrytych sieci Wi-Fi.](images/figure-02.png)

*2. Raport przed naprawą: 0 wykrytych sieci Wi-Fi.*

Nie przesądzałem jeszcze, czy przyczyną był sprzęt, firmware czy współpraca z routerem.

KROK 2 / 6

## 2. Podłączyłem USB i pobrałem pliki

Potrzebowałem komputera z Windows 11 (x64), standardowego kabla USB A–B i dostępu do oficjalnej strony HP. W moim zestawie nie było kabla USB.

1.  Podłączyłem drukarkę do komputera i wydrukowałem stronę testową Windows. Druk działał przez USB001, ale aktualizator HP nie widział urządzenia.

2.  Na stronie HP wybrałem swój model oraz system Windows 11. Pobrałem pakiet EasyStart do użytku offline i aktualizator firmware.

[Oficjalna strona sterowników HP ENVY 6500e](https://support.hp.com/pl-pl/drivers/hp-envy-6500e-all-in-one-printer-series/2101795617)

![Katalog HP: pakiet offline oraz firmware (stan 2.12.2026).](images/figure-03.png)

*3. Katalog HP: pakiet offline oraz firmware (stan 2.12.2026).*

### Pliki, których użyłem

Sterownik offline: EasyStart 61.0.1959 (29.04.2024, 324,5 MB).

Firmware: 6.22.5.30 (20.11.2026, 114,6 MB). Plik: Envy_6500_6500e_DJPIA_6500_6.22.5.30.exe.

3.  Zamknąłem aktualizator, odłączyłem USB, zainstalowałem pakiet offline, podłączyłem kabel zgodnie z instrukcjami instalatora i zrestartowałem komputer.

Sama instalacja pakietu HP nie wystarczyła. Windows nadal używał Microsoft IPP Class Driver, a aktualizator nie wykrywał drukarki.

KROK 3 / 6  •  KLUCZOWY

## 3. Ręcznie zmieniłem sterownik

Nie musiałem usuwać drukarki ani używać PowerShella. Zmieniłem sterownik bezpośrednio we właściwościach drukarki.

1.  Ustawienia Windows → Bluetooth i urządzenia → Drukarki i skanery → HP ENVY 6500e series → Właściwości drukarki.

2.  W zakładce Zaawansowane rozwinąłem pole Sterownik i wybrałem HP Smart Universal Printing (USB Group 3). Kliknąłem Zastosuj i OK.

![Lista sterowników: wybrałem wariant HP dla USB, nie sterownik starej ENVY 6000.](images/figure-04.png)

*4. Lista sterowników: wybrałem wariant HP dla USB, nie sterownik starej ENVY 6000.*

3.  Wydrukowałem stronę testową. Potwierdziła nazwę sterownika HP, wersję 4.1.1.2878 oraz działanie na USB001.

![Fragment wydruku testowego po ręcznej zmianie sterownika.](images/figure-05.png)

*5. Fragment wydruku testowego po ręcznej zmianie sterownika.*

Jeżeli właściwego sterownika nie ma na liście, najpierw instaluję pakiet HP dla swojego modelu. Nie wybieram przypadkowego sterownika innej drukarki.

KROK 4 / 6

## 4. Zaktualizowałem firmware przez USB

1.  Zamknąłem aplikację HP i uruchomiłem pobrany aktualizator jako administrator. Po zmianie sterownika program wreszcie wykrył moją drukarkę na porcie USB001.

![Aktualizator rozpoznał właściwy model i odczytał starą wersję firmware.](images/figure-06.png)

*6. Aktualizator rozpoznał właściwy model i odczytał starą wersję firmware.*

2.  Zaznaczyłem tylko swoją drukarkę. Gdy pojawiło się uwierzytelnienie („Hasło niestandardowe”), wpisałem PIN z fizycznej etykiety drukarki. To nie jest hasło Wi-Fi ani do konta HP.

3.  Kliknąłem Uaktualnij. Nie odłączałem zasilania ani USB; nie zamykałem programu i nie pozwoliłem komputerowi zasnąć.

![Komunikat HP potwierdzający pomyślną aktualizację.](images/figure-07.png)

*7. Komunikat HP potwierdzający pomyślną aktualizację.*

4.  Po zakończeniu aktualizacji i restarcie drukarki zamknąłem narzędzie, odłączyłem USB i sprawdziłem nową wersję firmware.

Przed: 6.22.4.100-202512022241. Po: 6.22.5.30-202608211129. Wybieram aktualny pakiet dla swojego modelu z oficjalnej strony HP, nie z przypadkowego katalogu.

KROK 5 / 6

## 5. Sprawdziłem Wi-Fi po aktualizacji

Po restarcie drukarka odzyskała połączenie z zapamiętaną siecią 5 GHz-2. Nie zmieniałem ustawień ASUS-a ani nie przełączałem jej na 2,4 GHz.

![Raport po aktualizacji: nowy firmware, połączenie i 35 wykrytych sieci.](images/figure-08.png)

*8. Raport po aktualizacji: nowy firmware, połączenie i 35 wykrytych sieci.*

### Co potwierdziłem na wydrukach i w praktyce

- 35 wykrytych sieci zamiast 0; połączenie Wi-Fi i internet aktywne.

- Drukarka otrzymała adres IP z routera i pracowała na kanale 100 (5 GHz).

- Aplikacja HP zakończyła diagnostykę bez wykrycia problemów. Wydruk i skan z komputera działały bez kabla.

- Dodałem drukarkę w aplikacji HP na Samsungu i wydrukowałem raport.

![Aplikacja HP po naprawie: „Diagnoza zakończona. Nie znaleziono problemów”.](images/figure-09.png)

*9. Aplikacja HP po naprawie: „Diagnoza zakończona. Nie znaleziono problemów”.*

Uwaga: raport nadal zawierał zapis o nieudanym automatycznym wyszukiwaniu aktualizacji. Nie przeszkodziło to w drukowaniu; nie potwierdziłem jeszcze długoterminowej stabilności.

KROK 6 / 6  •  WAŻNE DLA KAŻDEGO KOMPUTERA

## 6. Dodałem drukarkę w pozostałych urządzeniach

Tu pojawiła się kolejna niespodzianka. Nawet gdy drukarka była już w sieci, na pozostałych komputerach aplikacja HP zgłaszała brak sterowników. Musiałem je dodawać ręcznie. Samo działanie drukarki na jednym komputerze nie instaluje sterowników na innych.

### Jak postępuję na każdym kolejnym komputerze

1.  Łączę komputer z tą samą siecią lokalną. Nie resetuję Wi-Fi drukarki i nie aktualizuję ponownie firmware.

2.  Pobieram i instaluję właściwe sterowniki HP, jeśli aplikacja zgłasza ich brak. Wybieram połączenie sieciowe, nie USB.

3.  W Windows 11 otwieram Ustawienia → Bluetooth i urządzenia → Drukarki i skanery → Dodaj urządzenie. Wybieram wykrytą HP ENVY 6500e.

4.  Jeśli nie pojawia się na liście, wybieram dodawanie ręczne i wskazuję aktualny adres IP drukarki z raportu sieciowego. W razie potrzeby wybieram zgodny sterownik sieciowy; wariant USB Group 3 był potrzebny w procedurze aktualizacji po kablu.

5.  Wykonuję wydruk testowy, a następnie sprawdzam skanowanie w aplikacji HP. Stary wpis USB mogę usunąć dopiero po potwierdzeniu działania wersji sieciowej.

![Windows 11: miejsce dodawania urządzenia. Zrzut z komputera użytego do naprawy, nie z kolejnego PC.](images/figure-10.png)

*10. Windows 11: miejsce dodawania urządzenia. Zrzut z komputera użytego do naprawy, nie z kolejnego PC.*

**Aktualizacja (2.12.2026, 21:39):** Zainstalowałem drukarkę na drugim komputerze i potwierdzam, że działa. To kolejny udany test instalacji; długoterminową stabilność połączenia nadal obserwuję.

### Mój wniosek

Aktualizacja firmware przywróciła funkcje sieciowe w moim egzemplarzu. Nie dowodzi to, że każdy przypadek ma tę samą przyczynę. Jeżeli po aktualizacji drukarka nadal traci połączenie, rozważyłbym reklamację zamiast dalszych resetów.

### Moja ocena podejścia HP

Na stronie HP nie znalazłem kompletnej instrukcji: od awarii Wi-Fi, przez przypisanie sterownika, aż po aktualizację i konfigurację sieciową. HP zaleca w razie problemów aktualizację przez USB, lecz w moim zestawie nie było kabla. Mam też zastrzeżenia do jakości fabrycznego firmware: dopiero aktualizacja przywróciła funkcje sieciowe. Oczekuję od producenta sprawnego oprogramowania, jasnej procedury awaryjnej i kabla do jej wykonania.

### Źródła i ograniczenia

[HP — aktualizacja firmware (w tym przez USB)](https://support.hp.com/ca-en/document/ish_1776648-1643972-16)

[Microsoft — dodawanie drukarki w Windows](https://support.microsoft.com/en-us/windows/hardware/printer/add-or-install-a-printer-in-windows)

[Microsoft — instalowanie sterowników drukarki](https://support.microsoft.com/en-us/windows/hardware/printer/download-and-install-the-latest-printer-drivers)

Zrzuty pochodzą z mojej diagnostyki z 1–2.12.2026; przycięto je i trwale zasłonięto dane identyfikujące. Kroki dodawania ręcznego na kolejnych PC opisują zalecaną procedurę; nie mam osobnych zrzutów z tych komputerów.
