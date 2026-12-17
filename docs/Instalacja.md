# AdminPAMOS — instalacja i pierwszy start

## Wymagania maszyny wirtualnej
| | |
|---|---|
| Firmware | UEFI z Secure Boot (Proxmox VE: OVMF; Hyper-V: Generacja 2*) |
| TPM | vTPM 2.0 — **wymagany** (odblokowuje zaszyfrowane dane bastionu) |
| CPU / RAM | 2 vCPU, 4 GB RAM (więcej przy wielu równoczesnych sesjach RDP) |
| Dysk | min. 24 GB (system A/B + dane); nagrania RDP: ok. 1–20 MB na minutę sesji |
| Sieć | jeden interfejs; DHCP lub adres stały ustawiany w konsoli |

\* Hyper-V nie pozwala na własne klucze Secure Boot — obsługa przez shim/MOK w przygotowaniu.

## Formy
- **ISO** — instalator UEFI: wybór dysku, zapis obrazu ze sprawdzeniem sumy, wyłączenie;
- **qcow2** — gotowy dysk dla Proxmox/KVM; **vhdx** — dla Hyper-V.

## Pierwszy start
1. Konsola pokazuje **klucz odzyskiwania dysku — tylko raz**. Zapisz go w sejfie haseł.
2. **Administratorzy → Dodaj administratora**: nazwa, hasło (min. 12 znaków), klucz TOTP do
   aplikacji uwierzytelniającej. Konto dostaje rolę administratora w portalu.
3. Ekran stanu pokazuje adresy (`ssh <IP>`, `https://<IP>/`, RDP `<IP>:3389`) i **odciski kluczy**
   bastionu (SSH, portal, RDP) — porównaj je przy pierwszym połączeniu.
4. Konfiguracja bastionu (`/etc/adminpam/config.toml`: cele, konta, sejfy, AD, SIEM) wgrywana jest
   przez **SSH awaryjne** z konsoli: tylko z podanego adresu, tylko podanym kluczem, z limitem czasu.
   Każda akcja konsoli trafia do dziennika audytu bastionu.

## Porty
| Port | Usługa |
|---|---|
| 22/tcp | bastion SSH (`użytkownik#konto#cel@bastion`) |
| 443/tcp | portal HTTPS |
| 3389/tcp | bastion RDP (jednorazowe poświadczenia) |
| 2222/tcp | SSH systemu — zamknięty; otwierany czasowo z konsoli dla jednego adresu |

## Aktualizacje
Konsola → **Aktualizacja systemu**: nowa wersja (podpisana kluczem wydań) instalowana jest obok
bieżącej i startuje po restarcie. Jeśli nie przejdzie testu zdrowia, system sam wraca do poprzedniej.
Dane bastionu nie są dotykane.

## Reset fabryczny
Konsola → **Ustawienia fabryczne** (potwierdzenie `RESET`): dane są niszczone razem z kluczem w TPM.
