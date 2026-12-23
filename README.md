# IoT Smart Home & Smart Clinic MQTT Architecture Lab

Cisco Packet Tracer (`9.0.1`) IoT networking & security lab built at **ISMAGI Rabat (Transmission Sécurisée des Données)** covering **WPA2-PSK/AES wireless security**, IPv4/DHCP network design, Home Gateway IoT automation rules, authenticated **MQTT Broker** Publish/Subscribe messaging (`maison/#` wildcards), and a **production MQTTS/TLS 8883 hardening blueprint**.

> **Author:** Salaheddine Haidarah (`Haidarah Salaheddine`) — [GitHub](https://github.com/SalaheddineHaidarah) · [Portfolio](https://salaheddinehaidarah.github.io/) · [LinkedIn](https://www.linkedin.com/in/salaheddine-haidarah-887261223/)

---

## Network & MQTT Architecture

```mermaid
flowchart TB
    GW["Home Gateway<br/>192.168.25.1/24<br/>SSID: SmartHome (WPA2-PSK / AES)<br/>DHCP Pool: .101+ · IoT Controller"]
    BROKER["PC-Broker-MQTT<br/>192.168.25.100/24 (Static)<br/>MQTT Broker :1883 (Auth Enabled)<br/>Supervision Client"]
    CLIENT["Laptop-Client-MQTT<br/>DHCP Client<br/>Publisher / Subscriber"]
    IOT["IoT Sensors & Actuators<br/>Lamp · Door · Fan · AC<br/>Smoke Detector · Siren · Temp Monitor"]

    GW --- BROKER
    GW --- CLIENT
    GW --- IOT
    CLIENT <-- "Publish / Subscribe<br/>maison/+/cmd & maison/#" --> BROKER
```

---

## Repository Contents

* [`topologies/TP1_Smart_Home_MQTT.pkt`](topologies/TP1_Smart_Home_MQTT.pkt) — Complete Smart Home Wi-Fi + IoT Gateway + Authenticated MQTT Broker topology (Cisco Packet Tracer 9.0.1)
* [`topologies/TP2_Smart_Clinic_MQTT.pkt`](topologies/TP2_Smart_Clinic_MQTT.pkt) — Smart Clinic IoT & MQTT telemetry extension topology
* [`docs/Compte_Rendu_TP1_Smart_Home_MQTT.tex`](docs/Compte_Rendu_TP1_Smart_Home_MQTT.tex) — Full LaTeX technical report source
* [`figures/`](figures/) — 10 verified lab screenshots documenting Wi-Fi WPA2-AES config, IP/ping validation, IoT automation rules, and MQTT pub/sub tests

---

## Lab Highlights & Verified Results

### 1. Topology & Wireless Configuration
* **Home-Gateway (`192.168.25.1/24`)**: WPA2-PSK/AES encryption (`SmartHome`), DHCP starting at `192.168.25.101`.
* **PC-Broker-MQTT (`192.168.25.100/24`)**: Static IPv4, 4/4 ICMP echo replies (`0%` packet loss).

![Smart Home Topology](figures/fig1_topologie.png)

### 2. Automated IoT Safety & Comfort Rules

| Rule Name | Sensor Condition | Automated Actuator Response |
| :--- | :--- | :--- |
| `Fumee_ON` | `Detecteur-Fumee Alarm == true` | `Set Sirene On -> true` |
| `Fumee_OFF` | `Detecteur-Fumee Alarm == false` | `Set Sirene On -> false` |
| `Temp_Haute` | `Capteur-Temp > 25.0 °C` | `Set Climatiseur On -> true` |
| `Temp_Basse` | `Capteur-Temp < 22.0 °C` | `Set Climatiseur On -> false` |

![IoT Conditions](figures/fig6_iot_conditions.png)

### 3. Authenticated MQTT Publish/Subscribe & Wildcard Telemetry
Verified 3 messaging patterns on `192.168.25.100:1883`:
1. **Actuator Commands (PC → Laptop):** `maison/lampe/cmd = ON`, `maison/porte/cmd = OPEN`, `maison/sirene/cmd = ON`.
2. **State Telemetry (Laptop → PC):** `maison/fumee/etat = DANGER` → `NORMAL`.
3. **Wildcard Subscription (`maison/#`):** Automatic capture of `maison/ventilateur/cmd` and `maison/climatisation/cmd`.

![MQTT Wildcard Verification](figures/fig10_mqtt_wildcard.png)

---

## Production Security Hardening Recommendations

While the simulation validates **WPA2-PSK/AES** at Layer 2 and username/password broker authentication, deploying MQTT in production requires:
1. **Transport Encryption (MQTTS / TLS 1.3 on `8883/tcp`):** Never expose cleartext `1883/tcp`, which transmits credentials and actuator commands in plaintext.
2. **Mutual TLS (X.509 Client Certificates):** Bind each IoT device identity cryptographically rather than relying on shared static passwords.
3. **Least-Privilege Topic ACLs:** Restrict sensors to `publish` only on their own state topics and restrict wildcard `maison/#` subscriptions strictly to authenticated supervision services.
4. **Network Segmentation:** Isolate IoT devices on a dedicated VLAN with firewall rules permitting only `8883/tcp` toward the broker.
