# zStreamLink

zStreamLink to wtyczka (plugin) oparta na Union SDK do gier Gothic 1 oraz Gothic 2: Noc Kruka. Pozwala ona widzom Twojej transmisji (np. na YouTube lub Twitchu) na bezpośrednią interakcję z Twoją grą w czasie rzeczywistym. Za pomocą specjalnych komend widzowie mogą Ci pomagać, rzucać Ci kłody pod nogi lub wywoływać zabawne efekty wizualne.

Jak to działa?
Wtyczka tworzy w tle lokalny serwer HTTP (domyślnie na porcie 8080), który nasłuchuje komend. Aby połączyć wtyczkę z czatem, należy użyć zewnętrznego bota (np. Streamlabs Chatbot, Mix It Up lub własnych skryptów), który będzie wysyłał żądania POST z komendami pod adres
[http://127.0.0.1:8080](http://127.0.0.1:8080)
.
Konfiguracja (Plik Gothic.ini)
Po pierwszym uruchomieniu gry z zainstalowaną wtyczką, w Twoim pliku Gothic.ini (w folderze System gry) pojawi się nowa sekcja [ZSTREAMLINK]. Możesz dostosować jej parametry do własnych potrzeb:

Language (PL lub EN) – Język komunikatów wyświetlanych na ekranie gry. Domyślnie dopasowuje się do języka zainstalowanej gry.

HttpPort (Domyślnie: 8080) – Port, na którym nasłuchuje wtyczka. Jeśli używasz tego portu do innej aplikacji, możesz go tutaj zmienić.

MessageDurationFrames (Domyślnie: 300) – Czas (w klatkach), przez jaki komunikaty o użytych komendach utrzymują się na ekranie.

AllyLifetimeSeconds (Domyślnie: 60) – Czas życia przyzwanego sojusznika (w sekundach), po którym automatycznie ginie.

Lista dostępnych komend (Dla Widzów)
Widzowie mają do dyspozycji szeroki wachlarz akcji. Wymagają one jedynie przesłania odpowiedniego słowa kluczowego do wtyczki (oraz opcjonalnego parametru, jak nick czy ilość).

🟢 Wsparcie i Pomoc
heal – Natychmiastowo leczy Bezimiennego.

gold <ilość> – Dodaje do ekwipunku określoną ilość waluty (Złoto w G2, Bryłki Rudy w G1).

ally <nick> – Przyzywa przyjaznego szkieleta, który będzie podążał za graczem i atakował jego wrogów przez określony w ustawieniach czas. Szkielet otrzymuje nick widza.

🔴 Utrudnienia i Trollowanie
damage – Odbiera graczowi 50% jego maksymalnego zdrowia.

disarm – Zmusza gracza do schowania broni.

freeze – Zamraża gracza w bryle lodu (działa jak zaklęcie Bryła Lodu).

strip – Automatycznie zdejmuje pancerz, który gracz ma na sobie.

random – Generuje w pobliżu gracza wrogo nastawionego, losowego potwora (od ścierwojada po trolla czy demona).

mud – Przyzywa Wrzoda, który atakuje gracza.

clone <nick> – Tworzy Klona gracza. Klon kopiuje obecne statystyki (HP, siłę, zręczność, skille), zakłada ten sam pancerz i broń, a następnie rzuca się na gracza.

🟡 Efekty Specjalne i Manipulacja Grą
teleport – Teleportuje gracza do całkowicie losowego punktu na mapie.

transform – Przemienia gracza w losową bestię na 20 sekund. W tym czasie sterujesz potworem. Jeśli potwór zginie, gracz bezpiecznie wraca do ludzkiej formy.

buff – Na stałe dodaje lub odejmuje losową wartość (od -15 do +15) do jednego z atrybutów: Max HP, Max Mana, Siła lub Zręczność.

drunk <sekundy> – Włącza efekt "pijanej", falującej kamery.

fat – Znacznie pogrubia model Bezimiennego na 30 sekund.

speed <procent> – Zmienia globalne tempo gry na 15 sekund. Pozwala wywołać efekt Slow-Motion lub przyspieszyć grę (od 20% do 300%).

meatbugs – Zrzuca z nieba deszcz 15 chrząszczy tuż nad głową gracza.

day – Zmienia porę dnia na południe (12:00).

night – Zmienia porę dnia na północ (00:00).

rain – Wywołuje deszcz.

Komunikacja HTML / Web
Dla osób zaawansowanych, wtyczka udostępnia również endpoint GET /commands. Odpytanie tego adresu zwraca pełną listę komend w formacie JSON wraz ze zlokalizowanymi nazwami, stylami wizualnymi i polami na parametry (przydatne, jeśli chcesz stworzyć własny interfejs graficzny w przeglądarce do zarządzania grą).

W ramach przykładu udostępniam gotowy interfejs graficzny do uruchomienia w przeglądarce, oraz skrypt do Streamlabs Chatbot w Pythonie do korzystania z pluginu. UWAGA! Skrypt chatbota do działania wymaga Pythona w wersji 2.7 (do pobrania z internetu). Zarówno skrypt, jak i panel HTML łączą się z pluginem i same pobierają aktualną listę komend. Skrypt chatbota ma swoje ustawienia w których można między innymi zmienić ilość punktów wymaganych do wpisania komendy.

Link do panelu przeglądarkowego -
Link do skryptu Streamlabs Chatbot -

Miłej zabawy.
