# 07 — Microcontroller Projects (Raspberry Pi Pico & ESP)

## Overview
- **Goal:** Learn embedded hardware & **MicroPython** fundamentals from scratch and ship **3–4 small microcontroller projects** using your **Raspberry Pi Pico** and **ESP (ESP32/ESP8266) chips from Temu** — **NO LLM code**.
- **Starting Level:** Brand new (`0`) to microcontrollers.
- **Priority:** Medium / Fun Break (Intermittent all year)
- **Target Window:** **Jan 1 – Dec 31, 2027** (~`4.4 hrs/month`, great creative break from web apps!)
- **Time Budget:** **`53 hrs/year`** (`12 hrs` learning labs + `36 hrs` hands-on builds + `5 hrs` extra tinkering)

---

## Recommended Beginner Tooling (Free)
- **[Thonny IDE](https://thonny.org/)** — Easiest free editor for flashing and coding MicroPython on both **Raspberry Pi Pico** and **ESP32/ESP8266**, with a live REPL shell.
- **[Wokwi Simulator](https://wokwi.com/)** — Free browser simulator for Pico & ESP32 circuits so you can test wiring/code before risking hardware.

---

## Step-by-Step Learning Path (`12 hrs` | Jan – Mar, intermittent)

| Step | Time | Read (Free Official Docs) | Mini-Project & "Done When" Check |
| :--- | ---: | :--- | :--- |
| **M.1 Flash & Blink (Pico + ESP)** | `3 hrs` | [Raspberry Pi Pico MicroPython Docs](https://www.raspberrypi.com/documentation/microcontrollers/micropython.html) · [MicroPython ESP32 Intro](https://docs.micropython.org/en/latest/esp32/tutorial/intro.html) | **Lab: Onboard LED Blink + REPL:** Install Thonny, flash MicroPython `.uf2` (Pico) and `.bin` (ESP via `esptool`), blink the onboard LED with `machine.Pin` & `time.sleep`. *Done:* Both boards run `main.py` automatically on USB power. |
| **M.2 Breadboard, Buttons & PWM** | `3 hrs` | [Random Nerd Tutorials: Pico](https://randomnerdtutorials.com/getting-started-with-raspberry-pi-pico/) · [MicroPython ESP32 Quickref](https://docs.micropython.org/en/latest/esp32/quickref.html) | **Lab: Dimmer & Button Toggle:** Wire an external LED + resistor (`220–330Ω`) + push button on a breadboard; add PWM brightness control. *Done:* Button toggles LED cleanly without floating/bouncing chaos. |
| **M.3 Reading Sensors (ADC / I2C)** | `3 hrs` | [Random Nerd Tutorials: ESP32/ESP8266 MicroPython](https://randomnerdtutorials.com/getting-started-with-micropython-esp32-esp8266/) | **Lab: Live Sensor Reader:** Read a potentiometer (`ADC`) or cheap temp/humidity sensor (e.g., DHT11/BME280) and print live values over USB serial. *Done:* Readings respond smoothly in real time. |
| **M.4 Wi-Fi & HTTP/JSON (ESP)** | `3 hrs` | [MicroPython `network` & `urequests` Docs](https://docs.micropython.org/en/latest/esp32/quickref.html#networking) | **Lab: Wi-Fi Ping & JSON Endpoint:** Connect your ESP board to home Wi-Fi and serve a tiny status page or `POST` JSON to your PC/Node API. *Done:* Your PC reads a live sensor reading from the ESP's local IP. |

---

## 2027 Build Schedule (`36 hrs` — 3–4 Intermittent Projects)

| Build | Window | Est. Hours | Hardware | Idea & Goal |
| :--- | :--- | ---: | :--- | :--- |
| **Build 1: Desk Status LED** | Apr – May | `8 hrs` | Pico | Simple LED/RGB indicator toggled by button or serial command (e.g., Coding / Gaming / Break status). |
| **Build 2: Wi-Fi Temp/Humidity Node** | Jun – Jul | `10 hrs` | ESP32/8266 + sensor | Logs room readings over Wi-Fi to a tiny endpoint or CSV on your Raspberry Pi 3B+ NAS. |
| **Build 3: Pi NAS Health Blinker** | Aug – Sep | `8 hrs` | ESP | Polls your Pi 3B+ NAS health check every 60s and glows green (online) / red (offline). |
| **Build 4: USB Macro Pad / Custom** | Oct – Nov | `10 hrs` | Pico + buttons | 3–4 button desk pad (or your own custom idea using skills from Builds 1–3). |

---

## Safety & Temu Hardware Tips
- **Verify pinout silkscreen first:** Cheap Temu ESP boards sometimes swap pin labels (`GPIO` numbers ≠ printed `D1/D2` labels) or use `CH340`/`CP2102` USB drivers.
- **Always use `3.3V` logic:** Both Pico and ESP32 are **`3.3V`** boards — feeding `5V` directly into a GPIO pin can fry the chip.
- **Always use a resistor** (`220–330Ω`) in series with standard LEDs.

## Completion Gate
- [ ] Both a Raspberry Pi Pico and an ESP chip flashed & running MicroPython.
- [ ] At least **3 small working builds** completed (even if breadboard-based).
- [ ] 100% hand-coded (zero LLM code).
