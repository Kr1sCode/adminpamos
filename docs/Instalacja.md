# AdminPAMOS — instalacja i pierwszy start

## Wymagania maszyny wirtualnej
| | |
|---|---|
| Firmware | UEFI z Secure Boot (Proxmox VE: OVMF; Hyper-V: Generacja 2, szablon „Microsoft UEFI Certificate Authority”) |
| TPM | vTPM 2.0 — **wymagany** (odblokowuje zaszyfrowane dane bastionu) |
| CPU / RAM | 2 vCPU, 4 GB RAM (więcej przy wielu równoczesnych sesjach RDP) |
| Dysk | min. 24 GB (system A/B + dane); nagrania RDP są kompresowane; zapas zależy od liczby i długości sesji |
| Sieć | jeden interfejs; DHCP lub adres stały ustawiany w konsoli |

**Hyper-V:** maszyna **Generacji 2**, Secure Boot z szablonem **„Microsoft UEFI Certificate Authority”**
(nie domyślny „Microsoft Windows”), włączony vTPM, pamięć stała 4 GB, automatyczne punkty kontrolne wyłączone.

```powershell
$Name = "AdminPAMOS"; $Dir = "D:\Hyper-V\AdminPAMOS"; $Switch = "LAN"
New-VM -Name $Name -Generation 2 -MemoryStartupBytes 4GB -NewVHDPath "$Dir\AdminPAMOS.vhdx" `
       -NewVHDSizeBytes 32GB -SwitchName $Switch -Path $Dir
Add-VMDvdDrive -VMName $Name -Path ".\AdminPAMOS_<wersja>_x86-64.iso"
Set-VMFirmware -VMName $Name -FirstBootDevice (Get-VMDvdDrive -VMName $Name)
Set-VMProcessor -VMName $Name -Count 2
Set-VMMemory -VMName $Name -DynamicMemoryEnabled $false
Set-VMFirmware -VMName $Name -EnableSecureBoot On -SecureBootTemplate MicrosoftUEFICertificateAuthority
Set-VMKeyProtector -VMName $Name -NewLocalKeyProtector
Enable-VMTPM -VMName $Name
Set-VM -Name $Name -AutomaticCheckpointsEnabled $false -CheckpointType Production
Start-VM -Name $Name; vmconnect.exe localhost $Name
```

### Pierwszy start w Hyper-V: zatwierdzenie certyfikatu
Jednorazowo, w oknie VMConnect:
1. Komunikat **„Verification failed: (0x1A) Security Violation”** jest oczekiwany — naciśnij **Enter**.
2. Przy odliczaniu „Press any key to perform MOK management” naciśnij dowolny klawisz (masz 10 sekund;
   jeśli nie zdążysz, wyłącz i włącz maszynę).
3. **Enroll key from disk** → nośnik (z ISO: `APINSTALL`) → plik **`ADMINPAMOS-MOK.cer`**.
4. Opcjonalnie **View key 0** — porównaj odcisk SHA-1 z dokumentem *Keys* w repozytorium.
5. **Continue** → **Yes** → **Reboot**. Dalej uruchamia się instalator.

Certyfikat zostaje w maszynie — kolejne starty i aktualizacje nie pytają ponownie.

**Bez Secure Boot (awaryjnie):** wyłącz Secure Boot w ustawieniach maszyny **przed pierwszym startem**.
System działa i szyfruje dane, ale pokazuje ostrzeżenie. Nie zmieniaj ustawienia Secure Boot po instalacji —
dane otworzy wtedy tylko klucz odzyskiwania.

## Formy
- **ISO** — instalator UEFI: wybór dysku, zapis obrazu ze sprawdzeniem sumy, wyłączenie maszyny; odłącz ISO i uruchom ponownie.
- Ten sam plik ISO służy do instalacji w Proxmox VE i w Hyper-V.

## Pierwszy start
1. Konsola pokazuje **klucz odzyskiwania dysku — tylko raz**. Zapisz go w sejfie haseł.
2. **Administratorzy → Dodaj administratora**: nazwa, hasło (min. 12 znaków), klucz TOTP do
   aplikacji uwierzytelniającej. Konto dostaje rolę administratora w portalu.
3. Ekran stanu pokazuje adresy (`ssh <IP>`, `https://<IP>/`, RDP `<IP>:3389`) i **odciski kluczy**
   bastionu (SSH, portal, RDP) — porównaj je przy pierwszym połączeniu.
4. Otwórz portal `https://<IP>/` i zaloguj się kontem administratora. **Całą konfigurację
   bastionu ustawiasz w portalu**: serwery, konta uprzywilejowane, polityki, użytkownicy i role,
   Active Directory / Microsoft Entra ID, SIEM i syslog, kopie zapasowe, certyfikat portalu, sieć,
   czas i NTP oraz aktualizacje automatyczne.

## Licencja
- Przez **30 dni od pierwszego uruchomienia** AdminPAM działa bez ograniczeń.
- W portalu: **Ustawienia → Licencja** — skopiuj **kod instalacji** (przycisk *Kopiuj*) i przekaż go
  dostawcy. Otrzymany plik licencji wgraj w tym samym miejscu (albo wklej jego treść).
- Licencja jest sprawdzana offline i przypisana do tej instalacji. Po wygaśnięciu nic nie jest
  odcinane: logowania, sesje, nagrania i audyt działają dalej; blokowane są tylko zmiany konfiguracji.

## Porty
| Port | Usługa |
|---|---|
| 22/tcp | bastion SSH (`użytkownik#konto#cel@bastion`) |
| 443/tcp | portal HTTPS |
| 3389/tcp | bastion RDP (jednorazowe poświadczenia) |
| 2222/tcp | SSH systemu — zamknięty; otwierany czasowo z konsoli dla jednego adresu |

## Aktualizacje
- **Automatycznie** — portal: **Ustawienia → System → Aktualizacje**: sprawdzanie, instalacja i restart
  w wybranym oknie czasowym (bez przerywania trwających sesji) albo tylko powiadomienie.
- **Ręcznie** — portal (*Zainstaluj teraz*) lub konsola → **Aktualizacja systemu**.
- Nowa wersja (podpisana kluczem wydań) instalowana jest obok bieżącej i startuje po restarcie.
  Jeśli nie przejdzie testu zdrowia, system sam wraca do poprzedniej. Dane bastionu nie są dotykane.
- Wydania i paczki aktualizacji pobierane są z [Releases](../../releases) tego repozytorium.

## Reset fabryczny
Konsola → **Ustawienia fabryczne** (potwierdzenie `RESET`): dane są niszczone razem z kluczem w TPM.
