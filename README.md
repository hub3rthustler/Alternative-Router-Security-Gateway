# Alternative Router Security Gateway Homelab

![Status](https://img.shields.io/badge/status-homelab%20project-blue)
![Platform](https://img.shields.io/badge/platform-VMware%20Workstation-lightgrey)
![Firewall](https://img.shields.io/badge/firewall-OPNsense-orange)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-purple)
![IDS](https://img.shields.io/badge/IDS-Suricata-red)

Wirtualny homelab cyberbezpieczeństwa zbudowany w VMware Workstation. Projekt przedstawia małą, segmentowaną infrastrukturę firmową, w której OPNsense pełni rolę alternatywnego routera, firewalla i bramy bezpieczeństwa, a Wazuh zbiera logi oraz alerty z urządzeń i endpointów.

Celem projektu jest pokazanie praktycznych umiejętności z obszaru sieci, firewalli, segmentacji, IDS oraz podstaw pracy analityka SOC.

---

## Spis treści

- [Opis projektu](#opis-projektu)
- [Architektura](#architektura)
- [Segmenty sieci](#segmenty-sieci)
- [Stack technologiczny](#stack-technologiczny)
- [Model bezpieczeństwa](#model-bezpieczeństwa)
- [Scenariusze detekcji SOC](#scenariusze-detekcji-soc)
- [Playbooki reakcji](#playbooki-reakcji)
- [Co pokazuje projekt](#co-pokazuje-projekt)
- [Struktura repozytorium](#struktura-repozytorium)
- [Wpis do CV](#wpis-do-cv)
- [Roadmap](#roadmap)
- [Zakres i bezpieczeństwo](#zakres-i-bezpieczeństwo)

---

## Opis projektu

Projekt symuluje środowisko, które można spotkać w małej organizacji: osobna strefa administracyjna, sieć użytkowników, segment SOC oraz izolowany segment laboratoryjny do kontrolowanych testów.

Najważniejszym elementem jest OPNsense, który działa jako centralna brama między segmentami. Ruch między sieciami jest filtrowany zgodnie z zasadą najmniejszych uprawnień, a zdarzenia bezpieczeństwa są przesyłane do Wazuh SIEM.

W projekcie znajdują się również maszyny testowe: endpoint Windows lub Ubuntu oraz Kali Linux używany do bezpiecznego generowania kontrolowanego ruchu testowego.

---

## Architektura

```mermaid
flowchart LR
    Internet[Internet / NAT VMware] --> VMnet8[VMnet8\nWAN / NAT\n192.168.4.0/24]
    VMnet8 --> FW[OPNsense VM\nRouter + Firewall + NAT\nKea DHCP + Suricata IDS]

    FW --> MGMT[VMnet3 - MGMT\n10.50.10.0/24\nOPNsense GUI: 10.50.10.1]
    FW --> USERS[VMnet4 - USERS\n10.50.20.0/24\nEndpoint: 10.50.20.10]
    FW --> SOC[VMnet5 - SOC\n10.50.30.0/24\nWazuh: 10.50.30.10]
    FW --> LAB[VMnet6 - LAB\n10.50.40.0/24\nKali: 10.50.40.10]

    LAB -. kontrolowane testy IDS .-> USERS
    FW -. syslog TCP/514 .-> SOC
    USERS -. agent Wazuh TCP/1514,1515 .-> SOC
```

Środowisko jest oparte wyłącznie o VMware Workstation. Sieć `VMnet8` zapewnia wyjście do internetu przez NAT, a wewnętrzne segmenty bezpieczeństwa pracują na osobnych sieciach host-only.

---

## Segmenty sieci

| Segment | VMware | Sieć | Brama | Główne zasoby |
|---|---|---:|---:|---|
| WAN | VMnet8 | 192.168.4.0/24 | DHCP z VMware | wyjście OPNsense do internetu |
| MGMT | VMnet3 | 10.50.10.0/24 | 10.50.10.1 | panel OPNsense, host administracyjny |
| USERS | VMnet4 | 10.50.20.0/24 | 10.50.20.1 | Windows/Ubuntu endpoint |
| SOC | VMnet5 | 10.50.30.0/24 | 10.50.30.1 | Wazuh SIEM |
| LAB | VMnet6 | 10.50.40.0/24 | 10.50.40.1 | Kali Linux |

Stałe adresy wykorzystywane w projekcie:

| Host | Adres IP | Rola |
|---|---:|---|
| OPNsense MGMT | 10.50.10.1 | panel administracyjny i brama MGMT |
| Ubuntu/Windows target | 10.50.20.10 | endpoint użytkownika |
| Wazuh SIEM | 10.50.30.10 | dashboard, manager, odbiór logów |
| Kali Linux | 10.50.40.10 | testy bezpieczeństwa |

---

## Stack technologiczny

| Obszar | Technologia |
|---|---|
| Wirtualizacja | VMware Workstation |
| Router i firewall | OPNsense |
| DHCP | Kea DHCP w OPNsense |
| IDS | Suricata w OPNsense |
| SIEM/XDR | Wazuh |
| Endpoint | Ubuntu lub Windows |
| Testy bezpieczeństwa | Kali Linux, nmap, hydra, narzędzia DNS |
| Dokumentacja | Markdown, Mermaid, GitHub |

---

## Model bezpieczeństwa

Projekt opiera się na prostej zasadzie: każdy segment ma osobną funkcję, a komunikacja między segmentami jest dozwolona tylko wtedy, gdy jest potrzebna.

| Ruch | Decyzja | Uzasadnienie |
|---|---|---|
| MGMT -> OPNsense GUI | allow | administracja firewallem |
| MGMT -> Wazuh HTTPS | allow | dostęp do dashboardu SIEM |
| USERS -> Internet | allow | zwykły ruch użytkownika |
| USERS -> SOC | allow wybrane porty | komunikacja agenta Wazuh |
| USERS -> MGMT | block | ochrona strefy administracyjnej |
| LAB -> USERS | allow testowo | generowanie kontrolowanych alertów |
| LAB -> MGMT/SOC | block | ochrona paneli administracyjnych |
| OPNsense -> Wazuh | allow TCP/514 | wysyłka logów syslog |

Takie podejście pokazuje praktyczne zastosowanie segmentacji sieci, reguł firewall oraz centralnego monitoringu zdarzeń.

---

## Scenariusze detekcji SOC

| ID | Scenariusz | Źródło -> Cel | Oczekiwany artefakt | MITRE ATT&CK |
|---|---|---|---|---|
| S1 | Próba dostępu z LAB do MGMT | Kali -> OPNsense GUI | blokada firewall + log w Wazuh | T1018 - Remote System Discovery |
| S2 | Skanowanie portów endpointu | Kali -> Ubuntu/Windows target | alert Suricata, log firewall | T1046 - Network Service Discovery |
| S3 | Nieautoryzowany ruch między segmentami | USERS/LAB -> segment chroniony | zdarzenie `block` w logach | T1071 - Application Layer Protocol |
| S4 | Próby logowania SSH | Kali -> Ubuntu target | alert Wazuh z endpointu | T1110 - Brute Force |
| S5 | DNS enumeration | Kali -> DNS/OPNsense | wzrost liczby zapytań DNS | T1590.002 - DNS |

Scenariusze są przeznaczone do uruchamiania wyłącznie w odizolowanym labie. Ich celem jest wygenerowanie czytelnych alertów i materiału do analizy SOC.

---

## Playbooki reakcji

### Port scan from LAB to USERS

| Pole | Wartość |
|---|---|
| Severity | Medium |
| Źródła danych | Suricata, OPNsense firewall logs, Wazuh |
| MITRE | T1046 - Network Service Discovery |
| Eskalacja | SOC L2, jeżeli test nie był autoryzowany |

Przykładowa analiza obejmuje identyfikację źródłowego hosta, sprawdzenie docelowych portów, potwierdzenie segmentu sieci oraz ocenę, czy ruch był autoryzowanym testem.

### Unauthorized access to MGMT

| Pole | Wartość |
|---|---|
| Severity | High |
| Źródła danych | OPNsense Live View, Wazuh syslog |
| MITRE | T1018 - Remote System Discovery |
| Eskalacja | SOC L2 |

Najważniejsze jest potwierdzenie, że dostęp do strefy administracyjnej został zablokowany oraz że nie istnieje reguła pozwalająca na obejście segmentacji.

### SSH brute force on endpoint

| Pole | Wartość |
|---|---|
| Severity | High |
| Źródła danych | Wazuh agent, auth.log, Suricata |
| MITRE | T1110 - Brute Force |
| Eskalacja | SOC L2 |

Analiza polega na sprawdzeniu liczby nieudanych prób logowania, konta docelowego, źródła ataku oraz tego, czy doszło do skutecznego logowania.

---

## Czego nauczył mnie projekt

- projektowanie segmentowanej architektury sieciowej,
- konfiguracja OPNsense jako routera i firewalla,
- praca z NAT, DNS i Kea DHCP,
- budowanie reguł firewall zgodnie z zasadą least privilege,
- centralizacja logów w Wazuh SIEM,
- podstawy IDS na Suricacie,
- testowanie detekcji z Kali Linux,
- mapowanie scenariuszy do MITRE ATT&CK,
- tworzenie prostych playbooków SOC,
- dokumentowanie wyników w formie nadającej się na GitHub.

---

## Struktura repozytorium

```text
.
├── README.md
├── diagrams/
│   └── network-topology.png
├── screenshots/
│   ├── vmware-network-editor.png
│   ├── opnsense-interfaces.png
│   ├── opnsense-firewall-rules.png
│   ├── wazuh-agent-active.png
│   └── suricata-alert.png
├── docs/
│   ├── detection-scenarios.md
│   ├── soc-playbooks.md
│   └── troubleshooting-notes.md
└── evidence/
    ├── nmap-scan-result.txt
    └── firewall-block-event.txt
```

## Źródła

- OPNsense Documentation: https://docs.opnsense.org/
- Wazuh Documentation: https://documentation.wazuh.com/
- Suricata Documentation: https://docs.suricata.io/
- MITRE ATT&CK: https://attack.mitre.org/
