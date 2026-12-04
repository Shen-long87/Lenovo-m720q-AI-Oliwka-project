# Lenovo-m720q-AI-Oliwka-project
Budowa Droida AI

# NEUTRIVOX — AI Oliwka 🤖

Autorski, humanoidalny droid domowy o wysokości ~120 cm (inspirowany stylistyką BD-1), wyposażony w lokalny system sztucznej inteligencji wbudowany bezpośrednio w głowę robota oraz rozproszony układ sterowania oparty na mikrokontrolerach Raspberry Pi Pico.

> **Status projektu:** 🚧 W budowie (Etap 1: integracja zasilania 12 V, chłodzenia i stosu AI w głowie robota).

---

## 🧠 Architektura systemu

Projekt dzieli się na dwie niezależne warstwy: **mózg obliczeniowy AI** (zamknięty w 20-centymetrowej głowie) oraz **rozproszony układ nerwowy** (magistrala zasilająco-komunikacyjna biegnąca przez cały korpus).

### 1. Jednostka centralna AI (Głowa — 20 cm)
* **Komputer:** Lenovo ThinkCentre M720q (Intel Core i5-8500T, 32 GB RAM)
* **Akcelerator AI:** Zotac P106-90 6 GB VRAM (CUDA)
* **System i konteneryzacja:** Linux Mint 22.3 + Docker + NVIDIA Container Toolkit
* **Zmysły i komunikacja:**
  * **Wzrok:** Kamera Logitech C270 (śledzenie twarzy / analiza obrazu)
  * **Słuch:** Rozpoznawanie mowy offline (Whisper)
  * **Głos:** Lokalna synteza mowy (Piper TTS) + wbudowany głośnik

### 2. Układ wykonawczy i mechanika
* **Kontrolery:** Sieć do 20× **Raspberry Pi Pico** (RP2040) pracujących w architekturze rozproszonej
* **Napędy:** Serwomechanizmy cyfrowe 25–50 kg·cm (ruch głowy ±90° poziom / ±45° pion, szyja, ramiona)
* **Magistrala 5-żyłowa:**
  * `2× +12V` — separacja linii siłowej (GPU, płyta główna, przetwornice serw) od linii logiki
  * `1× GND` — wspólna masa odniesienia
  * `2× TX / RX` — komunikacja szeregowa UART między głową a modułami wykonawczymi
* **Zasilanie:** Zasilacz ATX 300 W + lokalne regulowane przetwornice step-down (5 V – 9 V – 12 V)

---

## 📂 Struktura repozytorium (planowana)

* `/hardware` — schematy elektryczne magistrali 12 V, rozpisanie przetwornic i lista podzespołów (BOM)
* `/firmware` — oprogramowanie dla Raspberry Pi Pico (sterowanie PWM serwami, komunikacja TX/RX)
* `/ai-docker` — konfiguracja `docker-compose.yml` (Ollama, Whisper, Piper TTS, moduł wizyjny)
* `/cad` — modele 3D elementów obudowy głowy, szyi i korpusu

---

## 🛠️ Dziennik postępów (Roadmap)

- [x] Kompletowanie podzespołów bazowych (M720q, P106-90, 20× Raspberry Pi Pico, zasilacz ATX)
- [x] Koncepcja mechaniczna i projekt magistrali 12 V / TX-RX
- [ ] Uruchomienie dedykowanej linii zasilania 12 V / 6-pin dla karty Zotac P106-90
- [ ] Konfiguracja środowiska AI w Dockerze na Linux Mint 22.3
- [ ] Testy komunikacji UART między M720q a Raspberry Pi Pico (sterowanie serwami głowy)
- [ ] Budowa i integracja korpusu (120 cm)

---

## 👤 Autor

Projekt tworzony hobbystycznie od podstaw przez **Shen-long87** (pasjonat automatyki przemysłowej, robotyki, elektroniki i lokalnych systemów AI).
