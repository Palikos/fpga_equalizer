# fpga_equalizer

## 1. Project Information

| Parameter | Description |
|---|---|
| Author | Kacper Pawlikowski |
| University | AGH University of Krakow |
| Course | Digital Systems Design |
| Academic Year | 2026/2027 |
| HDL | Verilog |
| Development Environment | AMD Vivado / Aldec Active-HDL 17 Student Edition |
| Hardware Platform | Digilent Nexys A7 |
| FPGA Device | Xilinx Artix-7 XC7A100T |
| Project Status | In Progress |

## 2. Project Overview

Projekt obejmuje implementację w języku Verilog cyfrowego, 6-pasmowego equalizera audio (mono, 48 kHz, 24 bity) działającego w czasie rzeczywistym na układzie FPGA (Nexys A7 lub DE0-CV) z zewnętrznym torem I2S (ADC PCM1808 i DAC GY-PCM5102A, opcjonalnie Digilent Pmod I2S2). Całość pracuje w jednej domenie zegarowej 24,576 MHz, z której 9-bitowy licznik generuje sygnały taktujące (`MCLK`, `BCLK`, `LRCLK`), a dedykowany moduł I2S odbiera 24-bitowe próbki w kodzie U2, miksuje je do mono i wysyła przetworzony dźwięk w trybie *dual-mono* na oba kanały wyjściowe.

Korekcja brzmienia realizowana jest w łańcuchu 6 połączonych szeregowo filtrów IIR Biquad w arytmetyce stałoprzecinkowej (`Q2.22`) z tłumieniem wstępnym (*headroom*) i saturacją chroniącą przed przesterowaniem, korzystających ze współczynników wyliczonych wcześniej w Pythonie (*Audio EQ Cookbook*). Sterowanie zapewniają 4 przyciski z *debouncingiem* (wybór pasma i regulacja wzmocnienia) oraz przełącznik trybu `BYPASS`, a bieżące nastawy prezentowane są na multipleksowanym wyświetlaczu 7-segmentowym (z opcją rozbudowy o wskaźnik poziomu głośności na diodach LED).

## 3. Initial Requirements

### Functional Requirements

- [ ] Odbiór 24-bitowego sygnału audio stereo (48 kHz, kod U2, MSB first) z laptopa przez interfejs I2S (ADC PCM1808) oraz miksowanie kanałów do mono: `mono = (L >>> 1) + (R >>> 1)`.
- [ ] Nadawanie przetworzonego sygnału audio mono w trybie *dual-mono* (identyczna próbka dla kanału L i R) przez interfejs I2S do przetwornika DAC (GY-PCM5102A).
- [ ] Korekcja brzmienia w czasie rzeczywistym za pomocą kaskady 6 filtrów IIR Biquad (format stałoprzecinkowy `Q2.22`) z tłumieniem wstępnym (*headroom* `mono >>> 1`) oraz saturacją wyników.
- [ ] Obsługa interfejsu użytkownika: 4 przyciski z eliminacją drgań styków (*debouncing*) do wyboru aktywnego pasma (1–6) oraz regulacji jego wzmocnienia/tłumienia.
- [ ] Funkcja `BYPASS` realizowana przełącznikiem (np. `SW0`) do bezpośredniego porównania sygnału surowego i przefiltrowanego.
- [ ] Wyświetlanie numeru wybranego pasma oraz bieżącego poziomu wzmocnienia na multipleksowanym wyświetlaczu 7-segmentowym.

### Optional Features

- [ ] Wskaźnik poziomu głośności (VU-meter) na 16 diodach LED płytki Nexys A7, proporcjonalny do wartości bezwzględnej `|mono|`.
- [ ] Zmienna szerokość pasma (regulowana dobroć *Q*) oraz stromość odcięcia/podbicia filtrów.
- [ ] Predefiniowane presety korektora wybierane przyciskami/przełącznikami.
- [ ] Graficzna wizualizacja 6 słupków equalizera na wyjściu VGA (bez framebuffera).

### Technical Requirements

- **System clock frequency:** Zegar bazowy płytki `100 MHz` przetwarzany przez MMCM (Clocking Wizard) na jedną główną domenę zegarową `24,576 MHz`; podział 9-bitowym licznikiem `cnt[8:0]` na sygnały I2S: `MCLK = 12,288 MHz` (`cnt[0]`), `BCLK = 3,072 MHz` (`cnt[2]`), `LRCLK = 48 kHz` (`cnt[8]`).
- **Input interfaces:**
  - I2S RX (standard Philips I2S, ramka 64-bitowa: 32 bity na kanał, 24 bity danych U2 + 8-bitowy padding, opóźnienie o 1 takt `BCLK` względem zbocza `LRCLK`, synchronizator 2-FF na wejściu `i2s_sd_in`),
  - 4 przyciski mechaniczne (wybór pasma Lewo/Prawo, wzmocnienie Góra/Dół),
  - przełączniki `SW` (tryb `BYPASS`, testowe tłumienie).
- **Output interfaces:**
  - I2S TX (standard Philips I2S, tryb *dual-mono*, automatyczny 8-bitowy padding),
  - multipleksowany wyświetlacz 7-segmentowy (min. 4 cyfry),
  - opcjonalnie: 16 diod LED / wyjście VGA.
- **External peripherals:**
  - Wejście audio (ADC I2S): moduł **PCM1808** w trybie *Slave* (`MD0 = GND`, `MD1 = GND`, `FMT = GND`), zasilany 3,3 V (logika z PMOD) oraz 5 V (część analogowa z zewnętrznego źródła USB/MCU ze wspólną masą `GND`),
  - Wyjście audio (DAC I2S): moduł **GY-PCM5102A** ze zworkami: `FLT = L`, `DEMP = L`, `XSMT = H (3,3 V)`, `FMT = L`, `SCK = L (GND)` lub podłączony do `MCLK`,
  - Alternatywnie (wejście + wyjście): **Digilent Pmod I2S2**,
  - Źródło sygnału (laptop – przewód Jack 3,5 mm) oraz słuchawki/głośniki.
- **Other constraints:**
  - Praca wszystkich bloków wewnętrznych w jednej domenie zegarowej `24,576 MHz` (brak używania dzielonych sygnałów jako zegarów w blokach `@(posedge ...)` – sterowanie warunkowe przez bity licznika `cnt`),
  - Arytmetyka stałoprzecinkowa ze znakiem (`signed`, `Q2.22`) z obowiązkową saturacją na wyjściu filtrów,
  - Wspólna masa (`GND`) połączona pomiędzy płytką FPGA, modułami audio i źródłem 5 V.

## 4. System Architecture

```mermaid
flowchart LR
    CLK100["100 MHz Board Clock"] --> MMCM["clk_wiz_0 (MMCM)<br/>24.576 MHz"]

    subgraph AUDIO_IN["Audio Input"]
        ADC["PCM1808 ADC<br/>(I2S Slave)"]
    end

    subgraph FPGA["FPGA (24.576 MHz Single Clock Domain)"]
        I2S_RX["i2s_transceiver<br/>(Clocks + RX + Mono Mix)"]
        HR["Headroom<br/>(mono >>> 1)"]
        BQ["6x biquad_filter<br/>(Cascade IIR Q2.22 + Saturation)"]
        MUX{"BYPASS<br/>(SW0)"}
        I2S_TX["i2s_transceiver<br/>(TX Dual-Mono)"]

        BTN["4x Buttons"] --> DEB["debouncer"] --> UI["ui_ctrl<br/>(Band 1..6 & Gain Regs)"]
        UI --> ROM["coeff_rom<br/>(Python LUT)"] --> BQ
        UI --> SEG["seg7_driver"]
    end

    subgraph AUDIO_OUT["Audio & Visual Output"]
        DAC["GY-PCM5102A DAC<br/>(I2S Slave)"]
        DISP["7-Segment Display"]
    end

    MMCM -.-> I2S_RX
    ADC -->|DOUT| I2S_RX
    I2S_RX -->|MCLK, BCLK, LRCLK| ADC
    I2S_RX -->|rx_mono_out| HR --> BQ --> MUX
    I2S_RX -->|raw mono| MUX
    MUX -->|tx_sample_in| I2S_TX
    I2S_TX -->|DIN, BCLK, LRCLK| DAC
    SEG --> DISP
```

Wszystkie moduły w układzie są taktowane wspólnym zegarem `24,576 MHz`. Moduł `i2s_transceiver` generuje sygnały taktujące dla zewnętrznych przetworników oraz wystawia 1-taktowy impuls `rx_sample_valid` po skompletowaniu każdej nowej próbki mono (co 512 taktów zegara, tj. 48 kHz), co uruchamia łańcuch 6 filtrów Biquad.

| Module | Description |
|---|---|
| `top` | Moduł nadrzędny łączący zegar systemowy, tor I2S, kaskadę filtrów Biquad, logikę sterowania, obsługę `BYPASS` oraz sterownik 7-SEG. |
| `clk_wiz_0` | IP Core (MMCM/PLL) generujący główny zegar `24,576 MHz` ze źródła `100 MHz`. |
| `i2s_transceiver` | Generator sygnałów `MCLK`/`BCLK`/`LRCLK` z 9-bitowego licznika, synchronizator 2-FF wejścia `i2s_sd_in`, odbiornik 24-bit U2 z miksem do mono oraz nadajnik *dual-mono* z automatycznym 8-bitowym paddingiem. |
| `biquad_filter` | Pojedynczy filtr IIR 2. rzędu (Direct Form I, arytmetyka `signed` `Q2.22`) z saturacją wyjścia – instancjonowany 6-krotnie w połączeniu szeregowym. |
| `coeff_rom` | Pamięć LUT ze współczynnikami (`b0, b1, b2, a1, a2`) wyznaczonymi w skrypcie Python dla 6 pasm i dyskretnych kroków wzmocnienia. |
| `debouncer` | Układ eliminacji drgań styków dla 4 przycisków sterujących. |
| `ui_ctrl` | Logika wyboru aktywnego pasma (1–6) oraz tablica rejestrów przechowująca nastawy wzmocnienia dla każdego pasma. |
| `seg7_driver` | Multipleksowany sterownik wyświetlacza 7-segmentowego prezentujący aktualnie edytowane pasmo oraz jego wzmocnienie. |

## 5. Simulation and Verification

### Testbench Descriptions

- **`tb_i2s_transceiver.v` (Active-HDL 17 Student Edition):** Środowisko testowe zawierające generator zegara `24,576 MHz`, wirtualny model przetwornika PCM1808 (nadający znane 24-bitowe próbki L/R w kodzie U2 z 1-bitowym opóźnieniem), pętlę *Loopback* (`tx_sample_in = rx_mono_out`) oraz wirtualny model DAC PCM5102A dekodujący wyjście *dual-mono*.
- **`tb_biquad_filter.v` *(planowany)*:** Testbench weryfikujący odpowiedź pojedynczego filtru Biquad oraz kaskady 6 pasm na sygnały testowe (impuls jednostkowy, przebiegi sinusoidalne, skrajne amplitudy wywołujące saturację).
- **Weryfikacja referencyjna w Pythonie *(planowana)*:** Wyznaczanie współczynników filtrów (*Audio EQ Cookbook*), kwantyzacja do `Q2.22` i analiza charakterystyk częstotliwościowych za pomocą `scipy.signal.freqz`.

### Simulation Scenarios

1. **Tor I2S Loopback:** Weryfikacja częstotliwości `MCLK` (12,288 MHz), `BCLK` (3,072 MHz), `LRCLK` (48 kHz), 1-taktowego opóźnienia danych po zmianie `LRCLK`, 8-bitowego paddingu oraz poprawności arytmetyki U2 podczas miksu do mono (m.in. `+100000` / `+200000` → `+150000`, `-400000` / `+100000` → `-150000`, `-800000` / `-200000` → `-500000`, `+500000` / `-500000` → `0`).
2. **Blok DSP Biquad *(planowany)*:** Sprawdzenie wzmocnienia i tłumienia wybranych częstotliwości oraz zadziałania saturacji przy przepełnieniu 24-bitowego zakresu.

### Timing Diagrams

*TBD – zrzuty przebiegów czasowych z Active-HDL / Vivado zostaną dodane po zakończeniu poszczególnych etapów symulacji.*

### Expected and Observed Results

- **Oczekiwane:** Dokładna zgodność wartości próbek mono i *dual-mono* w symulacji `tb_i2s_transceiver`, brak błędów przepełnienia w kodzie U2 oraz zgodność odpowiedzi filtrów HDL z charakterystyką modelu referencyjnego w Pythonie.
- **Zaobserwowane:** *TBD (w trakcie weryfikacji).*

### Hardware Verification Results

Plan stopniowego uruchomienia sprzętowego (wszystkie etapy *TBD*):
1. **Etap 1:** Test zegara, przycisków z *debouncingiem* i wyświetlania nastaw na 7-SEG.
2. **Etap 2:** Test nadajnika I2S TX (generator fali piłokształtnej → GY-PCM5102A → słuchawki).
3. **Etap 3:** Test pełnego *Audio Loopback* (laptop → PCM1808 → FPGA → GY-PCM5102A) z testowym przełącznikiem tłumienia (`mono >>> 2`, czyli podział amplitudy przez 4 / -12 dB).
4. **Etap 4:** Wpięcie i odsłuch pojedynczego pasma Biquad w torze *Loopback*.
5. **Etap 5:** Uruchomienie pełnej kaskady 6 pasm z tłumieniem *headroom* (`mono >>> 1`) oraz test przełącznika `BYPASS`.

## 6. FPGA Implementation Results

| Parameter | Result |
|---|---|
| LUT utilization | TBD |
| Flip-flop utilization | TBD |
| Block RAM utilization | TBD |
| DSP utilization | TBD |
| Target clock frequency | 24.576 MHz (system / audio domain, from 100 MHz input clock) |
| Worst Negative Slack (WNS) | TBD |
| Timing constraints met | TBD |

## 7. References and External Resources

- **Documentation and Datasheets:**
  - Digilent – *Nexys A7 Reference Manual* (oraz *Terasic DE0-CV User Manual*),
  - Texas Instruments – *PCM1808: Single-Ended, Analog-Input 24-Bit, 96-kHz Stereo ADC Datasheet*,
  - Texas Instruments – *PCM5102A: 2-VRMS DirectPath, 112/106/100dB Audio Stereo DAC Datasheet*,
  - Philips Semiconductors – *I2S Bus Specification*.
- **Application Notes & DSP Theory:**
  - Robert Bristow-Johnson – *Cookbook formulae for audio equalizer biquad filter coefficients (Audio EQ Cookbook)*.
- **External HDL Modules & IP Cores:**
  - AMD Xilinx – *Clocking Wizard (MMCM/PLL) LogiCORE IP Product Guide (PG065)*.
- **Other Relevant Sources & Tools:**
  - Python (`NumPy`, `SciPy` – `scipy.signal.freqz`, `Matplotlib`) – projektowanie filtrów Biquad, kwantyzacja współczynników do `Q2.22` i generowanie wykresów charakterystyk.
