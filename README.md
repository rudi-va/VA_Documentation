# Projektdokumentation – Rudi KI‑Sprachassistent

## 1. Einleitung

Rudi ist ein selbst gehosteter KI‑Sprachassistent, der ohne externe Cloud‑LLMs auskommt.

Das System verbindet:

- eine Android Flutter‑App
- einen öffentlichen Server für MQTT und Datenspeicherung
- einen lokalen Heimserver für die KI‑Verarbeitung
- ESP32 mit DHT22 zur Erfassung von Temperatur und Luftfeuchtigkeit

Die gesamte Kommunikation erfolgt verschlüsselt über MQTT mit TLS.

---


# 2. Verwendete Technologien

| Bereich | Technologie |
|---|---|
| Handy App | Flutter / Dart |
| Backend | Python |
| KI-Modell | Ollama |
| Kommunikation | MQTT |
| Datenbank | InfluxDB |
| Sensorik | ESP32 + DHT22 |
| Reverse Proxy | Nginx |
| TLS Zertifikate | Let’s Encrypt / Certbot |
| Hosting | Hetzner Cloud Server |
| Wetterdaten | Open-Meteo API |

---

# 3. Systemarchitektur

## 3.1 Gesamtübersicht

Das System besteht aus drei zentralen Komponenten:

1. Android‑App
2. Öffentlicher Hetzner‑Server
3. Lokaler Heimserver

Die App kommuniziert verschlüsselt über MQTT mit dem Server. Der Server leitet Nachrichten an den Heimserver weiter. Dort erfolgt die Verarbeitung über das lokale KI‑Modell.

Zusätzlich senden zwei ESP32 mit jeweils einem DHT22 kontinuierlich Daten an den Server.

---

## 3.2 Architekturdiagramm

![Architekturdiagramm](architekturdiagramm.svg)

---

# 4. Einrichtung des Hetzner Servers

## 4.1 Server erstellen

Für das Projekt wurde ein Linux‑Server bei Hetzner verwendet.

Verwendete Konfiguration:

- Debian 13
- 2 vCPU
- 4GB RAM
- 40GB Speicher
- öffentliche IPv4 Adresse

Nach der Erstellung:

```bash
ssh root@SERVER_IP
```

System aktualisieren:

```bash
sudo apt update && sudo apt upgrade -y
```

---

# 5. Domain und DNS

Für TLS‑Zertifikate wurde eine eigene Domain verwendet.

Beispiel:

```text
mqtt.example.com
influx.example.com
```

Im DNS müssen A‑Records auf die öffentliche IP des Servers zeigen.

---

# 6. TLS Zertifikate mit Let’s Encrypt

## 6.1 Certbot installieren

```bash
sudo apt install certbot -y
```

---

## 6.2 Zertifikate erzeugen

```bash
sudo certbot certonly --standalone -d mqtt.example.com
```

Die Zertifikate befinden sich anschließend unter:

```text
/etc/letsencrypt/live/mqtt.example.com/
```

Wichtige Dateien:

```text
fullchain.pem
privkey.pem
```

---

# 7. Mosquitto MQTT Broker einrichten

## 7.1 Installation


MQTT installieren [hier](https://mosquitto.org/documentation/)

---

## 7.2 Benutzer erstellen

```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd rudi
```

---

## 7.3 Mosquitto Konfiguration

Datei:

```text
/etc/mosquitto/conf.d/default.conf
```

Beispielkonfiguration:

```conf
listener 8883

allow_anonymous false
password_file /etc/mosquitto/passwd

cafile /etc/letsencrypt/live/mqtt.example.com/fullchain.pem
certfile /etc/letsencrypt/live/mqtt.example.com/fullchain.pem
keyfile /etc/letsencrypt/live/mqtt.example.com/privkey.pem
```

Service neu starten:

```bash
sudo systemctl restart mosquitto
```

Status prüfen:

```bash
sudo systemctl status mosquitto
```

---

# 8. InfluxDB installieren

## 8.1 Installation

InfluxDB 2.0 installieren [hier](https://docs.influxdata.com/influxdb/v2/install/)

---

## 8.2 Dienst starten

```bash
sudo systemctl enable influxdb
sudo systemctl start influxdb
```

---

## 8.3 Datenbank einrichten

Nach dem ersten Start:

```text
http://SERVER_IP:8086
```

Dort:

- Benutzer anlegen
- Organisation erstellen
- Bucket anlegen
- API‑Token generieren

---

# 9. Reverse Proxy mit Nginx

Für sichere HTTPS‑Verbindungen wurde Nginx als Reverse Proxy verwendet.

## 9.1 Installation

```bash
sudo apt install nginx -y
```

---

## 9.2 Beispielkonfiguration für InfluxDB

```nginx
server {
    listen 80;
    server_name influx.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name influx.example.com;

    ssl_certificate /etc/letsencrypt/live/influx.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/influx.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8086;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Konfiguration aktivieren:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

# 10. Heimserver

Der Heimserver übernimmt:

- Verarbeitung der Sprachbefehle
- Kommunikation mit Ollama
- Abruf der Sensordaten
- MQTT Kommunikation


Genutzte Soft- und Hardware:

- Windows 11
- 32GB RAM
- i5-13600k
- rx7900xt (20GB VRAM)
- Python 3.13.5
- Visual Studio Code (für App und Backend Entwicklung)
- Ollama
- Git (für Github)

---

# 11. Ollama installieren

## 11.1 Installation

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

---

## 11.2 Modell herunterladen

Beispiel:

```bash
ollama pull llama3.1:8b
```

---

## 11.3 Testen

```bash
ollama run llama3.1:8b
```

---

# 12. Python Backend

## 12.1 Python Backend

Das Python-Backend bildet die zentrale Logik des Systems und verarbeitet alle eingehenden MQTT-Nachrichten.

Es übernimmt:
- Verarbeitung von Sprachbefehlen
- Kommunikation mit dem lokalen KI-Modell (Ollama)
- Zugriff auf InfluxDB Sensordaten
- Rückgabe der Antworten über MQTT

Der vollständige Quellcode ist im folgenden GitHub Repository verfügbar:

https://github.com/rudi-va/VoiceAssistantServer

## 12.2 Open‑Meteo Wetterdaten

Für Wetterinformationen wird die Open‑Meteo API verwendet.

Vorteile:

- kostenlos
- kein API‑Key erforderlich
- einfache REST‑API

Beispielanfrage:

```text
https://geocoding-api.open-meteo.com/v1/search?name=Berlin&count=1&language=de&format=json
```

Beispielantwort:
```text
{"results":[{"id":2950159,"name":"Berlin","latitude":52.52437,"longitude":13.41053,"elevation":74.0,"feature_code":"PPLC","country_code":"DE","admin1_id":2950157,"admin3_id":6547383,"admin4_id":6547539,"timezone":"Europe/Berlin","population":3426354,"postcodes":["10967","13347"],"country_id":2921044,"country":"Deutschland","admin1":"Land Berlin","admin3":"Berlin, Stadt","admin4":"Berlin"}],"generationtime_ms":0.6599426}
```

---

# 13. Android App (Flutter + Dart)

## 13.1 Entwicklung der App

Die App wurde mit dem Flutter-Framework und in Dart entwickelt.

Funktionen:

- Wake‑Word Erkennung
- Speech‑to‑Text
- MQTT Kommunikation
- Empfang von Antworten
- Text‑to‑Speech

Der vollständige Quellcode ist im folgenden GitHub Repository verfügebar:

https://github.com/rudi-va/VoiceAssistantApp

---

# 14. ESP32 + DHT22

## 14.1 Hardware

Verwendete Komponenten:

- 2x ESP32
- 2x DHT22 Sensor

---

## 14.2 Aufgaben

Die ESP32 (+DHT22) Geräte:

- lesen Temperaturwerte aus
- messen Luftfeuchtigkeit
- berechnen den Taupunkt
- senden Daten per MQTT

---

## 14.3 Messintervall

Die Daten werden alle 30 Sekunden übertragen.

---

## 14.4 Skript

Der vollständige Quellcode ist im folgenden GitHub Repository verfügebar:

https://github.com/rudi-va/ESP32_DHT22_Script


---

# 15. Ablauf einer Anfrage

Beispiel:

„Hey Rudi, wie warm ist es im Wohnzimmer?“

## Ablauf

1. Wake‑Word wird erkannt
2. Speech‑to‑Text erzeugt Text
3. App sendet Text per MQTT
4. Hetzner Server leitet Nachricht weiter
5. Python Backend empfängt und verarbeitet Anfrage
6. InfluxDB liefert Messdaten
7. Ollama formuliert Antwort
8. Backend sendet MQTT Antwort
9. App gibt Antwort per TTS aus

---

# 16. Sicherheitsmaßnahmen

Das System wurde unter Berücksichtigung mehrerer Sicherheitsaspekte entwickelt:

- Verschlüsselte Kommunikation über MQTT mittels TLS
- Absicherung der Verbindung durch Zertifikate von Let’s Encrypt
- Authentifizierung aller MQTT Clients mittels Benutzername und Passwort
- Absicherung der Web-Dienste über einen HTTPS Reverse Proxy
- Keine Nutzung externer Cloud-Dienste zur Verarbeitung von Sprachdaten

---

# 17. Abschluss

Das Projekt „Rudi KI‑Sprachassistent“ wurde im Rahmen einer gemeinsamen Entwicklung von vier Beteiligten umgesetzt.