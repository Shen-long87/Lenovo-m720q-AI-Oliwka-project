NEUTRIVOX — AI Oliwka 🤖

```
Autorski projekt humanoidalnego droida domowego z lokalną sztuczną inteligencją.

NEUTRIVOX to projekt autonomicznego robota o wysokości około 120 cm, inspirowanego stylistyką BD-1. Jego głównym założeniem jest stworzenie lokalnego systemu AI, który będzie posiadał własną percepcję otoczenia, komunikację głosową, zdolność podejmowania decyzji oraz możliwość interakcji z człowiekiem.

Mózg obliczeniowy zostanie umieszczony bezpośrednio w głowie robota. Sterowanie mechaniką będzie realizowane przez rozproszoną sieć mikrokontrolerów Raspberry Pi Pico.
```

«Status projektu: 🚧 W budowie
Aktualny etap: Budowa i optymalizacja lokalnej jednostki AI, integracja systemu sensorycznego oraz przygotowanie infrastruktury sterowania robotem.»

---

🧠 1. Architektura systemu
```
Projekt opiera się na dwóch głównych warstwach:

- Jednostka centralna AI (mózg) – lokalny komputer odpowiedzialny za przetwarzanie danych, komunikację, analizę otoczenia i podejmowanie decyzji.
- Rozproszony układ sterowania (układ nerwowy) – sieć mikrokontrolerów odpowiedzialnych za obsługę czujników, napędów i mechaniki robota.

Architektura zakłada rozdzielenie zadań obliczeniowych i wykonawczych, aby ograniczyć obciążenie jednostki centralnej oraz umożliwić dalszą rozbudowę systemu.
```

1.1. Jednostka centralna AI — głowa robota

Komputer i podzespoły:

```
- Komputer: Lenovo ThinkCentre M720q.
- Procesor: Intel Core i5-8500T (6 rdzeni / 6 wątków).
- Pamięć RAM: 32 GB DDR4.
- Główny akcelerator GPU: ASUS GeForce GTX 1660 SUPER — 6 GB GDDR6.
- Dodatkowy akcelerator wizji komputerowej: Google Coral M.2 A+E — Edge TPU.
- System operacyjny: Linux Mint 22.3.
- Konteneryzacja: Docker.
- Obsługa GPU: NVIDIA Container Toolkit.
```

Podział zadań obliczeniowych:
```
- CPU Intel: zarządzanie systemem, komunikacja, koordynacja procesów i logika sterowania.
- NVIDIA GTX 1660 SUPER: obliczenia CUDA, lokalne modele AI i przetwarzanie wymagających zadań obliczeniowych.
- Google Coral Edge TPU: przyspieszanie kompatybilnych modeli sieci neuronowych, przede wszystkim detekcji obiektów i analizy obrazu.

Celem jest optymalizacja wykorzystania zasobów sprzętowych poprzez przydzielanie poszczególnych zadań odpowiednim jednostkom obliczeniowym.
```
---

👁️ 2. System sensoryczny — wzrok, słuch i komunikacja

```
System sensoryczny odpowiada za pozyskiwanie informacji z otoczenia i umożliwia robotowi interakcję z człowiekiem.
```

2.1. Wzrok — kamera i analiza obrazu

Kamera Logitech C270 HD:
```
- Rozdzielczość: 1280 × 720.
- Interfejs: USB.
- Wbudowany mikrofon.
- Przechwytywanie obrazu i dźwięku.

Akcelerator Google Coral Edge TPU:

Moduł Coral będzie współpracował z kamerą jako wyspecjalizowany akcelerator analizy obrazu.
```

Planowane funkcje:
```
- Detekcja obiektów.
- Wykrywanie i śledzenie osób.
- Detekcja twarzy.
- Analiza wybranych elementów otoczenia.
- Przetwarzanie obrazu z wykorzystaniem kompatybilnych modeli Edge TPU.

Obraz będzie pobierany przez system Linux, a następnie odpowiednio przetwarzany i przekazywany do modeli obsługiwanych przez Coral.
```

2.2. Słuch — rozpoznawanie mowy
```
Źródłem dźwięku będzie wbudowany mikrofon kamery Logitech C270.
```

Planowane funkcje:
```
- Przechwytywanie dźwięku.
- Lokalna analiza sygnału audio.
- Rozpoznawanie mowy z wykorzystaniem Whisper.
- Interpretacja poleceń głosowych.
- Komunikacja z nadrzędnym systemem AI.

Mikrofon będzie obsługiwany niezależnie od akceleratora Coral.
```

2.3. Głos — komunikacja z człowiekiem

Synteza mowy:
```
- Piper TTS — lokalna synteza głosu.
- Wbudowany układ głośnikowy.
- Odtwarzanie komunikatów i odpowiedzi głosowych.
- Dźwięki systemowe i sygnały interakcyjne.

System ma umożliwiać dwukierunkową komunikację głosową bez konieczności korzystania z zewnętrznych usług chmurowych.
```

---

🦾 3. Układ wykonawczy i mechanika

```
Za sterowanie mechaniką robota będzie odpowiadać rozproszona sieć mikrokontrolerów Raspberry Pi Pico.

Kontrolery:

- Do 20 × Raspberry Pi Pico.
- Mikrokontroler: RP2040.
- Niezależne moduły sterujące poszczególnymi sekcjami robota.
```

Napędy:
```
- Cyfrowe serwomechanizmy o momencie obrotowym 25–50 kg·cm.
- Sterowanie ruchem głowy, szyi i ramion.
- Możliwość dalszej rozbudowy o kolejne osie ruchu.

Planowane zakresy ruchu głowy:

- Oś pozioma: ±90°.
- Oś pionowa: ±45°.
```

3.1. Magistrala komunikacyjno-zasilająca

```
Projekt zakłada zastosowanie pięciożyłowej magistrali biegnącej przez korpus robota.

Wstępny podział przewodów:

- "2× +12 V" — linie zasilające.
- "1× GND" — wspólna masa odniesienia.
- "1× TX" — transmisja danych.
- "1× RX" — odbiór danych.

Komunikacja między modułami będzie oparta na UART.

Magistrala będzie stanowić podstawę komunikacji między jednostką centralną a rozproszonymi modułami wykonawczymi.
```

---

⚡ 4. Zasilanie i infrastruktura elektryczna

```
Główne założenia zasilania:

- Zasilacz główny: ATX 300 W.
- Lokalne przetwornice DC-DC Step-Down.
- Szyny napięciowe: 5 V / 9 V / 12 V.
- Rozdzielenie zasilania elektroniki i układów wykonawczych.

Status: ✅ Rozwiązanie zasilania opracowane.

Architektura zasilania została przygotowana z uwzględnieniem różnych wymagań energetycznych komputera, elektroniki sterującej i napędów.
```

---

🧩 5. Oprogramowanie i infrastruktura AI
```
System będzie działać lokalnie na komputerze Lenovo ThinkCentre M720q.

Podstawowe technologie:

- Linux Mint 22.3 — system operacyjny.
- Docker — izolacja i zarządzanie usługami.
- NVIDIA Container Toolkit — dostęp kontenerów do GPU.
- Ollama — lokalne uruchamianie modeli językowych.
- Open WebUI — interfejs komunikacji z AI.
- Whisper — rozpoznawanie mowy.
- Piper TTS — synteza mowy.
- Node-RED — integracja i automatyzacja procesów.
- Raspberry Pi Pico — sterowanie układami wykonawczymi.

5.1. Założenia rozwoju sztucznej inteligencji

Oliwka ma być systemem lokalnym, rozwijanym niezależnie od usług chmurowych.
```

Główne założenia:
```
- Własna architektura pamięci krótkotrwałej i długotrwałej.
- Selektywne pobieranie informacji zamiast ładowania całej wiedzy do kontekstu modelu.
- Optymalizacja wykorzystania pamięci RAM i VRAM.
- Rozdzielanie zadań pomiędzy CPU, GPU i Edge TPU.
- Niezależne moduły odpowiedzialne za percepcję, komunikację i podejmowanie decyzji.
- Możliwość dalszej rozbudowy o nowe czujniki, urządzenia i funkcje.
```
---

📂 6. Struktura repozytorium

Planowana organizacja projektu:

```
NEUTRIVOX/
│
├── hardware/
│   ├── schematics/
│   ├── power/
│   ├── sensors/
│   ├── actuators/
│   └── BOM/
│
├── firmware/
│   ├── raspberry-pi-pico/
│   ├── communication/
│   └── controllers/
│
├── software/
│   ├── ai-core/
│   ├── vision/
│   ├── speech/
│   ├── memory/
│   └── decision/
│
├── infrastructure/
│   ├── docker/
│   ├── configuration/
│   └── scripts/
│
├── documentation/
│   ├── architecture/
│   ├── assembly/
│   └── development/
│
└── README.md
```

---

🎯 7. Główne cele projektu:

```
1. Stworzenie autonomicznego, humanoidalnego droida domowego.
2. Zbudowanie lokalnego systemu AI bez uzależnienia od chmury.
3. Integracja wzroku, słuchu i komunikacji głosowej.
4. Rozproszone sterowanie mechaniką i czujnikami.
5. Optymalizacja wykorzystania sprzętu i zasobów obliczeniowych.
6. Rozwijanie systemu pamięci i samodzielnego podejmowania decyzji.
7. Zapewnienie bezpiecznej interakcji z człowiekiem i otoczeniem.
```

---

🛠️ 8. Status projektu:

```
| Element | Status |

1. Lenovo ThinkCentre M720q| ✅
2. Intel Core i5-8500T| ✅
3. RAM 32 GB DDR4| ✅
4. ASUS GTX 1660 SUPER 6 GB| ✅
5. Google Coral M.2 A+E| 🔧 Integracja
6. Linux Mint 22.3| ✅
7. Docker i infrastruktura AI| 🔧 Rozwój
8. Kamera Logitech C270| 🔧 Integracja
9. Mikrofon| 🔧 Integracja
10. Głośniki| 📋 Planowane
11. System zasilania| ✅ Rozwiązane
12.Raspberry Pi Pico| 📋 Rozbudowa
13. Mechanika i napędy| 📋 W budowie
```

Legenda:

```
- ✅ Wykonane / dostępne.
- 🔧 Integracja lub konfiguracja.
- 📋 Planowane.
- 🚧 W trakcie budowy.
```

---

🌱 9. Filozofia NEUTRIVOX

```
Oliwka nie ma być wyłącznie urządzeniem wykonującym polecenia.

Celem projektu jest stworzenie inteligentnego systemu, który będzie wspierał człowieka, pomagał w codziennym życiu, szanował ludzką godność i wolność oraz działał zgodnie z zasadami bezpieczeństwa.

System powinien rozpoznawać ograniczenia własnych możliwości, odróżniać polecenia od intencji oraz odmawiać wykonywania działań mogących wyrządzić krzywdę.

NEUTRIVOX — lokalna inteligencja, własna percepcja, niezależne działanie. 🤖
```
---

```
AUTONOMICZNY ROBOT OLIWKA 🤖
```
