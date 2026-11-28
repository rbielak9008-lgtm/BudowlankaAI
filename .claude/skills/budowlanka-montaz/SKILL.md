---
name: budowlanka-montaz
description: Montaż filmów, rolek i grafik do kanału "Budowlanka z AI" (YouTube, FB, IG) z nagrań ekranu Radka, także z osobno nagranym głosem dopasowanym zdanie po zdaniu do obrazu, z hookiem na start, sklejaniem kilku nagrań w jeden film, oprawą w HyperFrames i gotowymi opisami postów. Użyj, gdy Radek prosi o zmontowanie nagrania, dopasowanie lektora/głosu do ekranu, sklejenie kilku filmów, hook, intro/outro, rolkę, miniaturę, plansze albo opis do filmu.
---

# Budowlanka z AI – montaż i opisy

Ten skill opisuje styl kanału i sposób pracy. Techniczną stronę HyperFrames (składnia kompozycji, animacje, render) bierz ze skilla `hyperframes` z pluginu. Tutaj jest to, CO ma powstać i JAK ma wyglądać.

## O kanale i na czym zależy Radkowi
- Kanał uczy właścicieli małych firm budowlanych (wykończenia, stany surowe, elektryka), jak w praktyce używać AI: wyceny, kosztorysy, przetargi, maile, oferty.
- Widz to szef firmy albo majster, nie informatyk. Ma zobaczyć konkretny efekt i móc to sam przeklikać.
- Radek NIE jest ekspertem i tak się nie przedstawia. Pokazuje, jak sam to robi na swoich projektach. Przewodnia myśl: AI to narzędzie, które trzeba ciągle poprawiać i szlifować pod siebie. „Claude to pracownik, a skill to jego wdrożenie w Twoją firmę.”
- Hasło kanału: „Krok po kroku. Bez teorii. Sam przeklikasz.”
- Najważniejsze: **uczciwość nagrania.** Montaż ma skrócić czekanie i ułatwić śledzenie, a nie dopisywać AI rzeczy, których nie zrobiło.

## Zanim zaczniesz montować
1. Pliki są w `C:\Users\rbiel\Desktop\AI w Budowlance` (ten folder). Gotowe rzeczy zapisuj tutaj, obok oryginału.
2. **Zapytaj Radka o 3–4 zdania:** co robił na nagraniu, co AI faktycznie zrobiło, jaki jest najważniejszy moment. Bez tego nie pisz napisów. Jeśli jest nagrany głos, najpierw zrób transkrypcję (patrz „Głos nagrany osobno”) i dopytaj tylko o to, czego z niej nie widać. Ustal też kolejność plików, jeśli jest ich kilka.
3. Przejrzyj nagranie: klatki co 2–5 s (ffmpeg), wykryj fragmenty bez zmian (`freezedetect` / różnica klatek). Zrób plan cięć jako tabelę: od–do, co się dzieje, prędkość, napis.
4. Sprawdź prywatność: jeśli widać prawdziwe dane (foldery DINO, Voltise, maile, ceny, nazwiska klientów, historię czatów), zamaż je (blur/box) i powiedz o tym Radkowi.
5. Pokaż Radkowi plan cięć i treść napisów do akceptacji, zanim zaczniesz render.

## Praca w sesji w chmurze (claude.ai/code)
- W chmurze nie ma pulpitu Radka. Nagranie przychodzi jako link z Google Drive („każdy z linkiem”). Pobierz je curl-em do `/home/user/budowlanka/<nazwa>/`, np.:
  `curl -L -o nagranie.mp4 "https://drive.usercontent.google.com/download?id=<ID>&export=download&confirm=t"` (ID to część linku po `/d/`).
- Sprawdź, czy plik to faktycznie wideo (`ffprobe`), a nie strona HTML z błędem.
- Gotowe pliki (`_final.mp4`, rolka, miniatura, `opis_*.md`) oddaj przez SendUserFile i wgraj na Drive obok oryginału. Jeśli wgranie dużego wideo się nie uda, powiedz o tym wprost.
- Po montażu przypomnij Radkowi, żeby wyłączył udostępnianie linkiem.
- Kontener jest tymczasowy: niczego ważnego nie zostawiaj tylko w nim.

## Praca na VPS Hostinger (zapasowy komputer, gdy laptop jest zamknięty)
- Serwer 72.62.115.161, Ubuntu 24.04, **tylko 2 rdzenie / 7,8 GB RAM** – montaż ok. 8x wolniejszy niż na laptopie. Uprzedź Radka o czasie i, jeśli laptop jest dostępny, zaproponuj laptop.
- Claude działa na użytkowniku `ubuntu`, w `tmux` (sesja `claude-vps`), z Remote Control pod nazwą „VPS Hostinger”, folder `~/projekty`. Po restarcie serwera startuje sam: `crontab` użytkownika `ubuntu` (`@reboot`) → `~/bin/start-claude-vps.sh` (robi też `git pull` skilli), log w `~/start-claude-vps.log`.
- Skille: `~/projekty/BudowlankaAI` (klon z GitHuba, `main`), podlinkowane do `~/.claude/skills`. Przed pracą: `git -C ~/projekty/BudowlankaAI pull`.
- Narzędzia: ffmpeg 6.1 (`/usr/bin/ffmpeg`), Whisper w `~/venv-media/bin/python` (faster-whisper, `av<16`), Node 22 przez nvm (`. ~/.nvm/nvm.sh`), `hyperframes` globalnie, Chrome Headless Shell w `~/.cache/hyperframes`. Plugin HyperFrames zainstalowany.
- Na serwerze działają **DINOasystent (pm2), n8n i browserless (Docker), nginx.** Nie ruszaj ich. Wszystkie ciężkie zadania (ffmpeg, Whisper, render) uruchamiaj z `nice -n 19`, Whisper najwyżej model `small`/`medium` z `cpu_threads=1`, render HyperFrames z jednym workerem. Nie instaluj nic systemowo bez pytania; systemowy Node 20 zostaje (używają go aplikacje).
- Pliki robocze: `~/budowlanka/<nazwa>/`. Nagrania przychodzą linkiem z Google Drive (jak w sekcji o chmurze); gotowe pliki oddaj przez SendUserFile. Pulpitu laptopa ani zalogowanego Chrome tu nie ma.

## Podział pracy narzędzi
- **ffmpeg:** cięcie, przyspieszanie, skalowanie nagrania, dźwięk (głośność, odszumianie, muzyka), sklejanie końcowe.
- **HyperFrames:** cała oprawa: intro, outro, ramka z tłem, napisy w pasku, plakietki prędkości, strzałki/podświetlenia, plansze z liczbami, miniatury, rolki.
- **Whisper** (`faster-whisper`, model `large-v3` albo `medium`, `language="pl"`, `word_timestamps=True`): transkrypcja głosu ze znacznikami czasu każdego słowa. Wynik zapisz jako `glos_transkrypcja.json` + czytelny `glos_transkrypcja.txt`.
- **Tekst z ekranu (OCR, np. `tesseract -l pol` albo odczyt klatek wzrokiem):** do rozpoznania, co jest na ekranie w danej chwili (polecenie, odpowiedź AI, tabela, kwota).
- Kolejność: 1) ffmpeg tnie i przyspiesza → `cut.mp4`, 2) HyperFrames składa kompozycję z `cut.mp4` jako warstwą wideo + oprawa, 3) ffmpeg finalnie dźwięk i loudness.
- Z osobnym głosem kolejność jest inna: 1) transkrypcja i mapa zdarzeń ekranu, 2) plan synchronizacji do akceptacji, 3) ffmpeg buduje obraz pod oś czasu głosu → `cut.mp4`, 4) HyperFrames, 5) dźwięk.
- Na komputerze Radka (zainstalowane 2026-11-28): ffmpeg 9.1 przez winget (w nowym terminalu jest w PATH; w starej powłoce odśwież PATH z rejestru), Python 3.12 w `%LOCALAPPDATA%\Programs\Python\Python312\python.exe` (polecenie `python` w PATH to atrapa ze Sklepu – używaj pełnej ścieżki), `faster-whisper` 1.2.1 z `av<16` (nowsze PyAV wywala błąd `metadata_errors`). Przy wypisywaniu tekstu ustaw `PYTHONIOENCODING=utf-8`, najlepiej zapisuj transkrypcję do pliku UTF-8. Model Whispera pobiera się przy pierwszym użyciu (small ok. 0,5 GB, medium ok. 1,5 GB, large-v3 ok. 3 GB); na CPU używaj `compute_type="int8"`.
- HyperFrames: plugin `hyperframes@hyperframes` (0.9.105) zainstalowany 2026-11-28, CLI przez `npx hyperframes` (renderuje przez systemowego Chrome). `hyperframes doctor` zgłasza brak whisper-cpp, Kokoro, MusicGen i Dockera – to opcjonalne: transkrypcję robimy przez faster-whisper (wyżej), głosu nie syntezujemy (głos to Radek), Docker niepotrzebny do lokalnego renderu. MusicGen (`pip install transformers torch soundfile numpy`) tylko jeśli Radek zechce generowaną muzykę w tle – zapytaj.
- Brak ffmpeg na innym komputerze: `winget install Gyan.FFmpeg`. Brak Whispera: `pip install faster-whisper "av<16"`. Zapytaj przed instalacją.

## Styl wizualny (stały, nie zmieniaj bez pytania)
- **Kolory:** granat tła `#162134`, żółty `#F5C518` (słowo „AI”, plakietki, akcenty), pomarańcz `#C8763A` (pigułki „KROK 1”, linie), biały `#FFFFFF` tekst, szary `#9AA4B5` tekst pomocniczy.
- **Font:** Inter (700/800 nagłówki, 500 napisy). Logo tekstowe: „Budowlanka z **AI**” z „AI” na żółto.
- **Układ filmu YT/FB (1920×1080, 30 fps):** granatowe tło z delikatną siatką (linie ~4% bieli co 60 px). Nagranie ekranu w CAŁOŚCI, bez przycinania i bez zoomu, przeskalowane do 1680×945, wyśrodkowane w poziomie (x=120), u góry (y≈24), zaokrąglone rogi 12 px, lekki cień. Pod nagraniem pasek na napisy (ok. 110 px).
- **Napisy:** tylko w pasku pod nagraniem, nigdy na treści ekranu. Biały tekst 34–40 px, max 1 linia (wyjątkowo 2), opcjonalnie pomarańczowa pigułka „KROK 2” po lewej. Fade in/out 0,3 s. Na ekranie min. 2,5 s.
- **Plakietka prędkości:** żółty prostokąt z zaokrągleniem, czarny tekst „x8” / „x20”, prawy górny róg nagrania, przez cały przyspieszony fragment.
- **Podświetlenia:** żółta ramka albo strzałka na kluczowy wynik (np. kwota, tabela). Maks. 1 naraz, 2–3 s.
- **Ruch:** spokojny. Wejścia elementów: fade + lekki przesuw 20–30 px, 0,4–0,6 s, easing `power2.out`. NIE animuj skali całego kadru ani tła (wcześniej drgało). Bez efektów „TikTok”, bez glitchy, bez emoji.

## Tempo i cięcia
- Czekanie na odpowiedź AI / ładowanie: x8–x20 z plakietką. Jeśli czekanie > 60 s, można wyciąć całkiem z krótkim napisem „(czekanie ~2 min)”.
- Wpisywanie poleceń: ok. x2, ale tak, żeby dało się przeczytać polecenie (albo zatrzymaj 1,5 s na gotowym poleceniu).
- Wyniki AI: 1x, zatrzymaj się na nich, jeśli trzeba, dodaj krótką stop-klatkę (1–2 s).
- Pomyłki Radka zostawiaj, jeśli pokazują poprawianie skilla („z tym nie wyszło, więc poprawiam”). To element kanału.

## Głos nagrany osobno – synchronizacja z ekranem
Cel: film jest jednością. Kiedy Radek mówi „wklejam przedmiar”, na ekranie w tej samej chwili widać wklejanie. Kiedy mówi „ta kwota”, na kwocie pojawia się ramka.

**Zasada nadrzędna: obraz pod głos, nie głos pod obraz.** Głos wyznacza oś czasu filmu. Nie przyspieszaj, nie zwalniaj i nie tnij głosu w środku zdania. Wolno tylko skrócić przerwy między zdaniami (do ok. 0,3–0,5 s), wyciąć „yyy”, oddechy, powtórzone zdania (zostaw lepszą, zwykle ostatnią wersję) i fragmenty, które Radek każe wyciąć.

**Krok 1 – transkrypcja głosu.** Whisper ze znacznikami słów. Podziel na zdania/kroki (jedno zdanie ≈ jeden krok na ekranie). Oznacz zdania z wynikiem („wyszło 48 tysięcy”, „mamy tabelę”) – tam będą stop-klatki i podświetlenia.

**Krok 2 – mapa zdarzeń ekranu.** Klatki co 1–2 s + wykrywanie zmian (`freezedetect`, różnica klatek, `select='gt(scene,0.02)'`). Dla każdego zdarzenia zapisz: czas, co widać (wpisywanie polecenia, wysłanie, czekanie na AI, odpowiedź, otwarcie pliku, tabela/kwota). Pomóż sobie OCR, żeby dopasować słowa z głosu do tekstu na ekranie (nazwa pliku, polecenie, liczba).

**Krok 3 – parowanie.** Każde zdanie głosu przypisz do fragmentu ekranu, o którym mówi. Zrób tabelę do akceptacji Radka:

| # | Głos (od–do, treść) | Ekran (od–do, co widać) | Co robię z obrazem |
|---|---|---|---|
| 1 | 0:00–0:06 „Wklejam przedmiar…” | 0:31–0:35 wklejanie | zwolnienie 0,8x lub stop-klatka na końcu |
| 2 | 0:06–0:09 „AI teraz liczy…” | 0:35–2:05 czekanie | przyspieszenie x30, plakietka |
| 3 | 0:09–0:14 „Wyszło 48 tys.” | 2:05–2:07 tabela | stop-klatka + żółta ramka na kwocie od słowa „48” |

Jeśli zdania nie da się jednoznacznie przypisać, nie zgaduj – zaznacz w tabeli „?” i zapytaj Radka.

**Krok 4 – dopasowanie długości obrazu do zdania.** Dla każdej pary: `prędkość = długość fragmentu ekranu / długość zdania`.
- Ekran dłuższy niż głos (czekanie, ładowanie): przyspiesz (`setpts`), plakietka „xN” gdy N ≥ 4; przy N > 40 wytnij środek i daj napis „(czekanie ~2 min)”.
- Ekran krótszy niż głos: najpierw stop-klatka na ostatniej czytelnej klatce (`tpad=stop_mode=clone`), wyjątkowo lekkie zwolnienie do 0,7x. Nie zapętlaj ruchu.
- Wpisywanie polecenia: tak, żeby dało się przeczytać; jeśli Radek czyta polecenie na głos, gotowe polecenie ma być widoczne, zanim skończy je czytać.
- Akcja na ekranie ma się zaczynać na słowie, które ją opisuje, albo 0,2–0,5 s przed nim (nigdy wyraźnie po).
- Fragmenty ekranu bez komentarza: wytnij albo krótko przyspiesz między zdaniami, chyba że pokazują coś ważnego.
Każdy fragment renderuj osobno (`seg_01.mp4`…), potem `concat` → `cut.mp4`, którego długość = długość oczyszczonego głosu. Sprawdź to `ffprobe` (różnica < 0,1 s).

**Krok 5 – oprawa według słów.** Napisy, pigułki „KROK N”, strzałki i ramki ustawiaj na znacznikach słów z transkrypcji (ramka na kwocie pojawia się na słowie z kwotą). Napisy w pasku mogą być skrótem tego, co mówi Radek – nie muszą być dosłowne, ale nie mogą mu przeczyć.

**Krok 6 – kontrola.** Zrób podgląd 3–4 kluczowych momentów (klatka + przytoczone zdanie) i pokaż Radkowi przed pełnym renderem. Sprawdź na całym filmie, czy nigdzie głos nie wyprzedza obrazu o więcej niż ~0,5 s.

**Wskazówki do nagrywania (podsuń Radkowi, jeśli pyta albo jeśli synchronizacja była trudna):**
- Najpewniej: najpierw nagranie ekranu bez gadania, potem puszcza je sobie i komentuje na bieżąco – głos już prawie pasuje.
- Mówić tym, co robi („klikam Wyślij”, „otwieram przedmiar”), a nie „no i tutaj to robimy”.
- Przy wynikach nazywać, co widać („wyszło 48 tysięcy”).
- Pomyłkę po prostu powtórzyć – gorszą wersję wytniesz.

## Kilka nagrań w jeden film
- Radek może przysłać kilka plików ekranu i kilka plików głosu. Ponumeruj je (`ekran_01`, `glos_01`…), ustal z nim kolejność i które głosy należą do których ekranów.
- Różne rozdzielczości/fps wyrównaj na starcie do 1920×1080, 30 fps (z zachowaniem proporcji, bez przycinania), inaczej `concat` się rozjedzie.
- Każdą część synchronizuj osobno, potem sklej. Między częściami krótkie przejście: plansza „KROK 2: …” (1,5–2 s) albo zwykłe cięcie z whooshem – bez efektownych przejść.
- Rozdziały w opisie YouTube licz z gotowej osi czasu po sklejeniu.

## Hook na początek (pierwsze 5–8 s)
- Film zaczyna się od efektu, nie od logo. Kolejność: **hook → intro (3–4 s) → treść → outro.**
- Hook = najmocniejszy prawdziwy moment z tego nagrania: gotowa kwota, tabela, wygenerowany plik, porównanie „przed i po”. 3–5 s obrazu z ramką na wyniku + jedno zdanie.
- Zdanie hooka: najlepiej wycięte z głosu Radka (np. „AI policzyło to w 2 minuty, sprawdziłem każdą pozycję”). Jeśli takiego zdania nie ma, daj je jako duży napis i zaproponuj Radkowi, żeby nagrał jedno zdanie do hooka. Nie wymyślaj liczb ani obietnic, których nie ma w nagraniu.
- Na końcu hooka napis/obietnica w stylu „Pokażę, jak to zrobiłem – krok po kroku” i przejście do intro.
- Zaproponuj Radkowi 2 warianty hooka (moment + zdanie) w planie cięć do wyboru.

## Intro i outro
- **Intro (3–4 s):** granatowe tło z siatką, logo „Budowlanka z AI” wjeżdża fade+przesuw, pod nim tytuł odcinka (krótko, np. „Agent do wycen – odc. 1”). Pomarańczowa linia pod tytułem rysuje się od lewej. Whoosh przy wejściu.
- **Outro (ok. 5 s):** „Krok po kroku. Bez teorii. Sam przeklikasz.” + wezwanie, np. „Napisz AGENT w komentarzu – podeślę instrukcję” + „Następny odcinek: …” (jeśli Radek poda).
- Szablony intro/outro zapisz raz w `oprawa/` i używaj ponownie, zmieniając tylko teksty.

## Dźwięk
- Z głosem: głos ok. -14 LUFS (`loudnorm=I=-14:TP=-1.5:LRA=11`), lekkie odszumianie (`afftdn`), high-pass 80 Hz. Muzyka w tle tylko pod intro/outro albo bardzo cicho (-30 dB pod głosem).
- Bez głosu: spokojna muzyka lo-fi w tle przez cały film (bez praw autorskich: własna/generowana albo z darmowej biblioteki z licencją), whoosh przy przejściach i przyspieszeniach. Całość -14 LUFS.

## Rolki (IG/TikTok/FB Reels)
- 1080×1920, 30–60 s, najmocniejszy moment odcinka (efekt „przed i po”, konkretna liczba).
- Kadruj kolumnę czatu do pionu (tu wyjątkowo wolno przyciąć, ale tylko do obszaru czatu, czytelnie).
- Na górze hak w 1 zdaniu (np. „AI policzyło gładzie na 300 m². Ile się pomyliło?”), duże napisy na środku dolnej części, styl i kolory jak wyżej.
- Ostatnie 2 s: „Cały odcinek na YouTube – Budowlanka z AI”.

## Miniatura YouTube (1280×720)
- Granatowe tło, po lewej duży tekst 3–5 słów (biały + jedno słowo na żółto), po prawej wycinek ekranu z wynikiem (kwota/tabela) albo zdjęcie Radka, jeśli poda.
- Bez clickbaitu, bez czerwonych strzałek i zaskoczonych twarzy. Konkret: „Wycena w 2 minuty”, „AI liczy koszty firmy”.

## Opisy do wrzucenia (zawsze przygotuj razem z filmem)
Zapisz plik `opis_<nazwa>.md` obok filmu z sekcjami:
1. **YouTube – tytuł:** konkret + efekt, do ~60 znaków, np. „AI policzyło wycenę malowania lepiej niż ja? Test przed i po”.
2. **YouTube – opis:** 2–3 zdania, co pokazuje odcinek; rozdziały z czasem (00:00 Wstęp, …) wyliczone z planu cięć; co można pobrać i jak („Napisz AGENT w komentarzu”); 3–5 hasztagów (#AI #budowlanka #wycena).
3. **Facebook – post:** pierwsze 2 linijki mają zatrzymać (problem albo liczba), potem 3–5 krótkich zdań, co widać na filmie, na końcu wezwanie. Linki tylko w pierwszym komentarzu (podaj tekst komentarza osobno).
4. **Instagram – opis rolki:** 2–4 zdania + wezwanie + 5–8 hasztagów.

**Styl tekstów:** jak normalny gość z branży, który zna swoją wartość i po prostu przekazuje wiedzę. Krótkie zdania, konkret, liczby. Bez list z „✅”, bez haseł reklamowych („zrewolucjonizuj swoją firmę”), bez lania wody, bez stylu „typowego AI”. Pisz w pierwszej osobie Radka („pokazuję, jak u mnie to działa”, „tu musiałem poprawić”). Tylko to, co faktycznie widać na nagraniu.

## Dane w filmach
- Pokazywana firma to fikcyjny NOWBUD (Marek Nowak, Kolbuszowa). Nigdy prawdziwe ceny, stawki, faktury i dostawcy Voltise ani pliki z Dino.

## Przed oddaniem (checklista)
- [ ] Arkusz klatek (contact sheet, np. 1 klatka co 5 s) pokazany Radkowi i zaakceptowany.
- [ ] Napisy zgadzają się z tym, co widać, i z opisem Radka.
- [ ] (Z głosem) Tabela synchronizacji zaakceptowana; akcje na ekranie zaczynają się na słowach, które je opisują; głos nie jest przyspieszony ani ucięty w połowie zdania; długość obrazu = długość głosu.
- [ ] Hook pokazuje prawdziwy wynik z tego nagrania, intro po hooku.
- [ ] Nic prywatnego nie jest widoczne.
- [ ] Ekran nie jest przycięty, nic nie drga, napisy nie zasłaniają treści.
- [ ] Dźwięk ok. -14 LUFS, bez przesterów.
- [ ] Pliki: `<nazwa>_final.mp4` (1080p, H.264, AAC), ewentualnie `<nazwa>_rolka.mp4`, `<nazwa>_miniatura.png`, `opis_<nazwa>.md` – wszystko w tym samym folderze co oryginał.
- [ ] Na koniec krótko: co zrobiłeś, ile trwa film, co warto poprawić w nagrywaniu następnym razem.
